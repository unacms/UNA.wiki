Macros are special constructions which can be inserted in some text input (such as blog post or wiki). This construction is converted dynamically upon output. For example it's possible to insert join page into wiki page, or insert search results by some keyword into html block, it insert photo snippet into blog post. 

Constructions have the following syntax `{{~module:action:class[params]~}}` where:
- `module` internal module name, such as `bx_posts` or `system` for system calls
- `action` action name (which actually matches module service name but not all service calls are available to use for macros for security reasons)
- `params` JSON encoded string of parameters to pass to the call, which also matches parameters for the service call, params can be omitted if there is no parameters for the service call or parameters are optional
- `class` class name, in most cases it can be omitted

## Sample macros calls

**Show join form and online users count.**   
Add HTML block via Studio > Pages with the following content:
```
<h2>There are {{~system:get_count_online_profiles:TemplServiceProfiles~}} online users on the site, join the site to talk to them:</h2>
{{~system:create_account_form:TemplServiceAccount[{"no_login_text":true, "no_auth_buttons":true}]~}}

```




## List of macros for UNA 11.0.0






