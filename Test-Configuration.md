[Home](Home) / [Test](Test) / [Configuration](Test-Configuration)

### `test\template\index.html` Configuration file.

`test\template\index.html` is the entry page for application (http://[domain.name]/client/3.0.0/test/index.html#) The file contains entries for Test Client API Library Java Script listed as below:

* api.constant.js ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png)
* api.config.js ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png) 
* api.library.js ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png)
* api.plugin.js ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png)
* api.plugin.dragndrop.js ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png)

#### Screen shot of Version 3.0.0 `Test` Web Site and URL below: 

```json
http://[domain.name]/client/3.0.0/test/index.html#
```


![image](https://user-images.githubusercontent.com/5030226/62043023-586ba980-b1f7-11e9-853c-8075a47cebf7.png)

### The `Test` folder contains templates definitions for Client API.

![image](https://user-images.githubusercontent.com/5030226/62050269-db493000-b208-11e9-9024-fd34d9ec07d0.png)

* ### `test\` - html and Java Script files for Client Application test page.
This is the entry page for the application. The file contains all necessary CSS and JavaScript resources as well as the HTML structure to display the Test Client Side of the Application.

  * `test\template\index.html` - Template HTML page for Client Application index.html.
  * `test\template\index.js` - Template Java Script code for Client Application index.js.

* ### `test\config` - Client API Library config files.

  * `test\config\config.json` - contains development (debug) `template` configuration parameters and constants.
  * `test\config\config.test` - Test environment version of `config.json`
  * `test\config\config.uat`  - UAT environment version of `config.json`
  * `test\config\config.live` - Lest environment version of `config.json`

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



