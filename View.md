# View

### Destination
`/views/`


### Types view
- Layouts
- View

### Layouts

``` php
<?php
use approot\classes\Sanitize;

$h1 = Sanitize::html($data["data"]["layout"]["h1"]);

?>
<!DOCTYPE html>
<html lang="<?php echo $this->lang; ?>">
    <head>
        <title>
            <?php echo Sanitize::html($this->title); ?>
        </title>
	    <meta charset="UTF-8">
	    <meta http-equiv="X-UA-Compatible" content="IE=edge">
	    <meta name="viewport" content="width=device-width,initial-scale=1">
        <?php echo $this->meta_tags; ?>
        <?php echo $this->links_head; ?>
        <?php echo $this->style; ?>

        <style type="text/css">
            header{
                background-color: #dddddd;
                padding: 10px 50px 10px 50px;
            }

            footer{
                background-color: #f4f8ff;
                padding: 10px 50px 10px 50px;
            }
        </style>
    </head>


    <body>
        <header>
            <h1>
                <?php echo $h1; ?>  
            </h1>
        </header>
 
        <div>
	        <?php echo $view; ?>
        </div>

        <footer>
            <p>
                Fouter
            </p>
        </footer>

        <?php echo $this->scripts_body; ?>
    </body>
</html>
```


### View


``` php
<?php
use approot\classes\Sanitize;


$h2 = Sanitize::html($data["data"]["view"]["h2"]);

//======================================
// HEAD
//======================================

// [Change lang in layout]
$this->lang = "fr";


// [Change title in layout]
$this->title = "Change Title!";


// [Adding <meta> in layout]
$this->addMetaTag('<meta name="GENERATOR" content="Microsoft FrontPage 4.0">');



$approot = \approot\App::getAppRoot();

// [Adding <style> in layout]
//---------------------------------
$style = file_get_contents($approot."views_media/index/css/index.css");
$this->addStyle('<style type="text/css">'.$style.'</style>');
//---------------------------------



// [Adding <link> in layout]
//---------------------------------
$link_css = "/media/css/test_tag_link.css";
$this->addLinkHead('<link rel="stylesheet" href="'.$link_css.'">');
//---------------------------------
//======================================



//======================================
// BODY
//======================================

// [Adding <script> as link in layout]
//---------------------------------
$link_js = "/media/js/link.js";
$this->addScriptBody('<script src="'.$link_js.'"></script>');
//---------------------------------


// [Adding <script> as code in layout]
//---------------------------------
$script = file_get_contents($approot."views_media/index/js/index.js");
$this->addScriptBody("<script>$script</script>");
//---------------------------------
//======================================


?>

<div style="background-color: #e9ede9; padding: 50px;">
	<h2>
		<?php echo $h2; ?>
	</h2>

	<a target="_blank" href="/AdFGFggGHhhHHyhhhbfi9878IK/debug_panhel">
		Debug panel
	</a>
	<br>
	<a target="_blank" href="/my">
		test - no valid request in model (/my)
	</a>
	<br>
	<a target="_blank" href="/my/post">
		test - valid request in model (/my/post)
	</a>

	<hr>

	<div style="padding-top: 10px;">
		Test adding style link to head.
		<br>
		<div class="test_tag_link" style="padding: 10px; width: 100%;">		
			Here background color should be orange
		</div>
	</div>	

	<div style="padding-top: 10px;">
		<hr>
		Check added script in body of layout
		<br>
		<button id="but2" style="margin-top: 10px;">
			Click me
		</button>
	</div>

	<div style="padding-top: 10px;">
		<hr>
		Check added script in body of layout
		<br>
		Check added style in head of layout
		<br>
		
		<button id="but1" style="margin-top: 10px;" class="button__GI_m1">
			Click me
		</button>
	</div>
</div>

```









