Minimalist [PSR-15](http://www.php-fig.org/psr/psr-15/) framework centered around a [PSR-11 DI Container](https://www.php-fig.org/psr/psr-11/), including :  
* Container ([Borsch Container](https://github.com/borschphp/borsch-container) by default, can be easily changed to any other one)
* Routing (using [FastRoute](https://github.com/nikic/FastRoute))
* Error handling
* Templating (optional, a Smarty temaplte render is included by default)
* Middlewares
* Segregated path to apply middleware or functionalities to certain path only (like authentication or other)

This skeleton is inspired by [Laminas Mezzio Framework](https://docs.mezzio.dev/mezzio/), its aim is only to be even simpler.