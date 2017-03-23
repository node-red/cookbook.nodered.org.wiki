These are notes and ideas prior to writing a recipe for the cookbook.

What needs to be done to make NR secure when exposed to the Internet?

- Always use HTTPS to encrypt the traffic between the client browser and the Node-RED service

  Can use NR itself to host the cert (see [my script](https://github.com/TotallyInformation/SelfSigned-Cert-Creator)), use a front-end proxy (NGINX, HA-Proxy or Apache web) or use an external 3rd party service such as Cloudflare.

- Consider using a non-standard IP PORT >1024

  Obscures the fact that it is Node-RED, mitigates against automated attacks. Use >1024, lower ports may open privileged access.
- Apply protection to the editor and admin API (using the built-in password security adminAuth or using ExpressJS middleware)
- Apply protection to the user interface pages (using the built in password security httpNodeAuther and httpStaticAuth or using ExpressJS middleware)
- Consider putting Node-RED behind an reverse proxy such as NGINX, HAproxy or Apache Web Server. Or IIS on Windows/Azure.

  Can use those to terminate https, possibly provide a login front-end, mitigate various attacks and potentially provide better performance. [Phusion Passenger](https://www.phusionpassenger.com/) can also help with Node.JS performance and keeping things running.

- Consider preventing direct access to the Node-RED web service by using a content delivery network such as Cloudflare

  Can use that to provide better https security and to mitigate various attacks. Only allow Internet access to NR from Cloudflare. All external traffic is then forced through the CDN.

# Alternatives

[ngrok](https://ngrok.com/) is able to create a secure link from a machine on the internal network via an externally hosted site. The basic service is designed primarily for testing but should work well. It is particularly useful for setting up HTTPS callback locations for API connections such as the Facebook API which doesn't work with self-signed certificates. Just remember that you are effectively creating a point connection to a specific IP/port inside your local network. [Example](http://javascript-jedi.com/facebook-messenger-chatbot-redbot/).

# Other Notes for incorporating:

- [Discussion on JWT and front-end reverse proxies](https://groups.google.com/forum/#!searchin/node-red/http$20in$20authentication|sort:relevance/node-red/NVDi0ko-qs0/VFQIt4sCAgAJ) with a resulting blog post [here](https://www.compose.com/articles/authenticating-node-red-with-jsonwebtoken/) and the [node-red-contrib-auth](https://www.npmjs.com/package/node-red-contrib-auth) node which provides helpers for simple JWT based auth (it doesn't actually do the auth though).
- Using basic auth with the http in node
  
  You need https otherwise you are exposing the login data to the Internet. Basic auth will pass a header which can be checked downstream of the http in node. You have to turn on basic auth for all paths though, using the httpNodeAuth setting unless you can persuade the calling entity to send the auth header without being requested.