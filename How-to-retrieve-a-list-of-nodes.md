Here is how you can get a list of nodes with specified type:
``` csharp
    var d7 = new DrupalServices ("http://d7.dev/services/xmlrpc");

    int page = 0;
    string fields = "*";
    int page_size = 20;

    var parameters = new XmlRpcStruct ();
    parameters ["type"] = "article"; // Or "blog", "page", ...

    var nodes = d7.NodeIndex (page, fields, parameters, page_size);
```
There is no limit to `page_size` as long as the user has 'perform unlimited index queries' permission, see also: http://cgit.drupalcode.org/services/tree/services.module?h=7.x-3.x#n923

You can also fetch multiple types, like this:
``` csharp
    parameters ["type"] = "article,blog,page";
```
Filtering by a field is possible with [Services Entity API](https://www.drupal.org/project/services_entity).

For example, let's fetch max 10 nodes of type "article" that reference term id 1 (the field is named "field_tags"):

``` csharp
    var d7 = new DrupalServices ("http://d7.dev/services/xmlrpc");

    string fields = "*";
    var parameters = new Hashtable();
    parameters["type"] = "article";
    parameters["field_tags"] = 1;
    int page = 0;
    int pagesize = 10;

    var nodes = d7.EntityNodeIndex(fields, parameters, page, pagesize);
```
The maximum number of items that can be returned per page of an index is configurable, see also: http://cgit.drupalcode.org/services_entity/tree/plugins/services_entity_resource.inc#n112