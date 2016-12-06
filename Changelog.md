# Major changes since `v1.0-alpha`
## New features
* Most of the asynchronous operations are now cancellable, including the implementations of `IAsyncEnumerable`s. (c56d778)

### Site
* OpenSearchAsync supports `defaultNamespaceId` argument. (2af0aa3)
* Added ParsingOptions.DisableLimitReport. `ParserLimitReport` now has more simple members. (79d010a)

### Page generators
* Added `RecentChangesGenerator.ExcludedUserName`.

## Fixed bugs
* Fixed the potential assertion failure caused by redirect on `Page`. (eba69ed)
