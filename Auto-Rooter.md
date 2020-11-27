# Auto Root
## Automatic Rooter
### PHP 7.2 and latest

**How to use the Auto Rooter**

_It's very easy !_


Step 1 - **Create the index.php** :
> Add Rooter.php in your class Folder

> Create the public folder

> Use the namespace `App\Rooter\Rooter`

> Create an variable to get the URI (`(string)$_SERVER['REQUEST_URI']`)

> Declare a new Rooter Object

> Get the content with `Rooter()->root((string)$_SERVER['REQUEST_URI'])`

> Get the Page Title with `Rooter()->getPageTitle()`

> Require the HTML Base page

**It's like that**

`use App\Rooter\Rooter;`

`$uri = (string)$_SERVER['REQUEST_URI'];`

`$rooter = new Rooter();`
`$content = $rooter->root($uri);`
`$pageTitle = $rooter->getPageTitle();`


`require dirname(__DIR__) . DIRECTORY_SEPARATOR . 'elements/html.php';`


Step 2 - **Create your first page**:
> Create the elements folder at the root (not in the public folder)

> Create the HTML Base page (`html.php`) with the html code (the header, the footer, the doctype...)

> Create the Main page (`home.php` here)

> Put your code in this page

> Start a server with LAMP / WAMP / PHP Developement Server (`php -S localhost:0000`)

> See your beautiful page