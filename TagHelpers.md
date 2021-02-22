The .Net framework will render a razor page using HTML tags as well as custom tags. 
This section explains how to use custom attributes to suppress or show content in your web application's output.
 
# ![firewall tag helpers](https://www.asp-waf.com/Images/Documentation/tag.png) FireWall Tag Helpers

You can enable the firewall tag helpers for your razor pages by modifying your projects __ViewImports.cshtml_ to include 
````C#
@using Walter.Web.FireWall
@addTagHelper *, Walter.Web.FireWall
````
After you have done that you have the following attributes and tags will be available to you:
* **firewall-detect attribute** a helper method used to inject user detection script into the page [learn more](TagHelpers-firewall-detect)
* **firewall-userTypes attribute** a helper method blocking content from rendering that is of the wrong user type [learn more](TagHelpers-firewall-userTypes)
* **firewall-geo-block** a helper method blocking content from rendering that is being requested from a wrong geographical region [learn more](TagHelpers-Firewall-Geo-Block)

### The FireWall is made to block or redirect not to generate content
One common theme in all tag helpers is that they **allow ** or **remove ** content, they have no other function. You can navigate to the online documentation for the tag helpers by [visiting the online documentation](https://firewallapi.asp-waf.com/?topic=html/N-Walter.Web.FireWall.TagHelpers.htm) as well as study the sample applications 