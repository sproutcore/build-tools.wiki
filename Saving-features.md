A separate page for describing the different needs and configurations for the saving procedure(s). The starting point is the text taken from the Abbot features page, but altered to describe things in more detail.

Saving: There are quite a few possible scenarios to be supported:
  a. relative builds: When deploying in environments like a CouchApp or
     Phonegap/Cordova, or simply an app on disk which doesn't need a network
     connection, the end result should be a build with relative paths.
  b. absolute builds: When deploying on a "normal" webserver, absolute paths are
     a vital ingredient to optimize browser caching.
  c. absolute builds with hashed paths: To further optimize browser caching, having
     a content hash in the path or filename is extremely useful.

In addition it is useful to be able to define post-build tasks, especially in
environments like PhoneGap.
