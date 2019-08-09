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
			"public": "https://dev-domain.extension/ws/public/api.jsonrpc",
			"private": "https://dev-domain.extension/ws/private/api.jsonrpc"
		},
	},
	...
      }
```

>**Code usage example: `app.config.url.api.private`**

```javascript
api.ajax.jsonrpc.request(app.config.url.api.private, "PxStat.System.Settings.Language_API.Read", { LngIsoCode: null }, "app.create.initiate.callback.readLanguages");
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

>* ####  `System language` configuration

```json
      {
	"language": {
		"iso": {
			"code": "en",
			"value": "English"
		}
	},
	...
      }
```

>**Code usage example: `app.config.language.iso.code`**

```javascript
   var systemLng = app.config.language.iso.code;
```


>* ####  `embargo` configuration time and day of the week

```json
      {
	"embargo": {
		"time": "11:00:00",
		"day": [
			1,
			2,
			3,
			4,
			5
		]
	},
	...
      }
```

>**Code usage example: `app.config.embargo.day`**

```javascript
   app.config.embargo.day
```

>* ####  `mask` configuration datetime/date mask for AJAX call, display, file, dateRangePicker and default

```json
      {
	"mask": {
		"datetime": {
			"ajax": "YYYY-MM-DDTHH:mm:ss",
			"display": "DD/MM/YYYY HH:mm:ss",
			"file": "YYYYMMDDTHHMMss",
			"dateRangePicker": "DD/MM/YYYY HH:mm",
			"default": "0001-01-01T0:00:00.000Z"
		},
		"date": {
			"ajax": "YYYY-MM-DD",
			"display": "DD/MM/YYYY"
		},
		"time": {
			"display": "HH:mm:ss"
		}
	...
      }
```

>* ####  `datatable` configuration

```json
      {
	"datatable": {
		"separator": {
			"thousand": {
				"ajax": "",
				"display": ","
			},
			"decimal": {
				"ajax": ".",
				"display": "."
			}
		}
	},
	...
      }
```

>**Code usage example: `app.config.mask.datetime.ajax`**

```javascript
   var start = moment(datePicker.startDate).format(app.config.mask.datetime.ajax);
   var end = moment(datePicker.endDate).format(app.config.mask.datetime.ajax);
```

>* ####  `entity` configuration specific for each application menu

```json
      {
	"entity": {
		"data": {
			"datatable": {
				"length": 100,
				"null": ".."
			},
			"threshold": {
				"soft": 1000,
				"hard": 1000000
			},
			"pagination": 10
		},
		"upload": {
			"threshold": {
				"soft": 1048576,
				"hard": 10485760
			},
			"timeout": 3600000
		},
		"build": {
			"threshold": {
				"soft": 1048576,
				"hard": 10485760
			},
			"timeout": 3600000
		},
		"release": {
			"comparison": {
				"threshold": {
					"soft": 1048576
				}
			}
		},
		"analytic": {
			"dateRangePicker": 29
		}
	...
      }
```

>**Code usage example: `app.config.entity.data.pagination`**

```javascript
   var numPages = Math.ceil(filteredResults.length / app.config.entity.data.pagination);
```

>* ####  `regex` configuration for regular expression validation input fields and sanitize.

```json
      {
	"regex": {
		"phone": {
			"pattern": "\\(\\+\\d{1,3}\\)\\s\\d+\\s\\d+\\s\\d+",
			"placeholder": "(+353) 21 452 2253"
		}
	},
	...
      }
```

>**Code usage example: `app.config.regex.phone.placeholder`**

```javascript
   $("#group-modal-create-group").find("[name = grp-contact-phone]").attr("placeholder", app.config.regex.phone.placeholder);
    $("#group-form-update-group").find("[name = grp-contact-phone]").attr("placeholder", app.config.regex.phone.placeholder);

```

>* ####  `plugin` configuration specific for plugin.

```json
      {
	"plugin": {
		"highcharts": {
			"enabled": true
		},
		"tinymce": {
			"apiURL": "https://cdn.tiny.cloud/1/{0}/tinymce/5/tinymce.min.js",
			"apiKey": ""
		}
	}
	...
      }
```

>**Code usage example: `app.config.plugin.tinymce.apiKey`**

```javascript
   var tinyMce = document.createElement('script');
  tinyMce.src = app.config.plugin.tinymce.apiURL.sprintf(app.config.plugin.tinymce.apiKey);
```

* ### `test\css` - Client API Library CSS styling.

  * `test\css\app.bootstrap.guideline.css` - Template styling definition for Client API Library app.bootstrap.guideline 

      [Get Bootstrap](https://getbootstrap.com/).

  * `test\css\app.bootstrap.override.css` - Template styling definition for Client API Library app.bootstrap.override.css.
  * `test\css\app.library.css` - Template styling definition for Client API Library app.library.css.
  * `test\css\app.media.css` - Template styling definition for Client API Library app.media.css.

* ### `test\entity` - Client API Library Navigation Menu templates.  

  * `test\entity\menu01\sample02\index.html` - Template HTML page for Client API Library index.html.
  * `test\entity\menu01\sample02\js\sample02.js` - Template Java Script code for Client API Library sample02.js.
  * `test\entity\menu01\sample02\css\sample02.css` - Template styling definition for Client API Library sample02.css.
  * `test\entity\menu01\sample03\index.html` - Template HTML page for Client API Library index.html.
  * `test\entity\menu01\sample03\js\sample02.js` - Template Java Script code for Client API Library sample03.js.
  * `test\entity\menu01\sample03\css\sample02.css` - Template styling definition for Client API Library sample03.css.
  * `test\entity\sample01\index.html` - Template HTML page for Client API Library index.html.
  * `test\entity\sample01\js\sample01.js` - Template Java Script code for Client API Library sample02.js.
  * `test\entity\sample01\css\sample01.css` - Template styling definition for Client API Library sample02.css.

* ### `test\js`  - Client API Library Java Scripts templates.  
  
  * `test\js\app.constant.js` - Template Java Script code for Client API Library app.constant.js.
  * `test\js\app.global.js` - Template Java Script code for Client API Library app.global.js.
  * `test\js\app.library.js` - Template Java Script code for Client API Library app.library.js.
  * `test\js\app.plugin.js` - Template Java Script code for Client API Library app.plugin.js.

* ### `test\template` - Basic templates of a web-application based on the Client API Library that can be used to either test the present library or as a canvas to start a new project (Client Application). 

  **`test\template\css` - folder.**

  * `test\template\css\footer.css` - Template styling definition for Client Application footer.css.
  * `test\template\css\header.css` - Template styling definition for Client Application header.css.
  * `test\template\css\navigation.css` - Template styling definition for Client Application navigation.css.

  **`test\template\js` - folder.**

  * `test\template\js\footer.js` - Template Java Script code for Client Application app.plugin.js.
  * `test\template\js\header.js` - Template Java Script code for Client Application app.plugin.js.
  * `test\template\js\navigation.js` - Template Java Script code for Client Application app.plugin.js.

  **`test\template\` - html component files.**

  * `test\template\footer.html` - Template HTML page for Client Application footer.html.
  * `test\template\header.html` - Template HTML page for Client Application header.html.
  * `test\template\modal.html` - Template HTML page for Client Application modal.html.
  * `test\template\navigation.html` - Template HTML page for Client Application navigation.html.
  * `test\template\spinner.html` - Template HTML page for Client Application spinner.html.



