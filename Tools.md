If you need tools for web performance optimization here is the best place to find it.

## Diagnostic

* [YSlow](http://yslow.org/)
* [PageSpeed](https://developers.google.com/speed/pagespeed/)
* [WebPageTest](http://www.webpagetest.org/)
* [DOM Monster](http://mir.aculo.us/dom-monster/)
* [SpeedCurve](http://speedcurve.com/)
* [DareBoost](https://www.dareboost.com/)

## Automation

* [Grunt](http://gruntjs.com/)
* [mod_pagespeed](https://developers.google.com/speed/pagespeed/mod)
* [ngx_pagespeed](http://ngxpagespeed.com/)

## HTML

### Avoid inline/embedded code

* [Assetgraph-builder](https://github.com/One-com/assetgraph-builder)

### Styles up top, Scripts down bottom

None.

### Minify your HTML

* [HTML Compressor](https://code.google.com/p/htmlcompressor/). Also available as a Grunt plugin: [grunt-htmlcompressor](https://github.com/jney/grunt-htmlcompressor)
* [HTML Minifier](http://kangax.github.com/html-minifier/). Also available as a Grunt plugin: [grunt-contrib-htmlmin](https://github.com/gruntjs/grunt-contrib-htmlmin)
* [Django HTMLmin](https://github.com/cobrateam/django-htmlmin)
* [grunt-contrib-htmlmin](https://github.com/gruntjs/grunt-contrib-htmlmin)

### Try out async

None.

## CSS

### Minify your Stylesheets

* [YUI Compressor](http://developer.yahoo.com/yui/compressor/)
* [CSS Minifier](http://www.cssminifier.com/)
* [cssmin.js](http://www.phpied.com/cssmin-js/)
* [CSSO](http://bem.info/tools/csso/)
* [grunt-contrib-cssmin](https://github.com/gruntjs/grunt-contrib-cssmin)

### Combining multiple CSS files

* [grunt-contrib-concat](https://npmjs.org/package/grunt-contrib-concat)
* [borschik](http://bem.info/articles/borschik/)
* [minify](https://code.google.com/p/minify/)

### Prefer <link> over @import

None.

## JavaScript

### Load 3rd party content asynchronously

None.

### Cache array lengths

None.

### Avoid document.write

None.

### Minimize Repaints and Reflows

None.

### Minify your script

* [YUI Compressor](http://developer.yahoo.com/yui/compressor/)
* [Google Closure Compiler](http://code.google.com/closure/compiler/)
* [UglifyJS](https://github.com/mishoo/UglifyJS)
* [grunt-contrib-uglify](https://github.com/gruntjs/grunt-contrib-uglify)

### Combine multiple JS files into one

* [grunt-contrib-concat](https://npmjs.org/package/grunt-contrib-concat)
* [borschik](http://bem.info/articles/borschik/)
* [minify](https://code.google.com/p/minify/)

## jQuery

### Always use the latest version of jQuery

None.

### Use for instead of each

None.

### Don't use jquery...

None.

## Images

### Use CSS Sprites

* [SpritePad](http://wearekiss.com/spritepad)
* [Compass Sprite Generator](http://compass-style.org/help/tutorials/spriting/)
* [SpriteMe](http://www.spriteme.org/)
* [Sprite Cow](http://www.spritecow.com/)
* [glue](https://github.com/jorgebastida/glue)
* [Texture Packer](http://www.codeandweb.com/texturepacker)
* [Stitches](http://draeton.github.com/stitches/)
* [Instant Sprite](http://instantsprite.com/)

### Data URI

* [mod_pagespeed](https://developers.google.com/speed/docs/mod_pagespeed/filter-image-optimize)
* [data: URI Generator](http://dopiaza.org/tools/datauri/index.php)
* [data-uri.js](https://github.com/heldr/datauri)
* [dataurl bash function (line 51)](https://github.com/mathiasbynens/dotfiles/blob/master/.functions)
* [PHF: Portable Hypertext Format](http://www.greywyvern.com/code/php/phf-demo)

### Don't rescale images in markup

None.

### Optimize your images

Online tools:

* [Kraken.io](http://kraken.io)
* [Smush.it](http://www.smushit.com)
* [TinyPNG](http://tinypng.org/)
* [JPEGmini](http://jpegmini.com/).*
* [Compressor.io](https://compressor.io/)

Desktop tools:

* [ImageOptim](http://imageoptim.com/) (Mac)
* [RIOT](http://luci.criosweb.ro/riot/download/) (Windows)
* [ImageAlpha](http://pngmini.com/) (Mac)
* [JPEGMini](http://jpegmini.com/) (Mac, iOS, soon Windows)
* [Trimage](http://trimage.org/) (Linux)

Commandline tools:

* [ImageOptim CLI](http://jamiemason.github.io/ImageOptim-CLI/)
* optipng
* pngout
* jpegtran
* gifsicle
* imgopt

### Optimize your SVG

Commandline tools:
* [SVGO](https://github.com/svg/svgo)

## Server

### Enable smart caching

None.

### GZIP

None.