[Home](Home) / [Bootstrap](Bootstrap)

The `Bootstrap` folder contains the Bootstrap version used to compile the **SCSS** file `app.bootstrap.guideline.scss` into the homonymous **CSS** stylesheet `app.bootstrap.guideline.css` that can be imported into any derived application.

## 1. Update Bootstrap version 

For update Bootstrap version (4.1.3) visit [Get Bootstrap](https://getbootstrap.com/).

`\bootstrap\4.1.3\` update Bootstrap version folder content.

### 2. Update Bootstrap CSS styling definition

The `\bootstrap` folder contains the Bootstrap version used to compile the SCSS file app.bootstrap.guideline.scss into the homonymous CSS stylesheet app.bootstrap.guideline.css using SASS compiler.

>Live Sass Compiler Visual Studio Code extension. ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png)

>Live Sass Compiler Install [Live Sass Compiler Install](https://marketplace.visualstudio.com/items?itemName=ritwickdey.live-sass)

 The default Bootstrap CSS styling definition can be change by update `\bootstrap\4.1.3\app.bootstrap.guideline.scss` file.



* #### Standard color palette - Recommended keep unchanged.

```scss
   $theme-colors : (
    "blue" : #008FAA,
    "indigo" : #6610f2,
    "purple": #1D345C,
    "pink": #B51E83,
    "red": #DC4128,
    "orange": #fd7e14,
    "yellow": #FAA21B,
    "green": #006168,
    "teal": #45C1C0,
    "cyan": #17a2b8,
    "white": #fff,
    "gray": #6c757d,
    "gray-dark": #343a40,
 );
...
}
```

*  #### Functional color palette - Recommended to changed for customization color palette. ![RecommendedOK](https://user-images.githubusercontent.com/5030226/61053955-77d89900-a3e6-11e9-87bc-98a4ba63f046.png)
```scss
   $theme-colors : (
    "primary": #579599,
    "secondary": #45C1C0,
    "tertiary": #35456B,
    "navbar": #006168,
    "success": #28a745,
    "info": #17a2b8,
    "warning": #FAA21B,
    "danger": #DC4128,
    "light": #f8f9fa,
    "dark": #343a40,
    "neutral": #CDD3D9,
);
...
}
```

* #### Font style definition
```scss
...
 @import url(https://fonts.googleapis.com/css?family=Roboto+Slab:400,300,300italic,400italic,700,700italic);/*main font used throughout website*/

  $font-family-sans-serif:      'Roboto Sans', sans-serif;
  $font-family-monospace:       SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace !default;
  $font-family-base:            $font-family-sans-serif !default;
  $headings-font-family:        'Roboto Slab', sans-serif;
...
```


