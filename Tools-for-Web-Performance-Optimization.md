# Tools for Web Performance Optimization

If you need tools to improve front-end performance here is the best place.

## Diagnostic

* [YSlow](http://yslow.org/)
* [PageSpeed](https://developers.google.com/speed/pagespeed/)
* [WebPageTest](http://www.webpagetest.org/)

## Automation

* [Grunt](http://gruntjs.com/)
* [mod_pagespeed](https://developers.google.com/speed/pagespeed/mod)

## HTML

### 24 - Avoid inline/embedded code

* [Assetgraph-builder](https://github.com/One-com/assetgraph-builder)

### 23 - Styles up top, Scripts down bottom

None.

### 22 - Minify your HTML

* [HTML Compressor](https://code.google.com/p/htmlcompressor/). Also available as a Grunt plugin: [grunt-htmlcompressor](https://github.com/jney/grunt-htmlcompressor)
* [HTML Minifier](http://kangax.github.com/html-minifier/). Also available as a Grunt plugin: [grunt-contrib-htmlmin](https://github.com/gruntjs/grunt-contrib-htmlmin)
* [Django HTMLmin](https://github.com/cobrateam/django-htmlmin)

### 21 - Try out async

None.

## CSS

### 20 - Minify your Stylesheets

* [YUI Compressor](http://developer.yahoo.com/yui/compressor/)
* [CSS Minifier](http://www.cssminifier.com/)
* [cssmin.js](http://www.phpied.com/cssmin-js/)

### 19 - Combining multiple CSS files

* [grunt-contrib-concat](https://npmjs.org/package/grunt-contrib-concat)

### 18 - Prefer <link> over @import

None.

## JavaScript

### 17 - Load 3rd party content asynchronously

None.

### 16 - Cache array lengths

None.

### 15 - Avoid document.write

None.

### 14 - Minimize Repaints and Reflows

None.

### 13 - Minify your script

* [YUI Compressor](http://developer.yahoo.com/yui/compressor/)
* [Google Closure Compiler](http://code.google.com/closure/compiler/)
* [UglifyJS](https://github.com/mishoo/UglifyJS)

### 12 - Combine multiple JS files into one

* [grunt-contrib-concat](https://npmjs.org/package/grunt-contrib-concat)

## jQuery

### 11 - Always use the latest version of jQuery

None.

### 10 - use for instead of each

None.

### 9 - Don't use jquery...

None.

## Images

### 8 - Use CSS Sprites

* [SpritePad](http://wearekiss.com/spritepad)
* [Compass Sprite Generator](http://compass-style.org/help/tutorials/spriting/)
* [SpriteMe](http://www.spriteme.org/)
* [Sprite Cow](http://www.spritecow.com/)
* [glue](https://github.com/jorgebastida/glue)
* [Texture Packer](http://www.codeandweb.com/texturepacker)

### 7 - Data URI

* [mod_pagespeed](https://developers.google.com/speed/docs/mod_pagespeed/filter-image-optimize)
* [data: URI Generator](http://dopiaza.org/tools/datauri/index.php)
* [data-uri.js](https://github.com/heldr/datauri)

### 6 - Don't rescale images in markup

None.

### 5 - Optimize your images

Online tools:

* [Kraken.io](http://kraken.io)
* [Smush.it](http://www.smushit.com)
* [TinyPNG](http://tinypng.org/)
* [JPEGmini](http://jpegmini.com/).*

Desktop tools:

* [ImageOptim](http://imageoptim.com/) (Mac)
* [RIOT](http://luci.criosweb.ro/riot/download/) (Windows)
* [ImageAlpha](http://pngmini.com/) (Mac)

Commandline tools:

* pngout
* jpegtran
* gifsicle
* imgopt

## Server

### 4 - Enable smart caching

None.

### 3 - GZIP

None.