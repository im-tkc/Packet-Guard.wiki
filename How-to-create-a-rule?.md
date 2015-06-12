# Default Packet Guard rule
 - Allow user-agent (user-agent field will be left untouched)
 - Block etag (etag field will be suppressed)
 - Clear cookie (all unwanted cookie will be cleared upon closing of tabs)
 - Block referer (referer field will be suppressed)

# How to create rule?
There are two ways in creating the rule. Namely the graphical method or the rule method (for advanced user).

## Graphical method
To do so, click on the extension icon located at the address bar.

![Packet Guard popup](https://raw.githubusercontent.com/im-tkc/Packet-Guard/master/doc/img/popup.png)

Check the desired rule.

![Packet Guard before it commits](https://raw.githubusercontent.com/im-tkc/Packet-Guard/master/doc/img/popup-uncommited.png)

(Note: The HTTP packets will **not be modified** until you click on the red unlock icon)

Done!

## Rule method (For advanced user)
Go to Packet Guard option menu. Click on "Manage rules".

![Packet Guard manage rules](https://raw.githubusercontent.com/im-tkc/Packet-Guard/master/doc/img/option-manage-rules.png)

Enter the desired rule and click on "Save" button.

Done!

# What is the syntax of the rule?
The syntax of the rule is as follows:

|            | URL                    | Option                           | Preference                                                                                                                                   |
|------------|------------------------|----------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
|**Meaning** |The page that you visit.|Available fields to be edited.    |Available preference to be edited.                                                                                                            |
|**Example** |www.facebook.com        |etag, referer, cookie, user-agent.|**etag** - Allow, Block <br> **referer** - block, allow, domain-only <br> **cookie** - clean, keep <br> **user-agent** - generic, allow, block|
