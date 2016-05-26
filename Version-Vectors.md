We're looking into using version vectors (sort of; really "version maps"), instead of rev trees, in the future. What will it take to support those in CBForest, ideally with the minimum number of changes to clients?

## Changes

* Revision IDs will look like "_gen_`@`_peerID_", instead of "_gen_`-`_digest_". The _peerID_ may be a UUID, or a shorter identifier like a username, or a single character like  `.` (meaning the local peer.)
* Revisions won't be connected in a tree, so a revision won't have a parent. (However, we'll need a way to find the common ancestor, if any, of the conflicting revisions.)
* A revision will have a version vector. This is an array of revision IDs, the first of which is always the same as the current revision ID. It can be written as a string of revision IDs separated by commas.

## Problematic APIs

`c4doc_selectParentRevision`: Generally we won't store non-current revisions. But we do want to be able to get the common ancestor for a merge, in some circumstances.

`c4doc_insertRevisionWithHistory`, `c4doc_put`: These assume a history or parent-child relationships. They also don't provide a way to give the version-vector.

`c4doc_generateRevID`: Irrelevant, except for merges. (I don't know if anyone is calling this function.)

## New APIs Needed

`C4Revision`: Add field `C4Slice versionVector`: The selected revision's version vector.

`C4DocPutRequest`, `c4doc_put`: If `existingRevision` is true, `history` contains the version vector, each component as a separate slice. Else `history` contains the revIDs of the revisions being updated (0 to create a doc, 1 for a regular update, 2+ for a merge.)