A number of Translators already exist in Taggloo, but there is an extensible model that provides opporutnity to add more. Each Translator can be customised to render its own output in a manner most suitable.

There are three components of a Translator:

* **`ITranslatorFactory`** implementation, which is used to create an instance of an `ITranslator`.
* **`ITranslator`** implementation, which performs the translation, returning its results in a format usable in the View.
* The **View** to render the output in both summary and detail modes.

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


