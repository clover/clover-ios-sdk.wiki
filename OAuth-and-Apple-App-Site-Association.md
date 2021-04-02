During the OAuth flow, following login, the Ecomm web site will need to redirect back to your app.  This is done using the Apple App Site Association.  Follow this guide to configure your server to support.

# Overview
Apple App Site Association works by placing a configuration file on a server that you control that tells iOS to launch your app when a particular URL is requested from your server.  iOS knows to look for this file on installation by the entitlement you set up in your app, which registers this app as associated with your domain.

---
**NOTE** 
 
This configuration file is pulled only once, on installation of your app.  This of course means that if you update the configuration file, you will need to perform a full uninstall and reinstall of your app before iOS will fetch it again.

The configuration will be pulled using HTTPS only, so ensure your server is configured to support HTTPS.

---

# Configuring Your Server
In the home folder of your server, create a file titled `apple-app-site-association`.  The contents of the file should be as follows, substituting your Team ID and Bundle ID:

    {
        "applinks": {
            "apps": [],
            details": [  
            {
                "appID": "<TEAM_ID>.<BUNDLE_ID>",  
                "paths": ["/OAuthResponse/*"]
            }]  
        }  
    }  


---
**NOTE**

The apple-app-site-association file does not have an extension, but your server still needs to return a content type of application/json when the file is requested or iOS will likely not parse it properly.  See the specific documentation for your server for configuration.

---

# Configuring Your App
Open your App's `Target` configuration, and click the "+" button to add a Capability.  Find `Associated Domain`, and add it.  Then in the configuration for Domains, add or edit the domains to include `applinks:<your.domain.com>`.  It is important to include the `applinks:` before your domain.

# Handling the Incoming Message
**SwiftUI:**  
Add the following code to your starting view in your app:

    .onOpenURL(perform: { url in
        OAuthTokenManager.shared.receivedAppCode(url: url)
    })

This takes the received url string, which includes the OAuth token, and passes it along to OAuthTokenManager for processing and proper storage in Keychain.

---
**NOTE**

In SwiftUI, the onOpenURL can now be added to any View.  In this case, the view that you add it to does not make any difference, since we're only acting on the Singleton instance of OAuthTokenManager.

---