<img alt="Workbox Logo" src="https://developers.google.com/web/tools/workbox/images/Workbox-Logo-Grey.svg" height="75px" align="middle"/>

# PWA implementation using Google's Workbox
Using Google's Workbox for PWA service worker implementation allows for both high levels of customization and abstraction when it comes to creating our service worker.
```javascript
importScripts(
  'https://storage.googleapis.com/workbox-cdn/releases/6.1.1/workbox-sw.js'
);

workbox.recipes.pageCache();
workbox.recipes.googleFontsCache();
workbox.recipes.staticResourceCache();
workbox.recipes.imageCache();
workbox.recipes.offlineFallback();
```
As shown above recipes allow us to abstract away the details of commonly used service worker patterns, while Workbox itself allows room for customization down the line should the need arise.

### Useful Links
* [Workbox documentation](https://developers.google.com/web/tools/workbox)