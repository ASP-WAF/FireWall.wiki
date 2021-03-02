# ![firewall tag helpers](https://www.asp-waf.com/Images/Documentation/tag.png) User Types Content filtering
There are times where a razor page will be fine of only one element was not visible for a given type of user, well this tag-helper is made just for that. it allows the suppression of content if a user is or isn't associated with a given firewall user type.

User types are detected and persisted on the user by the firewall and the user will maybe flagged with one or some of these values  
* **NotDiscovered** The user type is not been discovered at this moment
* **IsHuman** The user type has been discovered and is a human
* **IsSearchEngine** The user is a search engine supported by the SearchEngine enum
* **IsIsp** The user is coming from a cloud data centre, could be an Internet service provider or a scrubbing engine
* **IsBot** The user type is an automated process interacting with your endpoint
* **IsMalicious** The consumer is known to be malicious (is a behaviour and not a user type therefore not included in anyone)
* **IsUsingDeveloperTools** The consumer is known to be using developer tools (is a behaviour and not a user type therefore not included in anyone)
* **IsCrossSiteUser** User is consuming resources from like the script from another domain
* **IsCrossSiteSubmitting** User executed a HttpPost, HttpDelete, or an HttpPut to the web application from another domain

## How to use the user types helper
The following sample shows how to create a navigation tree and redirect malicious users and bots to a Honey-Pot
````HTML
<ul>
    <li firewall-userTypes-allowed="IsHuman | IsSearchEngine" 
        firewall-userTypes-is-NotDiscovered="true" 
        firewall-userTypes-is-bot="false" firewall-userTypes-is-Malicious="false">
        <a asp-action="Login" asp-controller="Account">login to view the movie</a>
    </li>
    <li firewall-userTypes-is-bot="true" 
        firewall-userTypes-is-Malicious="true">
        <a asp-action="Login" asp-controller="honeypot">login to view the movie</a>
    </li>    
</ul>
````
The `<li>` element has a set of allowed user type and a set or blocked user types, you can assign, either way, even duplicates are no issue just understand that a user that is blocked will be blocked even if he has an association in the allowed section, a malicious user is blocked even as a user is allowed. 

The following ways can be used to configure user type filter attributes
* **firewall-userTypes-allowed** This attribute allows you to assign several values at the same time separating the user types by a `|` character
* **firewall-userTypes-blocked** This attribute allows you to assign several values at the same time separating the user types by a `|` character
* **firewall-userTypes-is-human** If set to `true` humans are allowed when `true `or blocked when `false`
* **firewall-userTypes-is-bot** If set to `true` BOT's are allowed when `true `or blocked when `false`
* **firewall-userTypes-is-SearchEngine** If set to `true` BOT's identified as search engines are allowed when `true `or blocked when `false`
* **firewall-userTypes-is-Malicious**  If set to `true` those that have been identified as malicious are allowed when `true `or blocked when `false`
* **firewall-userTypes-is-NotDiscovered** If set to `true` those that have not been identified as User, Bot or search engine will be allowed when `true `or blocked when `false`

If you indeed to block or allows any of the other user types as specified in the [IFireWallUser.UserType](https://firewallapi.asp-waf.com/html/T-Walter.Web.FireWall.UserTypes.htm) you need to integrate that in the `firewall-userTypes-allowed `or `firewall-userTypes-blocked` attributes.

### Demo
Have a look at the tag helper demo's in the [GEO Sample](https://github.com/ASP-WAF/FireWall/tree/master/Samples/IGeoFactory%20implementation) to help you in getting started with the firewall TagHelpers as well as extending the firewall as well as the firewall's geo-TagHelpers with an IP2Location geo service.



