# References

If you need resources to learn about front-end performance here is the best place.

## General

### Books

* [Steve Souders - High Performance Web Sites](http://www.google.com/products?q=high+performance+web+sites&hl=en)
* [Steve Souders - Even Faster Web Sites](http://www.google.com/products?q=even+faster+web+sites&hl=en)

### Web

* [Yahoo! Best Practices](http://developer.yahoo.com/performance/rules.html)
* [Google Speed](https://developers.google.com/speed/pagespeed/?hl=pt-BR)
* [14 Rules for Faster-Loading Web Sites](http://stevesouders.com/hpws/rules.php)
* [FrontEnd Development Guidelines](http://taitems.github.com/Front-End-Development-Guidelines/)
* [Front-end performance for web designers and front-end developers](http://csswizardry.com/2013/01/front-end-performance-for-web-designers-and-front-end-developers/)
* [Performance Calendar](http://calendar.perfplanet.com/2012/)

### People

* [Steve Souders](http://stevesouders.com)
* [Stoyan Stefanov](http://www.phpied.com/)
* [Ilya Grigorik](http://www.igvita.com/)
* [Marcel Duran](https://github.com/marcelduran)

### Tools

* [YSlow](http://yslow.org/)
* [PageSpeed](https://developers.google.com/speed/pagespeed/)
* [WebPageTest](http://www.webpagetest.org/)

## HTML

### 24 - Avoid inline/embedded code

* [Yahoo! Best Practices - Make JavaScript and CSS External](http://developer.yahoo.com/performance/rules.html#external)
* [Perf Calendar - Make your mobile pages render in under one second](http://calendar.perfplanet.com/2012/make-your-mobile-pages-render-in-under-one-second/)

### 23 - Styles up top, Scripts down bottom

* [Google Speed - Move CSS to <head>](https://developers.google.com/speed/docs/pss/MoveCSSToHead)
* [Yahoo! Best Practices - Put Stylesheets at the Top](http://developer.yahoo.com/performance/rules.html#css_top)

### 22 - Minify your HTML

* [Google Speed - Minify HTML](https://developers.google.com/speed/docs/best-practices/payload?hl=pt-BR#MinifyHTML)

### 21 - Try out async

* [Google Speed - HTML5 Performance](http://code.google.com/speed/articles/html5-performance.html)

## CSS

### 20 - Minify your Stylesheets

* [Yahoo! Best Practices - Minify JavaScript and CSS](http://developer.yahoo.com/performance/rules.html#minify)
* [Google Speed - Minify CSS](https://developers.google.com/speed/docs/best-practices/payload?hl=en#MinifyCSS)

### 19 - Combining multiple CSS files

* [Google Speed - Combine CSS](https://developers.google.com/speed/docs/best-practices/rtt#CombineExternalCSS)

### 18 - Prefer <link> over @import

* [Steve Souders - Don't use import](http://www.stevesouders.com/blog/2009/04/09/dont-use-import/)
* [Yahoo! Best Practices - Choose <link> over @import](http://developer.yahoo.com/performance/rules.html#csslink)
* [Google Speed - Avoid CSS @import](https://developers.google.com/speed/docs/best-practices/rtt#AvoidCssImport)

## JavaScript

### 17 - Load 3rd party content asynchronously

* [Stoyan Stefanov - Social Button BFFs](http://www.phpied.com/social-button-bffs/)

### 16 - Cache array lengths

* [Front-End Development Guidelines - JavaScript Loop Cache Array Length](http://taitems.github.com/Front-End-Development-Guidelines/#javascriptLoopCacheArrayLength)

### 15 - Avoid document.write

* [Steve Souders - Don't docwrite scripts](http://www.stevesouders.com/blog/2012/04/10/dont-docwrite-scripts/)

### 14 - Minimize Repaints and Reflows

* [Front-End Development Guidelines - JavaScript Reflow](http://taitems.github.com/Front-End-Development-Guidelines/#javascriptReflow)
* [Nettuts - 10 ways to instantly increase your jQuery performance](http://net.tutsplus.com/tutorials/javascript-ajax/10-ways-to-instantly-increase-your-jquery-performance/)

### 13 - Minify your script

* [Yahoo! Best Practices - Minify JavaScript and CSS](http://developer.yahoo.com/performance/rules.html#minify)

### 12 - Combine multiple JS files into one

* [Google Speed - Combine external JS](https://developers.google.com/speed/docs/best-practices/rtt#CombineExternalJS)

## jQuery

### 11 - Always use the latest version of jQuery

* [Addy Osmani - jQuery Proven Performance Tips & Tricks - #13](http://addyosmani.com/jqprovenperformance/)

### 10 - use for instead of each

* [JSPerf - jquery.each vs for loop](http://jsperf.com/jquery-each-vs-for-loop/194)
* [JSFiddle - native loop vs jquery.each](http://jsfiddle.net/martinaglv/NcRsV/)

### 9 - Don't use jquery...

* [Addy Osmani - jQuery Proven Performance Tips & Tricks - #43](http://addyosmani.com/jqprovenperformance/)
* [JSPerf - $(this).attr('id') vs this.id](http://jsperf.com/como-perder-peso-this-attr-id-vs-this-id)

## Images

### 8 - Use CSS Sprites

* [Google Speed - CSS Sprites](https://developers.google.com/speed/docs/best-practices/rtt?hl=en#SpriteImages)
* [Yahoo! Best Practices - Optimize CSS Sprites](http://developer.yahoo.com/performance/rules.html#opt_sprites)
* Sprite Tools:
    * [Texture Packer](http://www.codeandweb.com/texturepacker)
    * [SpritePad](http://wearekiss.com/spritepad)
    * [Compass](http://compass-style.org/help/tutorials/spriting/)
    * [SpriteMe](http://www.spriteme.org/)
    * [Sprite Cow](http://www.spritecow.com/)
    * [glue](https://github.com/jorgebastida/glue)

### 7 - Data URI

* [CSS Tricks - Data URIs](http://css-tricks.com/data-uris/)
* [Google Speed - Mobile](https://developers.google.com/speed/articles/mobile)

### 6 - Don't rescale images in markup

* [Yahoo! Best Practices - Don't Scale Images in HTML](http://developer.yahoo.com/performance/rules.html#no_scale)
* [Google Speed - Specify image dimensions](https://developers.google.com/speed/docs/best-practices/rendering?hl=pt-BR#SpecifyImageDimensions)

### 5 - Optimize your images

* [Yahoo! Best Practices - Optimize images](http://developer.yahoo.com/performance/rules.html#opt_images)
* [Google Speed - Optimize images](https://developers.google.com/speed/docs/best-practices/payload?hl=pt-BR#CompressImages)

## Server

### 4 - Enable smart caching

* [Yahoo! Best Practices - Add Expires or Cache-Control headers](http://developer.yahoo.com/performance/rules.html#expires)
* [Google Speed - Caching](https://developers.google.com/speed/docs/best-practices/caching?hl=pt-BR)

### 3 - GZIP

* [Yahoo! Best Practices - Gzip components](http://developer.yahoo.com/performance/rules.html#gzip)
* [Google Speed - Enable compression](https://developers.google.com/speed/docs/best-practices/payload?hl=pt-BR#GzipCompression)