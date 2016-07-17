At first you need to include the Leopard Hunting Router-class into your _index.php_:
`require_once('LeopardHuntingRouter.class.php');`

Now you are ready to use the classes methods, to start routing just use:
`HuntingRouter::startRouting()`

_http://localhost/page=forum/category=2/thread=1/_ gives the parameters:
_$_GET['page'] = "forum";_
_$_GET['category'] = "2";_
_$_GET['thread'] = "1";_