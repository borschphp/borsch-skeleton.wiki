In the previous recipe, we saw to use a simple `PDO` connection and pass it around your application.  
In real life application, it is usually much better to use a dedicated library to connect your
application to a database.

### Adding eloquent to the application

`composer require illuminate/database`

### Adding an instance in the container

> To stay in focus with the eloquent documentation available on [the github page](https://github.com/illuminate/database),
> we will use `Capsule::class` instead of `Manager::class` (see the use statement :wink:).

In your `config/container.php` file, add a new `Capsule::class` entry and configure it.  
Example:

```php
use Illuminate\Database\Capsule\Manager as Capsule;

/*
 * Eloquent ORM
 * ---
 *
 * Create the Eloquent manager instance here to pass it around in the different handlers and/or middlewares.
 */
$container->set(Capsule::class, function() {
    $capsule = new Capsule;

    $capsule->addConnection([
        'driver'    => 'mysql',
        'host'      => 'localhost',
        'database'  => 'database',
        'username'  => 'root',
        'password'  => 'password',
        'charset'   => 'utf8',
        'collation' => 'utf8_unicode_ci',
        'prefix'    => '',
    ]);

    // Make this Capsule instance available globally via static methods... (optional)
    $capsule->setAsGlobal();

    // Setup the Eloquent ORM... (optional; unless you've used setEventDispatcher())
    $capsule->bootEloquent();

    return $capsule;
})->cache(true);
```

### Passing the `Capsule::class` instance to a middleware or request handler

Simply require the `Capsule::class` instance in your handler constructor, the container will take care
of instantiating it with the `Capsule::class` instance.

```php
namespace App\Handler;

use Illuminate\Database\Capsule\Manager as Capsule;
use Laminas\Diactoros\Response\JsonResponse;
use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ServerRequestInterface;
use Psr\Http\Server\RequestHandlerInterface;

class OrderHandler implements RequestHandlerInterface
{

    /** @var Capsule */
    protected $capsule;

    /**
     * OrderHandler constructor.
     *
     * @param Capsule $capsule
     */
    public function __construct(Capsule $capsule)
    {
        $this->capsule = $capsule;
    }

    /**
     * @inheritDoc
     */
    public function handle(ServerRequestInterface $request): ResponseInterface
    {
        $orders = $this->capsule->getDatabaseManager()
            ->table('orders')
            ->where('user_id', '=', $request->getAttribute('user_id', 0))
            ->get();
        
        return new JsonResponse($orders);
    }
}
```
