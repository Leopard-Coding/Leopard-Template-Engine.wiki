At first you need to include the Leopard Hunting Router-class into your _index.php_:
`require_once('LeopardHuntingRouter.class.php');`

Now you are ready to use the classes methods, to start routing just use:
`HuntingRouter::startRouting()`

http://localhost/page=forum/category=2/thread=1/ gives the parameters:
`$_GET['page'] = "forum";`
`$_GET['category'] = "2";`
`$_GET['thread'] = "1";`