# ![firewall tag helpers](https://www.asp-waf.com/Images/Documentation/tag.png) FireWall Tag Helpers

You can enable the firewall tag helpers for your razor pages by modifying your projects __ViewImports.cshtml_ to include 
````C#
@using Walter.Web.FireWall
@addTagHelper *, Walter.Web.FireWall
````
After you have done that you have the following attributes and tags that can help you

* firewall-detect attribute 