When needed - you can request version information via JS API:

```js
chcp.getVersionInfo(callback);

function callback(err, data) {
  console.log('Current web version: ' + data.currentWebVersion);
  console.log('Previous web version: ' + data.previousWebVersion);
  console.log('Loaded and ready for installation web version: ' + data.readyToInstallWebVersion);
  console.log('Application version name: ' + data.appVersion);
  console.log('Application build version: ' + data.buildVersion);
}
```