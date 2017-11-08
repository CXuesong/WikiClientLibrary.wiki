The following content applies to the latest prerelease (v0.6.0-intX+)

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
### Query
```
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