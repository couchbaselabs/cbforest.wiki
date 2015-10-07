## Introduction

Couchbase Lite view indexes support arbitrary JSON objects as keys, and sort the keys by a [JSON collation](http://wiki.apache.org/couchdb/View_collation#Collation_Specification) as specified by CouchDB. This is quite important to real-world apps which frequently use arrays as keys (to support primary/secondary sorts.) However, ForestDB interprets keys as blobs — uninterpreted byte strings — and sorts them lexicographically.

There are two solutions to this. One is to install a custom ForestDB key comparator that knows how to compare JSON data (much like the one we use with SQLite.) Unfortunately, using such a comparator disables ForestDB's HBTrie data structure which is one of its key [sic] optimizations.

The other solution is to rewrite the JSON into a format that has the desired sort order when collated lexicographically, and store the view index keys in that format. That's what we've chosen. In CBForest this is implemented by the [`Collatable` and `CollatableReader`](https://github.com/couchbaselabs/cbforest/blob/master/CBForest/Collatable.hh) classes.

This transformation needs to be reversible: we need to transform the encoded key back into JSON when returning query results to the app. (Otherwise we'd have to store a redundant JSON copy of the key, which wastes space.)

## Data Format

Each JSON data item is prefixed with a tag byte. This identities the type of item, and also enforces the relative ordering of types.

|Type|Tag|
|----|---|
|null|1|
|false|2|
|true|3|
|negative number|4|
|non-negative number|5|
|string|6|
|array|7|
|dictionary|8|

`null`, `false` and `true` values have no other data since they're uniquely identified by the tag.

### Numbers

Numbers are written in IEEE double-precision (64-bit) format, in big-endian byte order. This turns out to have the correct collation for _non-negative_ numbers, but collates negative numbers in descending order. To fix this, we take the one's complement of a negative number (i.e. XOR it with all 1's.) The remaining problem is that now all negative numbers sort after all positive ones; this is corrected by using a larger tag byte for non-negative numbers.

Pseudocode might make this clearer:

```
if n >= 0
    write 4
    write bigendian(double(n))
else
    write 3
    write bigendian(double(n)) xor -1
```

**Note:** This format is wasteful for small integers. If floating-point weren't needed, i.e. if it were known that all numbers in a particular view's keys were integers, then they could be written in a more compact variable-length encoding.

### Strings

If strings were collated by Unicode code-point order, it would suffice to write them in UTF-8 with a trailing zero byte. However, JSON collation requires that they use the [Unicode collation algorithm](http://www.unicode.org/unicode/reports/tr10/). This imposes some unexpected ordering — like all symbols sorting before letters — and also specifies that letters are sorted case-insensitively, _except_ that when two letters match, lowercase comes before uppercase. (So `a` and `A` both sort before `b` or `B`, and `a` sorts before `A`.)

To get the right collation, each byte of a string is mapped through a lookup table that converts it to a properly-collating byte. The ASCII characters in Unicode collation order are:

```
\t\n\r `^_-,;:!?.'\"()[]{}@*/\\&#%+<=>|~$0123456789aAbBcCdDeEfFgGhHiIjJkKlLmMnNoOpPqQrRsStTuUvVwWxXyYzZ
```
(The remaining control characters go at the end of the list.)

The table maps each character to its index in that list. Non-ASCII bytes (128-255) map to themselves. The `DEL` character (ASCII 127) is problematic because there's no byte value left for it: we don't have room because we can't encode any byte to a 0. Fortunately it's extremely unlikely that anyone will use it in a string, so we just map it the same as a space.

## Arrays

Arrays are simple: just encode each item in the array, then add a 0 tag byte to mark the end of the array.

## Dictionaries (aka Maps aka Objects)

A dictionary is encoded as alternating keys (strings) and values, followed by a 0 tag byte.

**Note:** Dictionaries are almost never used as view keys, partly because the ordering of the keys is undefined (which makes the collation undefined), and partly because their semantics just aren't very useful for sorting keys: generally you can just use an array instead.