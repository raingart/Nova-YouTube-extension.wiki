### Google in January 2023 will disable the ability to update extensions using Manifest v2.
#
I tried updating the manifest to v3. But was unsuccessful.

It is likely that **the current version the last one published on the chrome web store.**
UPD: The extension will be unavailable in the store.

**NOVA development will continue but only the [userscript](https://openuserjs.org/scripts/raingart/Nova_YouTube) version**


<details>
  <summary>How To Install A UserScript</summary>

  [video](https://www.youtube.com/results?search_query=How+To+Install+A+UserScript)

  I am testing and using [violentmonkey](https://violentmonkey.github.io/).
</details>

#
To fix this, you will probably have to change the architecture of the extension or the assembly method. But I am no longer interested in it.

I published a draft [manifest.v3 file](https://github.com/raingart/Nova-YouTube-extension/blob/manifest.v3/manifest.json) . If anyone has the ability to get this to work.

Manual
* https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/script-src
* https://www.uriports.com/blog/creating-a-content-security-policy-csp/
* https://stackoverflow.com/questions/67439012/chrome-extension-manifest-v3-content-security-policy
* https://stackoverflow.com/a/71539050