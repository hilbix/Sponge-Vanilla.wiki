# Why Proxies?

Requiring a full Internet connection always must be considered very insecure.  If a server is exposed transparently to the Internet you need to employ a high effort to secure it against remote exploits.  [This ist known by all professionals](http://heise.de/-2731265).

Hence the easiest solution is to never do anything which requires a direct Internet connectivity, so you can do everything behind a firewall.

It's a pity that Minecraft is not prepared to support authentication without Internet connectivity (it's easy to implement a cryptographic token authentication for verification, so I am really puzzled why Minecraft has not implemented that as a fallback in case there is no Internet connectivity).  But this is a bug in Minecraft, and does not mean that you must do it with a full Internet connection always!

So there always is a good reason to install something while being offline.  So you know when something wants to pull from the Internet.  A Proxy gives you the opportunity to easily record what really goes on and perhaps needs to be downloaded if you want to do it if you have no Internet connectivity.

Also doing it offline always includes how to do it online.  Just leave away the Proxy part.

So all guides which do not include the offline variant can be considered to be incomplete.
