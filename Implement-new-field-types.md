**1: Activate the Devel module in Drupal**  
Make sure you tick the "Display $page array" tickbox.

**2: Visit a node that has the field you want to implement**

**3: Find #items in the tree structure of the page array**  
Inside under the "0" item you will find the values that you will map to your node class. In this case, "target_id" in an entity reference field is the interesting one. 
 
![](https://i.imgur.com/Ur2ez0P.png)

**4: Add the following to your BaseNode .cs file**

    public class entity
    {
        public string target_id { get; set; }
    }

I recommend that you add all field types into the BaseNode class so you can reuse them in the node type .cs files.

**5: Inside the nodetype .cs file add the following class**
      
    public class account_risk_profile
    {
        public entity[] und { get; set; }
    }

**6: Add this inside the main class of the nodetype .cs file itself**

    public account_risk_profile field_account_risk_profile { get; set; }
    
**7: Grab your data**

    WriteLine("Risk Profile: " + accountNode.ToTradingAccount().field_account_risk_profile.und[0].target_id);

![](https://i.imgur.com/kKBLsnc.png)