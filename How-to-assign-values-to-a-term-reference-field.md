There is no "standard" way to assign values to a field, it always depends on the widget you chose.

For example, a new "article" node with **check boxes/radio buttons** (or a **select list**) for the "Tags" field can be created like this:
```csharp
    var d7 = new DrupalServices ("http://d7.dev/services/xmlrpc");
    var ok = d7.Login ("username", "password");

    var new_article = new Hashtable {
        { "type", "article" },
        { "title", "title" },
        { "field_tags", new Hashtable { { "und", new int[] { 1, 2, 3, 4 } } } }
    };

    var result = d7.NodeCreate (new_article);
```
We passed an array of term ids, but if we chose an **autocomplete term widget (tagging)** we must pass a string of comma-separated tags:
```csharp
    var d7 = new DrupalServices ("http://d7.dev/services/xmlrpc");
    var ok = d7.Login ("username", "password");

    var new_article = new Hashtable {
        { "type", "article" },
        { "title", "title" },
        { "field_tags", new Hashtable { { "und", "MyTag,MyTag2,MyTag3" } } }
    };

    var result = d7.NodeCreate (new_article);
```
By the way, the value we passed is converted into a collection of items within the validation function i.e. [options_field_widget_validate](https://api.drupal.org/api/drupal/modules!field!modules!options!options.module/function/options_field_widget_validate/7.x) for the first example and [taxonomy_autocomplete_validate](https://api.drupal.org/api/drupal/modules!taxonomy!taxonomy.module/function/taxonomy_autocomplete_validate/7.x) for the second.