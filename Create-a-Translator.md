A number of Translators already exist in Taggloo, but there is an extensible model that provides opporutnity to add more. Each Translator can be customised to render its own output in a manner most suitable.

There are three components of a Translator:

* **`ITranslatorFactory`** implementation, which is used to create an instance of an `ITranslator`.
* **`ITranslator`** implementation, which performs the translation, returning its results in a format usable in the View.
* The **View** to render the output in both summary and detail modes.

The translation functionality does not use the async/await pattern because it is designed to be called asynchronously itself, therefore the implementation of this pattern would yield little benefit.

# The `ITranslatorFactory`

Creates the implementation of an `ITranslator`, configuring data sources, etc. in the process. A typical `ITranslatorFactory` will appear similar to the `IWordTranslatorFactory`:

```
public class WordTranslatorFactory : ITranslatorFactory
{
    public ITranslator Create(DataContext entityFrameworkCoreDatabaseContext)
    {
        // create a new Translator, providing the data store context as appropriate.
        return new WordTranslator(entityFrameworkCoreDatabaseContext); 
    }
        
    public string GetTranslatorName()
    {
        // the name of the translator is used to bind configuration and allows identification for the Translator.
        return nameof(WordTranslator); 
    }   
}
```

Implementations of `ITranslatorFactory` are maintained in the `Taggloo.Web.Translation.Translators.Factories` namespace.

# The `ITranslator`

The translation itself is performed by the implementation of `ITranslator`. Created by the `ITranslatorFactory`, this will have been pre-configured with necessary configuration and datastore connections and will use these to generate Translation Results.

An `ITranslator` is requires to implement a single function, `Translate`, which accepts a `TranslatioNRequest` that contaisn the request for the translation, whether from the API or the web site. It produces a `TranslationResults` object, which contains the data to eb rendered to the View.

A typical `ITranslator` would appear similar to the below excerpt from `WordTranslator`:

```
using API.Data;
using API.Model;
using API.Translation.Translators.Factories;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.SqlServer.Query.Internal;

namespace API.Translation.Translators;

/// <summary>
/// Performs translations for Phrases.
/// </summary>
public class PhraseTranslator : ITranslator
{
    private readonly DataContext _entityFrameworkCoreDatabaseContext;

    // the constructor is called by the ITranslatorFactory and will pre-configure the ITranslator
    public PhraseTranslator(DataContext entityFrameworkCoreDatabaseContext)
    {
        _entityFrameworkCoreDatabaseContext = entityFrameworkCoreDatabaseContext;
    }

    // perform the translation, returning results
    public TranslationResults Translate(TranslationRequest translationRequest)
    {
        WordTranslation[] wordTranslations = _entityFrameworkCoreDatabaseContext.WordTranslations
            .Include(m => m.FromWord!.Dictionary)
            .Include(m => m.ToWord!.Dictionary)
            .AsNoTracking()
            .Where(q =>
                q.FromWord!.TheWord==translationRequest.Query &&
                q.FromWord!.Dictionary!.IetfLanguageTag==translationRequest.FromLanguageCode &&
                q.ToWord!.Dictionary!.IetfLanguageTag==translationRequest.ToLanguageCode
            ).OrderBy(q => q.ToWord!.TheWord)
            .Skip(translationRequest.OrdinalOfFirstResult)
            .Take(translationRequest.MaximumNumberOfResults)
            .ToArray();

        // if there were no matches and there were spaces in the query, return null
        if (!wordTranslations.Any() && translationRequest.Query.Contains((" ")))
        {
            return new TranslationResults()
            {
                ResultItems = null
            };
        }

        TranslationResults translationResults = new TranslationResults()
        {
            ResultItems = wordTranslations.Select(q => new WordTranslationResultItem()
            {
                ToWordId = q.ToWordId,
                Translation = q.ToWord?.TheWord ?? "empty",
                FromWordId = q.FromWordId
            })
        };
        
        if (translationRequest.DataWillBePaged)
        {
            // get count of available items to allow paging
            translationResults.NumberOfAvailableItemsBeforePaging = _entityFrameworkCoreDatabaseContext.WordTranslations
                .Include(m => m.FromWord!.Dictionary)
                .Include(m => m.ToWord!.Dictionary)
                .AsNoTracking()
                .Count(q => q.FromWord!.TheWord==translationRequest.Query &&
                                           q.FromWord!.Dictionary!.IetfLanguageTag==translationRequest.FromLanguageCode &&
                                           q.ToWord!.Dictionary!.IetfLanguageTag==translationRequest.ToLanguageCode);
        }

        return translationResults;
    }
}
```

The `TranslationRequest` contains the request for Translation by the user. It contains the following properties:

* `Query`: the text to translate/search for
* `ClientId`: If the client can be uniquely identified, the identifier of the client
* `FromLanguageCode`: The IETF Language Tag being translated _from_
* `ToLanguageCode`: The IETF Language Tag being translated _to_
* `OrdinalOfFirstResult`: Used in paging to allow a more efficient response when getting paged items, representing the ordinal of the first item to return
* `MaximumNumberOfResults`: Used in paging to allow a more efficient response when getting paged items and also to prevent a massive result-set, representing the maximum number of items to return in the result
* `DataWillBePaged`

A `TranslationResults` object represents the results of the Translation.

If the results of the translation wouldn't be meaningful, but the request was valid (as opposed to no results), return `null` to indicate to the translation engine that the Translator should be disregarded in this instance. 

Otherwise, the `ResultItems` property should be populated with the results of the translation. These results must derive from the `TranslationResultIten` class and will be used by the View to render the results. For example, in the case of the `WordTranslator`, this would be:

```
namespace API.Translation.Translators.Results;

public class WordTranslationResultItem : TranslationResultItem
{
    public int FromWordId { get; set; }
    
    public int ToWordId { get; set; }
}
```

The data returned in this object will be specific to the Translator.

