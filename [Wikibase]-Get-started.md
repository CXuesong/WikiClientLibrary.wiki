[Wikibase](https://www.mediawiki.org/wiki/Wikibase) is the software that enables MediaWiki to store structured data or access data that is stored in a structured data repository, consisting of two MediaWiki extensions, Wikibase Repository and Wikibase Client. [Wikidata](https://www.wikidata.org/) uses Wikibase as foundation.

## Library references
* [`WikiClientLibrary.Wikibase`](https://cxuesong.github.io/WikiClientLibrary/html/3f584f14-5cfc-f95f-3502-e2d209701d93.htm)
* [`WikiClientLibrary.Wikibase.DataTypes`](https://cxuesong.github.io/WikiClientLibrary/html/3e58864a-43d9-3915-144c-45595c63c034.htm)

## Fetch entity information
Note that similar to `WikiPage`, you can use `RefreshAsync` extension methods on `IEnumerable<Entity>` to fetch for a batch of entities at one time.
```c#
static async Task FetchEntityAsync()
{
    var entity = new Entity(myWikiDataSite, "Q513");
    await entity.RefreshAsync(EntityQueryOptions.FetchAllProperties);
    Console.WriteLine(entity.Labels["en"]);
    Console.WriteLine(entity.Descriptions["en"]);
    Console.WriteLine("Claims");
    // Enumerate claims
    foreach (var claim in entity.Claims)
    {
        Console.WriteLine("  {0} = {1}", claim.MainSnak.PropertyId, claim.MainSnak.DataValue);
        // Show qualifiers
        foreach (var qualifierSnak in claim.Qualifiers)
        {
            Console.WriteLine("    Qualifier: {0} = {1}", qualifierSnak.PropertyId, qualifierSnak.DataValue);
        }
        // Show references
        foreach (var reference in claim.References)
        {
            Console.WriteLine("    Reference: {0}", reference.Hash);
            foreach (var snak in reference.Snaks)
            {
                Console.WriteLine("      {0} = {1}", snak.PropertyId, snak.DataValue);
            }
        }
    }
}
```