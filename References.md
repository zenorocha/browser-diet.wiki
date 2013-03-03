# References

List of articles that helped you to base your knowledge about certain tip.

## General

### Books

* [Steve Souders - High Performance Web Sites](http://www.google.com/products?q=high+performance+web+sites&hl=en)
* [Steve Souders - Even Faster Web Sites](http://www.google.com/products?q=even+faster+web+sites&hl=en)

### Web

#### en-us

* [Yahoo! Best Practices](http://developer.yahoo.com/performance/rules.html)
* [Google Speed](https://developers.google.com/speed/pagespeed/?hl=pt-BR)
* [14 Rules for Faster-Loading Web Sites](http://stevesouders.com/hpws/rules.php)
* [FrontEnd Development Guidelines](http://taitems.github.com/Front-End-Development-Guidelines/)
* [Front-end performance for web designers and front-end developers](http://csswizardry.com/2013/01/front-end-performance-for-web-designers-and-front-end-developers/)
* [Performance Calendar](http://calendar.perfplanet.com/2012/)

#### pt-br

* [Tableless - Performance Front-end I](http://tableless.com.br/performance-frontend-parte1)
* [Tableless - Performance Front-end II](http://tableless.com.br/performance-frontend-parte2)
* [Caelum - Por uma Web mais rápida: 26 técnicas de otimização de sites](http://blog.caelum.com.br/por-uma-web-mais-rapida-26-tecnicas-de-otimizacao-de-sites/)

### People

* [Steve Souders](http://stevesouders.com)
* [Stoyan Stefanov](http://www.phpied.com/)
* [Ilya Grigorik](http://www.igvita.com/)

### Tools

* [YSlow](http://yslow.org/)
* [PageSpeed](https://developers.google.com/speed/pagespeed/)

## HTML Tips

30 - async & defer

* [Google Speed - HTML5 Performance](http://code.google.com/speed/articles/html5-performance.html)

31 - Não escale imagens no HTML

* [Yahoo! Best Practices - Don't Scale Images in HTML](http://developer.yahoo.com/performance/rules.html#no_scale)
* [Google Speed - Specify image dimensions](https://developers.google.com/speed/docs/best-practices/rendering?hl=pt-BR#SpecifyImageDimensions)

32 - Evite códigos inline

* [Yahoo! Best Practices - Make JavaScript and CSS External](http://developer.yahoo.com/performance/rules.html#external)

33 - Comprima o HTML

* [Google Speed - Minify HTML](https://developers.google.com/speed/docs/best-practices/payload?hl=pt-BR#MinifyHTML)

## CSS Tips

### 1 - Não use seletor universal

* [MDN - Writing Efficient CSS](https://developer.mozilla.org/en-US/docs/CSS/Writing_Efficient_CSS)

4 - Nuca use @import

* [Steve Souders](http://www.stevesouders.com/blog/2009/04/09/dont-use-import/)
* [Yahoo Developer](http://developer.yahoo.com/performance/rules.html#csslink)

5 - CSS Sprite

* [CSS Sprites](https://developers.google.com/speed/docs/best-practices/rtt?hl=en#SpriteImages)

6 - Combine CSS externos

* [Combine CSS](https://developers.google.com/speed/docs/best-practices/rtt#CombineExternalCSS)

## JavaScript Tips

### 1 - Minimize Repaints e Reflows

* 1.1 [Front-End Development Guidelines - JavaScript Reflow](http://taitems.github.com/Front-End-Development-Guidelines/#javascriptReflow)
* 1.2 [Nettuts - 10 ways to instantly increase your jQuery performance](http://net.tutsplus.com/tutorials/javascript-ajax/10-ways-to-instantly-increase-your-jquery-performance/)

### 4 - Guarde o tamanho do Array

* 4.1 [Front-End Development Guidelines - JavaScript Loop Cache Array Length](http://taitems.github.com/Front-End-Development-Guidelines/#javascriptLoopCacheArrayLength)

## jQuery Tips

### 1 - Use sempre a última versão do jQuery

* [Addy Osmani - jQuery Proven Performance Tips & Tricks - #13](http://addyosmani.com/jqprovenperformance/)

### 2 - Abuse do encadeamento de métodos

* [JSPerf - jQuery Chaining](http://jsperf.com/jquery-chaining/17)

### 3 - Use for ao invés de each

* [JSPerf - jquery.each vs for loop](http://jsperf.com/jquery-each-vs-for-loop/194)
* [JSFiddle - native loop vs jquery.each](http://jsfiddle.net/martinaglv/NcRsV/)

### 4 - Seletores

* [Addy Osmani - jQuery Proven Performance Tips & Tricks - #21](http://addyosmani.com/jqprovenperformance/)
* [JSPerf - jquery selectors](http://jsperf.com/jquery-selectors-context/2)

### 5 - Não use jQuery...

* [Addy Osmani - jQuery Proven Performance Tips & Tricks - #43](http://addyosmani.com/jqprovenperformance/)
* [JSPerf - $(this).attr('id') vs this.id](http://jsperf.com/como-perder-peso-this-attr-id-vs-this-id)