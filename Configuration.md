Configuration
==========================

These endpoints deal with adjusting server settings.

## Endpoints

### togglewebserver

**Usage:** Will enable or disable the built in webserver for hosting your interface on your servers machine. Send either true or false. 
**Required Fields:** apiKey, args

```json
{"statusUpdated":true,"useWebServer":"false"}
```

### changewebserverport

**Usage:** Will change the port of the built in webserver, send the port number as your argument.
**Required Fields:** apiKey, args

```json
{"statusUpdated":true,"useWebServer":"false"}
```
### changewebfilepath

**Usage:** Will change where static web files are loaded from on your server, send the path as your argument.
**Required Fields:** apiKey, args

```json
{"statusUpdated":true,"webFilePath":"D:/Documents/Visual Studio 2013/Projects/RemoteTaskServer/web/"}
```
### changetaskserverport

**Usage:** This will change the default port of the Ulterius server, send the port as your argument.
**Required Fields:** apiKey, args

```json
{"statusUpdated":true,"taskServerPort":"8387"}
```

### changenetworkresolve

**Usage:** This will choose if when scanning networks, the server should resolve for a name, disabling speeds up the *requestNetworkInformation* call, send true or false as your argument.
**Required Fields:** apiKey, args

```json
{"statusUpdated":true,"resolveNetworks":"true"}
```

### getcurrentsettings

**Usage:** This will return all your current settings. 
**Required Fields:** apiKey

```json
{"UseWebServer":"false","WebServerPort":"9999","WebFilePath":"D:/Documents/Visual Studio 2013/Projects/RemoteTaskServer/web/","TaskServerPort":"8387","SkipHostNameResolve":"true"}
```
