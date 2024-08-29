A number of Translators already exist in Taggloo, but there is an extensible model that provides opporutnity to add more. Each Translator can be customised to render its own output in a manner most suitable.

There are three components of a Translator:

* **`ITranslatorFactory`** implementation, which is used to create an instance of an `ITranslator`.
* **`ITranslator`** implementation, which performs the translation, returning its results in a format usable in the View.
* The **View** to render the output in both summary and detail modes.

# The `ITranslatorFactory`

