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