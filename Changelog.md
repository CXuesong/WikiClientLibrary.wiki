# Major changes since `v0.2-alpha`
## New features
* Enhanced page revision-listing with `RevisionGenerator`. Now you can specify the ordering, time range, revision id range, etc. when querying the revisions of a page.

## Fixed bugs
* Fixed the bug in `RequestHelper.EnumRevisionsAsync` that it won't enumerate any revisions. (95c59c54e3db54292d1e7dcb3555f08a9c451f2f)

# Major changes since `v0.1-alpha`
## New features
* Most of the asynchronous operations are now cancellable, including the implementations of `IAsyncEnumerable`s. (c56d778)

### Site
* OpenSearchAsync supports `defaultNamespaceId` argument. (2af0aa3)
* Added ParsingOptions.DisableLimitReport. `ParserLimitReport` now has more simple members. (79d010a)

### Page generators
* Added `RecentChangesGenerator.ExcludedUserName`.

## Fixed bugs
* Fixed the potential assertion failure caused by redirect on `Page`. (eba69ed)
