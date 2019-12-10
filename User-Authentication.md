## Shibboleth
Shibboleth is being used to handle the NEU Single Sign On integration with the Active Directory. Upon authentication, the site assigns the appropriate member type and site based on the user's attributes. This happens in the [Humanities Commons plugin](https://github.com/NEU-Libraries/humanities-commons/blob/master/humanities-commons.php#L146).

Logic is in place to handle automatic group assignments as well, but that configuration has not been completed.

Shibboleth is the default authentication method on the commons, GSE, PHD, and gradstudent networks. To log in to these sites, visit [site_domain]/wp/wp-login.php

## Social Login
The NeXT network implements social login for Google and Twitter. Customizations for this are handled in the [HC Custom plugin](https://github.com/NEU-Libraries/hc-custom/blob/master/includes/northeastern-social-signon.php)