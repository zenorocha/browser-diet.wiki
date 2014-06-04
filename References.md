If you need resources to learn about web performance optimization here is the best place.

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

## HTML

### Avoid inline/embedded code

* [Yahoo! Best Practices - Make JavaScript and CSS External](http://developer.yahoo.com/performance/rules.html#external)
* [Perf Calendar - Make your mobile pages render in under one second](http://calendar.perfplanet.com/2012/make-your-mobile-pages-render-in-under-one-second/)

### Styles up top, Scripts down bottom

* [Google Speed - Move CSS to head](https://developers.google.com/speed/docs/pss/MoveCSSToHead)
* [Yahoo! Best Practices - Put Stylesheets at the Top](http://developer.yahoo.com/performance/rules.html#css_top)
* [Google Speed - Put styles before scripts](https://developers.google.com/speed/docs/best-practices/rtt#PutStylesBeforeScripts)

### Minify your HTML

* [Google Speed - Minify HTML](https://developers.google.com/speed/docs/best-practices/payload?hl=pt-BR#MinifyHTML)

### Try out async

* [Google Speed - HTML5 Performance](http://code.google.com/speed/articles/html5-performance.html)

## CSS

### Minify your Stylesheets

* [Yahoo! Best Practices - Minify JavaScript and CSS](http://developer.yahoo.com/performance/rules.html#minify)
* [Google Speed - Minify CSS](https://developers.google.com/speed/docs/best-practices/payload?hl=en#MinifyCSS)

### Combining multiple CSS files

* [Google Speed - Combine CSS](https://developers.google.com/speed/docs/best-practices/rtt#CombineExternalCSS)

### Prefer <link> over @import

* [Steve Souders - Don't use import](http://www.stevesouders.com/blog/2009/04/09/dont-use-import/)
* [Yahoo! Best Practices - Choose <link> over @import](http://developer.yahoo.com/performance/rules.html#csslink)
* [Google Speed - Avoid CSS @import](https://developers.google.com/speed/docs/best-practices/rtt#AvoidCssImport)

## JavaScript

### Load 3rd party content asynchronously

* [Stoyan Stefanov - Social Button BFFs](http://www.phpied.com/social-button-bffs/)
* [Socialite.js - David Bushell](http://socialitejs.com/)

### Cache array lengths

* [Front-End Development Guidelines - JavaScript Loop Cache Array Length](http://taitems.github.com/Front-End-Development-Guidelines/#javascriptLoopCacheArrayLength)

### Avoid document.write

* [Steve Souders - Don't docwrite scripts](http://www.stevesouders.com/blog/2012/04/10/dont-docwrite-scripts/)

### Minimize Repaints and Reflows

* [Front-End Development Guidelines - JavaScript Reflow](http://taitems.github.com/Front-End-Development-Guidelines/#javascriptReflow)
* [Nettuts - 10 ways to instantly increase your jQuery performance](http://net.tutsplus.com/tutorials/javascript-ajax/10-ways-to-instantly-increase-your-jquery-performance/)

### Avoid unnecessary DOM manipulations

* [Speeding up JavaScript: Working with the DOM](https://developers.google.com/speed/articles/javascript-dom)
* [DOM DocumentFragments](http://ejohn.org/blog/dom-documentfragments/)

### Minify your script

* [Yahoo! Best Practices - Minify JavaScript and CSS](http://developer.yahoo.com/performance/rules.html#minify)

### Combine multiple JS files into one

* [Google Speed - Combine external JS](https://developers.google.com/speed/docs/best-practices/rtt#CombineExternalJS)

## jQuery

### Always use the latest version of jQuery

* [Addy Osmani - jQuery Proven Performance Tips & Tricks - #13](http://addyosmani.com/jqprovenperformance/)

### Use for instead of each

* [JSPerf - jquery.each vs for loop](http://jsperf.com/jquery-each-vs-for-loop/194)
* [JSFiddle - native loop vs jquery.each](http://jsfiddle.net/martinaglv/NcRsV/)

### Don't use jquery...

* [YouMightNotNeedjQuery.com](http://youmightnotneedjquery.com) - replacement snippets down to IE8
* [Krasimir Tsonev - Mastering the DOM access](http://krasimirtsonev.com/blog/article/Mastering-the-DOM-access-JavaScript-set-get-value) - 100 line class for managing DOM elements without jQuery
* [Hemanth.HM - Power of Vanilla JS](http://h3manth.com/new/blog/2013/power-of-vanilla-js/)
* [Addy Osmani - jQuery Proven Performance Tips & Tricks - #43](http://addyosmani.com/jqprovenperformance/)
* [JSPerf - $(this).attr('id') vs this.id](http://jsperf.com/como-perder-peso-this-attr-id-vs-this-id)

## Images

### Use CSS Sprites

* [Google Speed - CSS Sprites](https://developers.google.com/speed/docs/best-practices/rtt?hl=en#SpriteImages)
* [Yahoo! Best Practices - Optimize CSS Sprites](http://developer.yahoo.com/performance/rules.html#opt_sprites)

### Data URI

* [CSS Tricks - Data URIs](http://css-tricks.com/data-uris/)
* [Google Speed - Mobile](https://developers.google.com/speed/articles/mobile)

### Don't rescale images in markup

* [Yahoo! Best Practices - Don't Scale Images in HTML](http://developer.yahoo.com/performance/rules.html#no_scale)
* [Google Speed - Specify image dimensions](https://developers.google.com/speed/docs/best-practices/rendering?hl=pt-BR#SpecifyImageDimensions)

### Optimize your images

* [Yahoo! Best Practices - Optimize images](http://developer.yahoo.com/performance/rules.html#opt_images)
* [Google Speed - Optimize images](https://developers.google.com/speed/docs/best-practices/payload?hl=pt-BR#CompressImages)

## Server

### Enable smart caching

* [Yahoo! Best Practices - Add Expires or Cache-Control headers](http://developer.yahoo.com/performance/rules.html#expires)
* [Google Speed - Caching](https://developers.google.com/speed/docs/best-practices/caching?hl=pt-BR)

### GZIP

* [Yahoo! Best Practices - Gzip components](http://developer.yahoo.com/performance/rules.html#gzip)
* [Google Speed - Enable compression](https://developers.google.com/speed/docs/best-practices/payload?hl=pt-BR#GzipCompression)