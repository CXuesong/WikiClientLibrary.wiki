The following content applies to the latest prerelease (v0.6.0-intX+)

## Library references
* [`WikiClientLibrary.Client`](https://cxuesong.github.io/WikiClientLibrary/html/52424576-83b2-0005-6a49-baf422b85da8.htm)
* [`WikiClientLibrary.Sites`](https://cxuesong.github.io/WikiClientLibrary/html/b65a0a3e-e606-eb37-74f4-defc86afcfaf.htm)
* [`WikiClientLibrary.Pages`](https://cxuesong.github.io/WikiClientLibrary/html/19ff68a9-68ba-0035-467d-936028a8341c.htm)

## Connection, login and logout
Note that for [C# 7.1](https://docs.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-7-1), you can write `static async Task Main()` for your application entry point.
```c#
class Program
{
    static void Main(string[] args)
    {
        MainAsync().Wait();
    }

    static async Task MainAsync()
    {
        // A WikiClient has its own CookieContainer.
        var client = new WikiClient
        {
            ClientUserAgent = "WCLQuickStart/1.0 (your user name or contact information here)"
        };
        // You can create multiple WikiSite instances on the same WikiClient to share the state.
        var site = new WikiSite(client, "https://test2.wikipedia.org/w/api.php");
        // Wait for initialization to complete.
        // Throws error if any.
        await site.Initialization;
        try
        {
            await site.LoginAsync("User name", "password");
        }
        catch (WikiClientException ex)
        {
            Console.WriteLine(ex.Message);
            // Add your exception handler for failed login attempt.
        }

        // Do what you want
        Console.WriteLine(site.SiteInfo.SiteName);
        Console.WriteLine(site.AccountInfo);
        Console.WriteLine("{0} extensions", site.Extensions.Count);
        Console.WriteLine("{0} interwikis", site.InterwikiMap.Count);
        Console.WriteLine("{0} namespaces", site.Namespaces.Count);

        // We're done here
        await site.LogoutAsync();
    }

}
```

## WikiPages
In WCL, there are `WikiPage`, `CategoryPage`, and `FilePage`; the last two classes are derived from the first one. Though these different classes are for different namespaces, it's not mandatory. You can use `WikiPage` with a page in `File:` namespace, but in that case, you won't be able to access the corresponding file information. If you want to instantiate a `WikiPage` or its sub-types depending on the page title namespace passed into the constructor, consider using `WikiPage.FromTitle` factory method.

### Query
```c#
static async Task GetPageInformationAsync()
{
    var page = new WikiPage(myWikiSite, "france");
    // Fetch information of 1 page from server
    await page.RefreshAsync(PageQueryOptions.FetchContent
                            | PageQueryOptions.FetchGeoCoordinate
                            | PageQueryOptions.ResolveRedirects);
    Console.WriteLine(page.Title);
    Console.WriteLine(page.PrimaryCoordinate);
    Console.WriteLine(page.Content.Substring(0, 100));

    // Suppose you do not know the page is a normal page, category page, or file page.
    var cat = (CategoryPage)WikiPage.FromTitle(myWikiSite, "Category:Citation templates");
    // Only fetch for basic information.
    await cat.RefreshAsync();
    // To list the pages under this category, see `generators` and CategoryMembersGenerator
    Console.WriteLine("{0}: {1} members, {2} pages, {3} files, {4} sub-categories",
        cat, cat.MembersCount, cat.PagesCount, cat.FilesCount, cat.SubcategoriesCount);

    // Yes, we can refresh multiple pages in a batch.
    var pages = new[] {"Main Page", "Project:Sandbox", "abcdef"}
        .Select(title => WikiPage.FromTitle(myWikiSite, title))
        .ToArray();
    await pages.RefreshAsync();
    foreach (var p in pages)
    {
        Console.WriteLine("{0}: Exists? {1}", p, p.Exists);
    }
}
```

### Edit
```c#
static async Task EditPageAsync()
{
    var page = new WikiPage(myWikiSite, "Project:Sandbox");
    // If you want to destroy all the content there before you came,
    // you can UpdateContentAsync without RefreshAsync beforehand.
    await page.RefreshAsync(PageQueryOptions.FetchContent);
    page.Content += "\n\nThis is a test.";
    await page.UpdateContentAsync("Test edit from WCL quick start.", minor: false, bot: true);
}
```

### File upload
Note that the `StreamUploadSource` below can be replaced with any other `WikiUploadSource`-derived classes.

```c#
static async Task UploadFileAsync()
{
    // If you are using FilePage, "File:" prefix is assumed by default
    // You can also write "File:Test.png" without any trouble.
    var page = new FilePage(myWikiSite, "File:Sandbox.png");
    using (var s = File.OpenRead("AwesomeImage.png"))
    {
        var source = new StreamUploadSource(s);
        var suppressWarnings = false;
        RETRY:
        try
        {
            var result = await page.UploadAsync(source, @"{{Information
|description = Upload test
|permission = {{Fairuse}}
}}", suppressWarnings);
            if (result.ResultCode == UploadResultCode.Warning)
            {
                Console.WriteLine(result.Warnings.ToString());
                Console.WriteLine("Press any key to suppress the warnings and try again.");
                Console.ReadKey();
                suppressWarnings = true;
                goto RETRY;
            }
        }
        catch (OperationFailedException ex)
        {
            // Since MW 1.31, if you are uploading the exactly same content to the same title with ignoreWarnings set to true, you will reveive this exception with ErrorCode set to fileexists-no-change.
            // See https://gerrit.wikimedia.org/r/378702.
            Console.WriteLine(ex.Message);
        }
    }
}
```

### Chunked file upload
Since MediaWiki 1.19+, you can stash a large file to the server by chunks using `ChunkedUploadSource`, before uploading it. The following snippet is taken from the unit test project.
```c#
var chunked = new ChunkedUploadSource(site, file.ContentStream) { DefaultChunkSize = 1024 * 4 };
do
{
    var result = await chunked.StashNextChunkAsync();
    Assert.NotEqual(UploadResultCode.Warning, result.ResultCode);
    if (result.ResultCode == UploadResultCode.Success)
    {
        // Some unit test assertions.
        Assert.True(result.FileRevision.IsAnonymous);
        Assert.Equal(file.Sha1, result.FileRevision.Sha1, StringComparer.OrdinalIgnoreCase);
    }
} while (!chunked.IsStashed);
var page = new FilePage(site, "Test image.jpg");
try
{
    await page.UploadAsync(chunked, file.Description, true);
}
catch (OperationFailedException ex) when (ex.ErrorCode == "fileexists-no-change")
{
    // We cannot suppress this error by setting ignoreWarnings = true.
    Output.WriteLine(ex.Message);
}
```

### Other operations
You can `MoveAsync` and `DeleteAsync` a page, so long as you have the permission.

## Some more example code
```c#
MediaWiki API uses the notion of [lists](https://www.mediawiki.org/wiki/API:Lists) and [generators](https://www.mediawiki.org/wiki/API:Query#Generators) to represent a (long) sequence of items. E.g. `allpages`, `categorymembers`, `revisions`, etc. Usually the items in a MediaWiki "list" contain page ID, title, and namespace ID of each page (i.e. `WikiPageStub` in WCL). For some lists such as `recentchanges`, etc., the items will also contain extra information like timestamp of the change, user name made the change, and so on. For lists like `users`, the items will be user instead of basic page information.

On the other hand, MediaWiki "generator" uses a list as backend, and generate a sequence of page information (i.e. `WikiPage` in WCL), with optionally included page content. `generator`s are convenient if you are interested in the page information, but it will lose the extra information that can be provided in the corresponding `list`. Note that not all of the MediaWiki lists can be used to feed the generator. `users` and `abusefilters` are the example, which do not generate a sequence of pages, and would be pointless to be used as generator.

For long sequences, MediaWiki API will split the sequences into multiple parts, and client should use [query continuations](https://www.mediawiki.org/wiki/API:Query#Continuing_queries) to ask for the next part. In WCL, continuations are encapsulated in `IAsyncEnumerable<T>`, which will request for more results from server when necessary. You just need to keep enumerating from the returned `IAsyncEnumerable<T>`.

In WCL, lists and generators are represented by classes derived from `WikiList<TItem>` and `WikiPageGenerator<TItem, TPage>`. Note that the latter class is actually derived from the first one, all the `WikiPageGenerator`-derived classes can be used either as list or generator, depending on your needs.

WCL has some implemented generators in `WikiClientLibrary.Generators` namespace. You can also implement your own generator classes if necessary. Please take a look at the library code for reference.

## Library references
* [`WikiClientLibrary.Generators`](https://cxuesong.github.io/WikiClientLibrary/html/bb187659-2e6f-47b2-cb94-22c8936fe011.htm)
* [`WikiClientLibrary.Generators.Primitive`](https://cxuesong.github.io/WikiClientLibrary/html/a0dfe5b0-8339-a6b8-c4f9-d0a3468d59c7.htm)

## How to work with `IAsyncEnumerable<T>`
[`IAsyncEnumerable<T>`](https://github.com/Reactive-Extensions/Rx.NET/blob/fa1629a1e12a8fc21c95aeff7863425c2485defd/Ix.NET/Source/System.Interactive.Async/IAsyncEnumerable.cs#L17) and [`IAsyncEnumerator<T>`](https://github.com/Reactive-Extensions/Rx.NET/blob/a9a14360314c611be2d8411f6afeb61063d2e56b/Ix.NET/Source/System.Interactive.Async/IAsyncEnumerator.cs#L18) are introduced in `Ix.Async` package as asynchronous counterpart for `IEnumerable<T>` and `IEnumerator<T>`. With `Ix.Async` package, You can consume these asynchronous enumerators in a somewhat similar manner as you are working with ordinary enumerators. 

* You can use all the LINQ extension methods on `IAsyncEnumerator<T>`.
* You can use `Rx.NET` package to convert `IAsyncEnumerator<T>` to `IObservable<T>`, if necessary.
* For now, you can consume the items in `IAsyncEnumerator<T>` sequentially using the expanded for-each pattern. (See `ShowAllTemplatesAsync` method below for example); later when `async for` is introduced into C# 8 (hopefully), you might be able to use `async for each` on `IAsyncEnumerator<T>`.

Some caveats when consuming the `IAsyncEnumerator<T>` taken out from generator classes in Wiki Client Library:

* Choose a proper `PaginationSize`. It decides (at most) how many items are to be fetched from server in one MediaWiki API request. So for example, if you are working with top 50 items from `RecentChangesGenerator`, you might choose 50 rather than 10 (by default) as `PaginationSize` value, so they will all be fetched at one time.
* The maximum value of allowed `PaginationSize` is usually 500 for normal users, and 5000 for users with `api-highlimits` right (typically `bot` and `sysop`).
    * If you are using `PageQueryOptions.FetchContent` flag with `EnumPagesAsync`, this limit will be lowered to 1/10, i.e. 50 for normal users, and 500 for users with `api-highlimits` right.
    * If you are using `PageQueryOptions.FetchExcerpt` flag with `EnumPagesAsync`, this limit will be lowered to 10 for normal users, and 20 for users with `api-highlimits` right.
    * Considering the stability of network traffic, it is advised that you use 50 for typical in-batch `WikiPage` processing. PyWikiBot also uses this value for pagination in site.preload method.
* Do not forget to chain the returned `IAsyncEnumerator` with `Take(n)` if you are only interested in the top n items in the sequence。
* And in most cases, do not attempt to revert or sort a sequence returned by WCL using LINQ methods (e.g. `AsyncEnumerator.Reverse`), unless you know what you are doing. Instead, you can take a look at properties of Generators, which may include such sort options.
* A common idiom for fetching a small number of results from the generator is as follows.
    * If you are working with a large number of pages, it's recommended that you convert the returned `IAsyncEnumerator` to something like `IObservable` or `ISourceBlock`, or use expanded for-each pattern.
```c#
static async Task ShowRecentChangesAsync()
{
    var generator = new RecentChangesGenerator(myWikiSite)
    {
        // Choose wisely.
        PaginationSize = 50,
        // Configure the generator, e.g. setting filter/sorting criteria
        NamespaceIds = new[] {BuiltInNamespaces.Main, BuiltInNamespaces.File},
        AnonymousFilter = PropertyFilterOption.WithProperty
    };
    // Gets the latest 50 changes made to article and File: namespace,
    // by anonymous users.
    var items = await generator.EnumItemsAsync().Take(50).ToList();
    foreach (var i in items)
    {
        Console.WriteLine(i.Title);
        // Show revision comments.
        Console.Write("\t");
        Console.WriteLine(i.Comment);
    }

    // When you want to fetch extracts for the pages, it's safe to fetch for no more than
    // 10 pages at one time.
    generator.PaginationSize = 10;
    // Gets the latest 50 pages in article and File: namespace that were changed
    // by anonymous users.
    var pages = await generator.EnumPagesAsync(PageQueryOptions.FetchExtract).Take(50).ToList();
    foreach (var i in pages)
    {
        Console.WriteLine(i.Title);
        // Show abstract for each revised page.
        Console.Write("\t");
        Console.WriteLine(i.Extract);
    }
}
```

## How to consume `IWikiList`-implementation classes
```c#
static async Task SearchAsync()
{
    Console.Write("Enter your search keyword: ");
    var generator = new SearchGenerator(myWikiSite, Console.ReadLine())
    {
        PaginationSize = 22
    };
    // We are only interested in the top 20 items.
    foreach (var item in await generator.EnumItemsAsync().Take(20).ToList())
    {
        Console.WriteLine(item);
        Console.WriteLine("\t{0}", item.Snippet);
    }
}
```
Most of the `WikiPageGenerator`-derived classes (including `AllPagesGenerator`) implement `IWikiListGenerator<WikiPageStub>`, i.e., `.EnumItemsAsync()` will return a sequence of `WikiPageStub`. If you are only interested in the titles of the pages, consider using `.EnumItemsAsync()` instead of `.EnumPagesAsync()`.

Still, there are some classes implementing `IWikiList<T>` where `T` is something other than `WikiPageStub`, including
* `class RecentChangesGenerator : WikiPageGenerator<RecentChangeItem, WikiPage>, IWikiList<RecentChangeItem>, IWikiPageGenerator<WikiPage>`
* `class RecentChangesGenerator : WikiPageGenerator<RecentChangeItem, WikiPage>, IWikiList<RecentChangeItem>, IWikiPageGenerator<WikiPage>`
* `class SearchGenerator : WikiPageGenerator<SearchResultItem, WikiPage>, IWikiList<SearchResultItem>, IWikiPageGenerator<WikiPage>`
* `class GeoSearchGenerator : WikiPageGenerator<GeoSearchResultItem, WikiPage>, IWikiList<GeoSearchResultItem>, IWikiPageGenerator<WikiPage>`
* `class RevisionsGenerator : WikiPagePropertyGenerator<Revision, WikiPage>, IWikiList<Revision>, IWikiPageGenerator<WikiPage>`
The items These 

## How to consume `IWikiPageGenerator`-implementation classes
```c#
static async Task ShowAllTemplatesAsync()
{
    var generator = new AllPagesGenerator(myWikiSite)
    {
        StartTitle = "A",
        NamespaceId = BuiltInNamespaces.Template,
        PaginationSize = 50
    };
    // You can specify EnumPagesAsync(PageQueryOptions.FetchContent),
    // if you are interested in the content of each page
    using (var enumerator = generator.EnumPagesAsync().GetEnumerator())
    {
        int index = 0;
        // Before the advent of "async for" (might be introduced in C# 8),
        // to handle the items in sequence one by one, we need to use
        // the expanded for-each pattern.
        while (await enumerator.MoveNext(CancellationToken.None))
        {
            var page = enumerator.Current;
            Console.WriteLine("{0}: {1}", index, page);
            index++;
            // Prompt user to continue listing, every 50 pages.
            if (index % 50 == 0)
            {
                Console.WriteLine("Esc to exit, any other key for next page.");
                if(Console.ReadKey().Key == ConsoleKey.Escape)
                    break;
            }
        }
    }
}
```

## Some more example code
```c#
static async Task HelloWikiGenerators()
{
    // Create a MediaWiki API client.
    var wikiClient = new WikiClient();
    // Create a MediaWiki site instance.
    var site = await WikiSite.CreateAsync(wikiClient, "https://en.wikipedia.org/w/api.php");
    // List all pages starting from item "Wiki", without redirect pages.
    var allpages = new AllPagesGenerator(site)
    {
        StartTitle = "Wiki",
        RedirectsFilter = PropertyFilterOption.WithoutProperty
    };
    // Take the first 1000 results
    var pages = await allpages.EnumPagesAsync().Take(1000).ToList();
    foreach (var p in pages)
        Console.WriteLine("{0, -30} {1, 8}B {2}", p, p.ContentLength, p.LastTouched);
            
    // List the first 10 subcategories in Category:Cats
    Console.WriteLine();
    Console.WriteLine("Cats");
    var catmembers = new CategoryMembersGenerator(site, "Category:Cats")
    {
        MemberTypes = CategoryMemberTypes.Subcategory
    };
    pages = await catmembers.EnumPagesAsync().Take(10).ToList();
    foreach (var p in pages)
        Console.WriteLine("{0, -30} {1, 8}B {2}", p, p.ContentLength, p.LastTouched);
}
```
