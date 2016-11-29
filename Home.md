Welcome to the WikiClientLibrary wiki!

Most of the demonstration are listed in [README.md](https://github.com/CXuesong/WikiClientLibrary/blob/master/README.md).

If you have any comments or suggestions, feel free to open an Issue or leave me a message on [This blog page](http://cxuesong.com/archives/747).

## Roadmap
Well, I'm not pretty sure about this. But the following features are yet to be implemented.

* [x] class Page
    * [x] Show protection status
    * [ ] Protect  [Maybe later]
    * [x] IsDisambiguationPage
    * [x] RedirectionTarget
* [x] class Category : Page
* [x] class File : Page
* [x] class RevisionInfo
    * [x] Enumerate revisions from Page
    * [x] Get revision from rvid
    * [ ] Revision diff <s>(Maybe in HTML format is enough, because this can be got via API. Or we need to find an apprach to compare two strings locally.)</s> DiffMatchPatch is a good choice. See `WikiEdit` among my other repositories.
* more?