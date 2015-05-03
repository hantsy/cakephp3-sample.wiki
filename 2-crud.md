#Bake the CRUD pages

By default, CakePHP will use the default style in generated files. In this sample, I will use BootstrapUI plugin instead which provides Bootstrap CSS at runtime.

## Install BootstrapUI Plugin

Like before steps, you can use `composer` command to install **BootstrapUI** plugin into your project.

   	composer require friendsofcake/bootstrap-ui:~0.3

After it is executed, the `"friendsofcake/bootstrap-ui": "~0.3"` has been added into `composer.json` as a runtime dependency.

## Configuration

2. Include the following line in `config/bootstrap.php`, thus CakePHP will load BootstrapUI plugin at runtime.

    	\Cake\Core\Plugin::load('BootstrapUI');

3. Edit the `App\View\AppView` file, and add the following content to let Cake use BootstrapUI instead of the default layout settings.

		public $layout = 'BootstrapUI.default';

		public function initialize()
		{
		    $this->loadHelper('Html', ['className' => 'BootstrapUI.Html']);
		    $this->loadHelper('Form', ['className' => 'BootstrapUI.Form']);
		    $this->loadHelper('Flash', ['className' => 'BootstrapUI.Flash']);
		    $this->loadHelper('Paginator', ['className' => 'BootstrapUI.Paginator']);
		}

4. Copy the BootstrapUI Template sample resources into project `Template\Layout\TwitterBootstrap` folders.

		cp -R plugins/BootstrapUI/src/Template/Layout/examples src/Template/Layout/TwitterBootstrap
	
	
5. Install `Boostrap` and `JQuery` into your project webroot folder. 
   You can download the latest distributions from their official websites, extract the files, and copy the Bootstrap css and js files to `webroot\css` and `webroot\js` folders respectively. 

    Simply, install them by `bower` command if you are using NodeJS.

		bower install bootstrap
		mkdir -p webroot/css/bootstrap webroot/js/bootstrap webroot/js/jquery
		cp bower_components/bootstrap/dist/css/* webroot/css/bootstrap/.
		cp bower_components/bootstrap/dist/js/* webroot/js/bootstrap/.
		cp bower_components/jquery/dist/* webroot/js/jquery/.
		echo /bower_components >> .gitignore
		git add .gitignore \
		bower.json \
		webroot/css/bootstrap \
		webroot/js/bootstrap \
		webroot/js/jquery



## Bake Articles codes

Now you can generate the CRUD pages by `bake` command.
	
	bin/cake bake all articles --theme BootstrapUI

The extra parameter `--theme BootstrapUI` will notify the cake bake generator to generate views against the assets from BootstrapUI plugin.

Now, run this project, and navigate to the `articles` table list, [http://localhost:8765/articles](http://localhost:8765/articles).

![articles](articles.png)

You can change the route rules in `config/route.php` file. e.g.

	$routes->connect('/', ['controller' => 'Articles', 'action' => 'index']);

Now, the default home page is `Articles` index page.

