This is just somewhere that I can drop links to various services I want to check out and concepts/technologies I want to research. Although the scope of CSVelte itself is relatively small, I have several ideas for projects *related* to CSVelte that are much larger, so if there is stuff on here that seems unrelated to CSV, that is why.

This is the best list of PHP stuff ever compiled: https://github.com/ziadoz/awesome-php

 * https://github.com/fzaninotto/Streamer/
 * https://github.com/lstrojny/functional-php/blob/master/docs/functional-php.md#example
 * https://github.com/nikic/iter
 * https://github.com/selvinortiz/flux
 * 

## Services 

As I look through various other PHP (and other languages) libraries, I have found a whole bunch of really great SaaS applications for continuous integration, code coverage, code quality, coding style fixes, etc. This is just a list I've compiled. As I research each of them I will add a paragraph or two about each one of them, outlining what I found out about them.

### [Travis CI](https://travis-ci.org/)

I'm already using this but I want to add notes and inspiration from other libraries here. So far I've looked at Mockery and Carbon for inspiration on build process.

* https://travis-ci.org/briannesbitt/Carbon/jobs/152340225
* https://travis-ci.org/mikey179/vfsStream
* https://travis-ci.org/padraic/mockery

### [Coveralls](https://coveralls.io/)

I'm already using this for code coverage but I want to add notes and stuff here. 

 * https://coveralls.io/github/nozavroni/csvelte
 * https://coveralls.io/github/mikey179/vfsStream
 * https://coveralls.io/github/padraic/mockery

### [codecov.io](https://codecov.io/) 

(used by Carbon for test coverage)

### [Style CI](https://styleci.io/) 

This is used by Carbon for coding style fixes. I went ahead and signed up for a free open source account. I ran the style fixer against my master branch and created a [pull request](https://github.com/nozavroni/csvelte/pull/82) with the changes they suggested. The only issue I have with it is that I don't exactly agree with every change they made. There is a way to [configure the CS fixer](https://styleci.readme.io/docs/configuration) but I don't have time to fiddle with it right now. Come back to it later. 

### [Appveyor](https://ci.appveyor.com/)

Continuous integration for Windows

 * https://ci.appveyor.com/project/mikey179/vfsstream

### [Cachet](https://cachethq.io/)

Status service for PHP. Reports uptime and stuff. Haven't looked into it that thoroughly because it doesn't apply directly to CSVelte.

### Haven't gotten to these yet

* https://jenkins.io
* https://www.pagerduty.com/

### Export to Excel 

* [PHPExcel](https://github.com/PHPOffice/PHPExcel)
* [php-export-data](https://github.com/elidickinson/php-export-data)

### Visualization 

* [pChart](http://www.pchart.net/)
* [Hoa Graph](https://hoa-project.net/En/Literature/Hack/Graph.html) 
* [jpGraph](http://jpgraph.net/)
* [Gantti](http://bastianallgeier.com/gantti/)
* [PHPChart](http://phpchart.com/)
* [Google Charts](https://developers.google.com/chart/interactive/docs/php_example)
* [PHPGraphLib](http://www.ebrueggeman.com/phpgraphlib) 
* [ChartLogix](http://www.binpress.com/app/chartlogix-php-graphs/1265) - not free
* [List of data visualization libraries](https://codegeekz.com/30-best-tools-for-data-visualization/) 

### Miscellaneous 

 * [Electron Framework](https://github.com/electron/electron/releases/tag/v1.3.3) This isn't related to CSVelte whatsoever. Not even indirectly. It's just something I **really** want to find the time to play around with...
     * https://github.com/electron/electron-quick-start
 * http://docs.python-tablib.org/en/latest/