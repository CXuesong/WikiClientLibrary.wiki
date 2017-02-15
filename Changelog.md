# Major changes since `v0.3-alpha`
## New features

## Fixed bugs

# Major changes since `v0.2-alpha`
* Compatible with MW 1.28 .

## New features
* Preliminary read-only support for Flow extension API. (0cbbd631f5ac81d88a476d44853084a643a96cd6)
* Enhanced page revision-listing with `RevisionGenerator`. Now you can specify the ordering, time range, revision id range, etc. when querying the revisions of a page. (dbde0b6f7dab89d00e972974b9c52c26b65366a3)

## Fixed bugs
* Fixed the bug in `RequestHelper.EnumRevisionsAsync` that it won't enumerate any revisions. (95c59c54e3db54292d1e7dcb3555f08a9c451f2f)
* `WikiClient` now supports requests with longer body (namely, more than 65520 characters). (015840ba19818c76119c676f2619f4afcc1f3c18)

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
