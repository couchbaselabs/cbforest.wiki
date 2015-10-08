CBForest stores a Couchbase Lite document's entire state, including revisions, in a single ForestDB document. Here's the data format it uses.

## 1. Metadata

The ForestDB metadata stores information about the current revision. This allows fast iteration over documents without having to fetch their bodies.

|Field|Format|Meaning|
|-----|------|-------|
|Flags|uint8|See below|
|RevID length|uint8|Length of RevID field|
|RevID|bytes|Compressed revision ID (see below)|
|Doc Type length|uvarint|Length of Doc Type|
|Doc Type|bytes|Value of current revision's `type` property|

(The Doc Type isn't strictly necessary; it's related to a Couchbase Lite view indexing optimization.)

### Flags
The defined flag bits are:

|Flag|Value|Meaning|
|----|-----|-------|
|Deleted|01|Current revision is a deletion|
|Conflicted|02|Doc in conflict: multiple non-deleted leaves|
|Has Attachments|04|Current revision has `_attachments` property|

(For source code, see [VersionedDocument.cc](https://github.com/couchbaselabs/cbforest/blob/master/CBForest/VersionedDocument.cc).)

### Revision ID Encoding

Revision IDs stored in the document metadata and rev-tree are compressed using a simple scheme that cuts their size in half. This takes advantage of the fact that a revision ID always consists of a positive decimal number [the generation], followed by a hyphen, followed by a hex string [the digest]. (In regex terms, `^\d+-(\x\x)+$`.)

The encoding simply stores the generation as a uvarint, followed by the digest in binary form.

For example, the revID `17-2cfd98`, whose normal ASCII encoding is `31 37 2d 32 63 66 64 39 38`, would have a compressed encoding of `11 2c fd 98`.

(For source code, see [RevID.cc](https://github.com/couchbaselabs/cbforest/blob/master/CBForest/RevID.cc).)

## 2. Body

The document body consists of a sequence of one or more revision entries, followed by a 32-bit zero. The revision entries are sorted in _descending_ priority order, i.e. the default revision always comes first. A revision entry has the following format:

|Field|Format|Notes|
|-----|------|-----|
|Size |uint32|Total size of revision entry|
|Parent|uint16|Index of parent revision, or 0xFFFF if none|
|Flags|uint8 |See table below|
|RevID Length|uint8|Length of following RevID|
|RevID|variable|Compressed revision ID|
|Sequence|uvarint|Sequence number|
|Body|variable|Revision body JSON (only if HasData flag)|
|Body Offset|uvarint|File offset to find body (only if HasBodyOffset flag)|

### Revision Flags

The following are the flags in a revision entry:

|Flag|Value|Meaning|
|----|-----|-------|
|Deleted|01|Revision is a deletion|
|Leaf|02|Revision has no children|
|HasAttachments|08|Body has an `_attachments` property|
|HasBodyOffset|40|Revision entry has a BodyOffset|
|HasData|80|Revision entry has inline body data|

If the `HasData` flag is set, the `Body` field consists of all the remaining data in the revision entry.

If the `HasBodyOffset` flag is set, the revision entry has a `BodyOffset` field that contains a ForestDB file offset (`fdb_doc.offset`); see Loading Revision Bodies, below.

(For source code, see [RevTree.cc](https://github.com/couchbaselabs/cbforest/blob/master/CBForest/RevTree.cc).)

### Loading Revision Bodies

To conserve space and time, CBForest only stores the bodies of leaf revisions. So when a new revision is added to a document, the new document written out no longer contains the body of the formerly-current revision. However, since ForestDB databases are append-only, that body still exists in the file (for a while) as part of the older saved document. CBForest takes advantage of this. When it updates a document and removes the inline body of a revision, it adds a `BodyOffset` field containing the offset of the _current_ document, i.e. the one it's replacing.

Obviously these offsets become invalid after a database compaction. Ideally CBForest would be able to hook into the compaction process and rewrite the document to remove the `BodyOffset` fields, but that's not possible yet. However, an invalid offset just results in either a ForestDB error or the wrong document being found; in either case CBForest can tell the revision isn't available.

Here's the basic algorithm for loading the JSON body of a revision given its document ID and revision ID.

1. Load the ForestDB document whose key is the docID.
2. Look through the revision entries for one with the requested revID.
3. If not found, return a not-found error.
4. Else if the entry's `HasData` flag is set, return the entry's body, i.e. all the bytes following the `Offset` field.
5. Else if the entry's `HasBodyOffset` flag is _not_ set, return a not-found error.
6. Else try to load the old body:
  1. Read the `BodyOffset` field.
  2. Call `fdb_get_byoffset` to read the document at the `BodyOffset`.
  3. On error, return a not-found error.
  4. If the old document's docID doesn't match, return a not-found error.
  5. Look up the revision body following steps 2-4 above.
  6. If found inline, return it.
  7. Else return a not-found error.