These are notes and ideas prior to writing a recipe for the cookbook.

# How to connect Node-RED to the Internet?

If you don't know anything about networking, you might need to read the quick explanation lower down.

For Node-RED to be accessible from the Internet, you will need to know your public IP address. Internally to your local network, you might point your browser at http://192.168.1.2:1880/ui for example but that is meaningless on the Internet as it is a local-only address. Now even if you know the external address, it will fail to connect to Node-RED for 2 reasons.

Firstly, your router's firewall will reject all incoming requests by default. So you have to change the firewall to allow inbound traffic on port 1880 (see the security section on why you might want to change that).

Secondly, the router does not, by default, know how to route traffic from that inbound request to the correct internal destination. To resolve that, you have to set up a Network (and/or Port) Address Translation (NAT/PAT) entry that links requests _from_ any address on port 1880, _to_ 192.168.1.2 on port 1880.

Of course, IP addresses are not terribly friendly so you might want to set up a name. This is done using a public DNS (Domain Name Service). If you want your own name, you will need to register a "domain name" for which there is a small annual cost. There are, however, some services that will give you a sub-domain name for free, have a look for "dynamic DNS" services. The other reason to use a dynamic DNS service is that many ISP's don't give out permanently fixed addresses (because they are in short supply) - so your public IP address may change from time-to-time. Once you have your name and have associated it with your public IP address, and have set up your router/firewall appropriately, you can access Node-RED from the Internet using a name like: http://donald.duck.com:1880/ui.

Now carry on and read why you should immediately (within a few seconds) pull the plug! Make it secure, do not assume that nobody is interested in you. Though it may be true, the bots out there don't care whether you are famous, important or otherwise noteworthy, they are mainly only looking for a tiny foothold and it is fully automated. On a brand new public IP address, connected for the first time, it typically takes less than 30 seconds for automated hacking attempts to start.

# What needs to be done to make NR secure when exposed to the Internet?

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

# Explanation of network basics

Let's assume that you are running Node-RED on a device inside your home or small office network. Between your network and the outside world, you are likely to have a "Router". Note that, in larger installations, you may have much more including a dedicated firewall.

A SOHO (Small Office/Home Office) or consumer router also contains firewall capabilities. The router part is responsible for taking traffic from your network and routing it to the outside world and visa-versa. The firewall part is responsible for preventing unwanted traffic getting into your network (on better routers, it can also add protections to outgoing traffic too).

The other issue of note is how things on networks are addressed. These days, something called TCP/IP is the main protocol for network traffic. Identifications of devices (the actual network card) is done using something called a MAC address that we don't need to worry about. But a service end point (such as a web server) is identified firstly using an IP address and then by a _port_. The default port for Node-RED is 1880 though this can be changed in the settings. The port for each service must be unique both at the IP address and the device levels. 

IP addresses have 2 versions v4 and v6. We will discount v6 for now. An IPv4 address has 4 numbers from 0-255 separated by dots. Some addresses are reserved for special use and most are publicly pre-allocated. In SOHO/Home environments you will generally only see addresses starting with 192.168.n.n, you might occasionally see addresses starting with 10.n.n.n

These addresses are not for use on the Internet, they are reserved for private networks like your home or small office (or not so small offices!).

So when you run Node-RED on a device, the device has an IP address, lets say 192.168.1.2 and the Node-RED service opens a port on that address, generally 1880. But this is a non-routable/non-Internet address and your router will rightly refuse to route it outside your local network.

Not terribly helpful! That's where something called Network Address Translation (NAT) comes in. When your service using a non-routable address wants to reach out to the Internet, the router is configured to translate your internal address to the external address for your Internet connection. That is assigned by your ISP from a range of registered, routable addresses.

The router then keeps track of what connections have been made so that return traffic gets back to the right place.

Now, if you want to allow someone/thing on the Internet to get access to a service running on your local network, the router requires a table to translate the other way. There are a couple of ways to do that, your router manual should lead you through it (you can use NAT/PAT or a DMZ). The firewall will also need changing to allow inbound traffic.
