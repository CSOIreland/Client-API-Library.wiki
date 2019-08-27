[Home](Home) / [Test](Test) / [Configuration](Test-Configuration)

### 1. `test\template\index.html` Configuration file.

`test\template\index.html` is the entry page for application (http://[domain.name]/client/3.0.0/test/index.html#) The file contains entries for Test Client API Library Java Script listed as below:

* api.constant.js ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png)
* api.config.js ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png) 
* api.library.js ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png)
* api.plugin.js ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png)

### Configuration entries at `/index.html` file.

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <!-- API Constant -->
    <script src="js/app.constant.js"></script>

    <!-- API Configuration -->
    <script src="js/app.config.js"></script>

    <!-- API Global -->
    <script src="js/app.global.js"></script>

    <!-- API Plugin -->
    <script src="js/app.plugin.js"></script>

    <!-- API Library -->
    <script src="js/app.library.js"></script>  
</head>

```

### 2. The entry page for application `Test` Web Site 

#### Screen shot of Version 3.0.0 `Test` Web Site and URL below: 

```json
http://[domain.name]/client/3.0.0/test/index.html#
```

![image](https://user-images.githubusercontent.com/5030226/62043023-586ba980-b1f7-11e9-853c-8075a47cebf7.png)

### 3. The `Test` folder content.

The `Test` folder contains templates definitions for Client API.

![image](https://user-images.githubusercontent.com/5030226/62050269-db493000-b208-11e9-9024-fd34d9ec07d0.png)

* ### 4. `test\config` - Test Client API Library config.json configuration file. .

`/config.json` contains development (debug) configuration parameters and constants.

**Each Deployment environment have specific version of `config.json` file:**

  * `test\config\config.json` - contains development (debug) `template` configuration parameters and constants.
  * `test\config\config.test` - Test environment version of `config.json`
  * `test\config\config.uat`  - UAT environment version of `config.json`
  * `test\config\config.live` - Lest environment version of `config.json`

>* ####  API end point URL configuration

```json
      {
	"url": {
		"api": {
			"public": "https://live-domain.extension/public/api.jsonrpc",
			"private": "https://live-domain.extension/private/api.jsonrpc"
		},
	},
	...
      }
```

>**Code usage example: `app.config.url.api.private`**

```javascript
api.ajax.jsonrpc.request(app.config.url.api.private, "PxStat.System.Settings.Language_API.Read", { LngIsoCode: null }, "app.create.initiate.callback.readLanguages");
```

>* ####  `Title ` configuration

```json
      {
          ...
         "title": "Title [Live]",
          ...
      }
```
>* ####  `Header` links configuration

```json
      {
	"url": {
		"api": {
			"public": "https://live-domain.extension/public/api.jsonrpc",
			"private": "https://live-domain.extension/private/api.jsonrpc"
		},
		"header": {
			"logo": {
				"alt": "YOUR LOGO HERE",
				"src": "image/logo.png"
			}
		},
	}
	...
      }
```

>* ####  `Footer` links configuration

```json
      {
	"url": {
		"footer": [
			{
				"text": "Home",
				"href": "https://domain.extension"
			},
			{
				"text": "Contact Us",
				"href": "https://domain.extension/contactus"
			},
			{
				"text": "Privacy",
				"href": "https://domain.extension/privacy"
			},
			{
				"text": "Copyright",
				"href": "https://domain.extension/copyright"
			}
		]
	},
	...
      }
```

>**Code usage example: `app.config.url.footer.length`**

```javascript
    var numLinks = app.config.url.footer.length;
```

>* ####  `cookieConsent` configuration

```json
"cookieConsent": {
		"palette": {
			"popup": {
				"background": "#45c1c0",
				"text": "#ffffff"
			},
			"button": {
				"background": "#006f74",
				"text": "#ffffff"
			}
		},
		"position": "top",
		"static": true,
		"content": {
			"message": "This website uses cookies. By browsing this website, you agree to our use of cookies.",
			"dismiss": "Close",
			"link": "More info",
			"href": "https://www.cso.ie/en/aboutus/lgdp/dataprotectiontransparency/websiteprivacystatement"
		}
	}
```

***


More details about the **Client API Library `/test`** at [Test](https://github.com/CSOIreland/Client-API-Library/wiki/Test).

