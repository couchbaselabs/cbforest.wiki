CBForest stores a Couchbase Lite document's entire state, including revisions, in a single ForestDB document. Here's the data format it uses.

## Metadata

The ForestDB metadata stores information about the current revision. This allows fast iteration over documents without having to fetch their bodies.

|Field|Size|
|-----|----|
|Flags|1 byte|
|RevID length|1 byte|
|RevID|variable|
|Doc Type length|uvarint|
|Doc Type|variable|

### Flags
The defined flag bits are:

|Flag|Value|Meaning|
|----|-----|-------|
|Deleted|01|Current revision is a deletion|
|Conflicted|02|Doc in conflict: multiple non-deleted leaves|
|Has Attachments|04|Current revision has `_attachments` property|

### Revision ID Encoding

Revision IDs stored in the document metadata and rev-tree are compressed using a simple scheme that cuts their size in half. This takes advantage of the fact that a revision ID always consists of a positive decimal number [the generation], followed by a hyphen, followed by a hex string [the digest]. (In regex terms, `^\d+-(\x\x)+$`.)

The encoding simply stores the generation as a uvarint, followed by the digest in binary form.

For example, the revID `17-2cfd98`, whose normal ASCII encoding is `31 37 2d 32 63 66 64 39 38`, would have a compressed encoding of `11 2c fd 98`.