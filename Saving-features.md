A separate page for describing the different needs and configurations for the saving procedure(s). The starting point is the text taken from the Abbot features page, but altered to describe things in more detail.

Saving: There are quite a few possible scenarios to be supported:

# Relative builds 

When deploying in environments like a CouchApp or Phonegap/Cordova, or simply an app on disk which doesn't need a network connection. The end result should be a build with relative paths. This relative build should support the following:
 1. SproutCore stored as central shared resource between all apps
    1. The SproutCore frameworks as one JS and CSS file.
    2. The SproutCore frameworks as separate JS and CSS files, one per framework
 2. SproutCore stored with each app individually
    1. SproutCore stored separately as one JS and CSS file, and the app + supportive frameworks as one JS and CSS file.
    2. SproutCore stored separately as one JS and CSS file, and the app + supportive frameworks each as a separate JS and CSS file
    3. SproutCore, app + supportive frameworks stored as a single JS + CSS file.

    1. Sproutcore scripts and stylesheets separately bundled from the application, and every application has its own copy of SproutCore. This is the easiest for deploying in a CouchDB database, as every application essentially is its own document, where the index.html, scripts, stylesheets and images are attached to that document. It might be possible to create a central sproutcore document where the apps of the same project can point to, but this requires special preparation of the urls created by sc_static, as well as the urls in the index.html. Another reason is that if the app code is different, the caching of the database can work more efficiently. In this case the code and stylesheets of the supportive frameworks are included with those of the app.
    2. Sproutcore scripts and stylesheets bundled together with the scripts and stylesheets from the application itself, as well as all other supportive frameworks. (Easiest with a Cordova deploy)
    3. SproutCore scripts and stylesheets separately packed, and all the other supportive frameworks packed each individually as a separate JS and CSS file. (no specific example here).
  2. absolute builds: When deploying on a "normal" webserver, absolute paths are a vital ingredient to optimize browser caching.
  3. absolute builds with hashed paths: To further optimize browser caching, having
     a content hash in the path or filename is extremely useful.

In addition it is useful to be able to define post-build tasks, especially in
environments like PhoneGap.