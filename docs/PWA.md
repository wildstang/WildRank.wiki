# PWA

WildRank is a Progressive Web App or PWA, this comes with many potential benefits.

1. All the benefits of a web app: cross-device, linkable, secure, etc.
2. Offline: PWAs allow web apps to be installed like native applications.
3. One code base: no additional client or even necessarily server side code is needed.

## Requirements

In order to be recognized as a PWA most web browsers require the application to meet a series of [requirements](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Installable_PWAs). For the most part if you are running WildRank you do not need to care about these requirements, however, if you are running your own instance the requirements around security are relavent. Your instance must be served over HTTPS. If this is new to you I recommend using something like [linuxserver.io SWAG](https://docs.linuxserver.io/general/swag) to get yourself started.

## Installing

The steps to install the PWA vary between browsers. On desktop browsers you should see an "Install WildRank" button appear on the index. On mobile browsers the experience varies and isn't always possible. On Safari use the share menu and select "Add to Home Screen".

## Technical Description

### Manifest

There are two key files to the PWA. First is the web manifest in `manifest.webmanifest`. This manifest describes the application, where to find icons, and what colors the native window should use. It is pulled in from either of the HTML files with a simple link tag.
```
<link rel="manifest" href="manifest.webmanifest">
```

### Service Worker

The more important file is `pwa.js`. It is pulled in via `init.js`, only if the browser supports service workers.
```
if ('serviceWorker' in navigator)
{
    navigator.serviceWorker.register('pwa.js')
}
```
This file is concerned with making the application available offline. It first declares the name of the current application version, then an array of files that should be cached for offline access. Then 3 event listeners must be setup for the service worker.
- install
- fetch
- activate

Each of these events are trigger by various actions in the app. The purpose of the install event is to cache every file the app requires, so every file listed in the above array.
```
const CACHE = await caches.open(CACHE_NAME)
await CACHE.addAll(CACHE_LIST)
```
The fetch event is trigger every time the browser attempts to fetch a file from the web server. This middle man should based on the requested file and its cache status do at least one of the following.
- return the file from the cache
- fetch the file from the server
- add the file to the cache
```
await caches.match(e.request, {ignoreSearch: true})
if (R)
{
    return R
}
const RES = await fetch(e.request)
```
Finally there is the activate event. This event is primary used to check if there are out of date caches in the browser and deleting them.
```
if (key != CACHE_NAME)
{
    return caches.delete(key)
}
```

### Other Requirements

There are a few other important bits to get the PWA to work in the HTML files. First the viewport must be setup to be visible on all types of devices.
```
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, minimum-scale=1.0">
```
Then some of the theming and icons must be duplicated here.
```
<meta name="theme-color" content="#000080"/>
<link rel="apple-touch-icon" href="/assets/icon-192x192.png">
```

## In-App Cache Management

While the cache can be managed from the "Application" tab of the Developer Tools, WildRank has some build in tools to improve the experience. The primary view of this page is a table of the available caches and their contents. A good way to check the validity of the cache is to compare the version name to the current version as well as the size of each entry to their actual size on disk. If either of these vary there is likely out-of-date file in your cache.

### Purging Cache

The best way to update your cache is to first purge everything from the caches. Using the "Purge CACHE_NAME" button(s) on the right you can quickly delete the caches all together. It should automatically update the left side of the page.

### Offline Updates

If you don't have quick easy access to the internet or don't trust what your browser is putting into the cache you can update the application offline. By selecting the "Update App from Zip" button and providing a zip archive of the application, the existing app will detect necessary files from the zip and replace what is in the latest cache with those files. The best place to get one of these zips is to the [Github Releases Page](https://github.com/wildstang/WildRank/releases) and use the "Source code (zip)" link in your desired release. Alternatively, you can go to the [Github Repo](https://github.com/wildstang/wildrank) and use the "Download ZIP" button inside the "Code" button to download the branch you have selected.

### Caching Pictures from Server

In order to use team pictures offline the pictures must be downloaded into the cache. Right now the only way to do that is to first use the "Preload Event" button on the index to pull the list of pictures from both TBA and the WildRank server, then use the "Cache Pictures" button to store these pictures into the cache.

Pictures taken while offline will not save anywhere. Pictures while taken online will be uploaded and added to the local list of pictures but will not be immediately cached.