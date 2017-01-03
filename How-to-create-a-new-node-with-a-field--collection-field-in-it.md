For simplicity's sake I'll refer to the "invoice" node type created by the Faktura module: https://www.drupal.org/project/faktura

Right after enabling it with `drush en faktura` you'll be able to create new invoices like this:
```csharp
    var d7 = new DrupalServices ("http://d7.dev/services/xmlrpc");
    var ok = d7.Login ("username", "password");

    var empty_invoice = new XmlRpcStruct {
        { "type", "invoice" }
    };
    var result = d7.NodeCreate (empty_invoice);
```
By the way it's a good node type for testing because all fields are optional.

Now let's add one single item to the `field_invoice_item` field. Unfortunately, as far as I know you can't add more then one item because of the default status of the `invoice_node_form` form:
```csharp
    var field_invoice_item_desc = new XmlRpcStruct () { { "und",
            new XmlRpcStruct[] { new XmlRpcStruct (){ { "value", "Description" } } }
        }
    };
    var field_invoice_item_qty = new XmlRpcStruct () { { "und",
            new XmlRpcStruct[] { new XmlRpcStruct (){ { "value", 2 } } }
        }
    };
    var field_invoice_item_unit_price = new XmlRpcStruct () { { "und",
            new XmlRpcStruct[] { new XmlRpcStruct (){ { "value", 20 } } }
        }
    };
    var field_invoice_item_total = new XmlRpcStruct () { { "und",
            new XmlRpcStruct[] { new XmlRpcStruct (){ { "value", 40 } } }
        }
    };
    var field_invoice_item_0 = new XmlRpcStruct () {
        { "field_invoice_item_desc", field_invoice_item_desc }, 
        { "field_invoice_item_qty", field_invoice_item_qty }, 
        { "field_invoice_item_unit_price", field_invoice_item_unit_price }, 
        { "field_invoice_item_total", field_invoice_item_total }
    };
    var field_invoice_item = new XmlRpcStruct { { "und",
            new XmlRpcStruct[] { field_invoice_item_0 }
        }
    };
    var new_invoice = new XmlRpcStruct {
        { "type", "invoice" },
        { "field_invoice_item", field_invoice_item }
    };
    var new_result = d7.NodeCreate (new_invoice);
```
**Tip!** If your are inside an IDE (e.g. NetBeans) put a breakpoint here: http://cgit.drupalcode.org/services/tree/resources/node_resource.inc?h=7.x-3.x#n343

It will help you understand what's going on.