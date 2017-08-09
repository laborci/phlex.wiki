Welcome to the phlex wiki!

# Phlex
* [Installáció](installation)
* [Fájlstruktúra](file-structure)
* [Konfiguráció](configuration)
* [ServiceManager](servicemanager)
* [Adatbázis](database)
* [RedFox - Entitások](entities)
	* Apache
	* config.php
	* Env
* Cli
* Entitások
	* RedFox Koncepció	
	* Cli parancsok
	* Model
		* Fields
		* Relációk
		* Csatolt fileok
		* Repository
	* Repository
		* Database Request
		* Filter
		* Szekunder repository
	* Entity
		* Fields
		* Relációk
		* Csatolt fileok
		* Thumbnailek
* Web pipeline
	* Launcher
	* Router
	* Responder
	* Middleware
* T-Rex
* CustomTag
* Storage
* Session Container
* Auth concept
* Logger
* ServiceManager
	* bind
	* get
	* ServiceFactroy
	* Auto Dependency Injection	





## [Installáció](install)

## Fájlstruktúra
```
|-- 🗂 App - az applikációd kódja
|   |-- 🗂 Cli - A Cli commandjaid
|   |-- 🗂 Entity - az entitásaid
|   |-- 🗂 Site - a sitejaid
|   |-- Env.php - a környezeti file
|-- 🗂 config - konfigurációs állományok helye
|   |-- 📝 config.php - a konfigurációs file
|   |-- 📝 local.conf - apache konfiguráció
|-- 🗂 node_modules - npm packages
|-- 🗂 public - a publikus gyökér
|   |-- 🗂 bower - bower packages
|   |-- 🗂 dist - a webpack ide fordítja a csomagokat
|   |-- 🗂 files - a feltöltött fileok
|   |-- 🗂 img - statikus képek
|   |-- 🗂 thumbnails - a legyártott thumbnailek
|   |-- 📝 .htaccess - apache konfiguráció
|   |-- 📝 favicon.ico - :)
|   |-- 📝 index.php - az applikáció belépési pontja
|-- 🗂 var - rendszer által írt mappa
|   |-- 🗂 caches - a rendszer cachei
|   |   |-- 🗂 responses - a responderek kimenetei
|   |   |-- 🗂 templates - a responder template-ek 
|   |-- 🗂 log - logfileok 
|-- 🗂 vendor - composer packages
|-- 📝 autoload.php - the autoloader
|-- 📝 bower.json - bower packages
|-- 📝 composer.json - composer packages
|-- 📝 package.php - node packages
|-- 📝 phlex - a phlex cli
|-- 📝 webpack.config.js
```

* **App** - az applikáció helye, namespace root
* **Entity** - az entitásaink helye
	* **Site** - a sitejaink helye
	* *Env.php* - a környezeti beállításaink
* **config** - konfigurációs állományok helye
	* *config.php* - app konfigurációs file
	* *local.conf* - apache konfiguráció
* **node_modules** - npm packages
* **Phlex** - Phlex rendszer, namespace root
* **public** - a publikus gyökér
	* *favicon.ico* - :)
	* *index.php* - az applikáció belépési pontja
* **var** - rendszer által írt mappa
	* **caches** - a rendszer cachei
		* **responses** - a responderek kimenetei
		* **templates** - a responder template-ek 
	* **files** - a feltöltött fileok
	* **log** - logfileok 
* **vendor** - composer packages

## Konfiguráció

### Env.php

Az Env.php az egész rendszerben közös, legyen szó fejlesztői környezetekről, éles rendszerről, vagy cli alkalmazásról.

Egy tipikus Env.php-ben az alábbi sorokat találjuk:

```php
<?php namespace App;

class Env extends \Phlex\Sys\Environment {

	protected function initialize() {
		parent::initialize();
		$this->bindService('database')->sharedService(
			\Phlex\Database\Access::class, 
			$this->config['dbDefault']
		);
	}

}

```
Az `initialize` metódus áll rendelkezésre ahhoz, hogy a saját beállításainkat megejtsük a környezetünkön. 

A fenti példában a környezet által biztosított szervíz lokátorhoz hozzáadunk egy `database` kulcson egy megosztott adatbázis elérést, ami a kapcsolati paramétereként a `config.php`-ben `dbDefault` kulcson érkező adatokat kapja meg.

### config.php
A config.php tartalmazza a az adott installációhoz tartozó konfigurációkat. config.php minden installációhoz külön tartozhat/tartozik. 

Amennyiben több konfigurációs állomány között szeretnénk váltani, környezeti változóban (`PXCONFIG`) kell megadjuk a config könyvtáron belüli fájl nevét.

A fenti **Env.php**-hez igazodó **config.php**

```php
return [
	// fejlesztői mód
	'devmode' => true,
	// adatbázis kapcsolat user:pass@host:port/database:encoding
	'dbDefault' => 'root:root@127.0.0.1:3306/px:utf8',
	// thumbnail generátor Crc sója
	'thumbnailCrc32Salt' => "DepecheMode",
	// jelszó sója
	'passwordSalt' => "DavidBowie",
```

### local.conf

```apacheconf

<Directory /htdocs/PhlexSite/sys/files/>
	<Files *>
		AllowOverride None
		SetHandler default-handler
	</Files>
</Directory>


<VirtualHost *:80>

    # answer any related subdomain
	ServerName phlex.dev
	ServerAlias *.phlex.dev

	# the public folder - It contains the image, js, css assets, the favicon and the router itself
	DocumentRoot "/htdocs/PhlexSite/public/"

#	Options -Indexes
#	AllowOverride None

	php_flag session.cookie_httponly on
	ErrorLog /htdocs/PhlexSite/sys/log/apache_error.log
	Alias /files/ /htdocs/PhlexSite/sys/files/
	Alias /thumbnails/ /htdocs/PhlexSite/sys/thumbnails/

	php_flag log_errors on
	php_flag display_errors off
	php_value error_reporting 2147483647
	php_value error_log /htdocs/PhlexSite/sys/log/php_error.log

	RewriteEngine on
	UseCanonicalName on

	Options +Indexes
	Options +FollowSymlinks


# deny access to the assets folder itself
	RewriteRule ^/assets/(.*)?$ [R=404,L]

# --- thumbnail generator ---
    RewriteCond %{REQUEST_URI} ^/thumbnails/(.+)
    RewriteCond /htdocs/PhlexSite/sys/%{REQUEST_URI} !-f
    RewriteRule ^(.*)$ /index.php [L]
# --- index.php ---
	RewriteCond %{DOCUMENT_ROOT}%{REQUEST_FILENAME} !-F
	RewriteCond %{DOCUMENT_ROOT}%{REQUEST_FILENAME} !-d
	RewriteCond %{REQUEST_URI} !^/?(\!?(thumbnails|files|img|css|js|plugin))/?(.*)
	RewriteRule ^(.*)$ /index.php [L]

</VirtualHost>
```

## Routing
Azaz hogyan jut el egy http kérés a válaszig.

###Launcher

A belépési pontunk tipikusan a public/index.php, ami az alábbi lehet:

```php
require_once (__DIR__.'/../'.'autoload.php');

Phlex\Routing\Launcher::launch(
	\App\Site\Website\Site::class,
	\App\Site\Api\Site::class,
	\App\Site\Admin\Site::class,
	\App\Site\Domain404\Site::class,
);
```

Az első sor nyilván inicializálja az autoloadert. A következő sorban kezdődik a routing. Jelen alkalmazásunk három darab siteból épül fel. Ezeket névtér szinten Website-nak, Api-nak és Adminnak hívjuk.

Nincs is más dolgunk, minthogy ezeket a Site-okat odaadjuk a Phlex Launcher-nek.

###Site

Ahhoz, hogy a Launcher választani tudjon a site-jaink között, azoknak kell legyen egy `domainMatch` metódusa. Ez a metódus a Website-unkon így néz ki:

```php
	protected function domainMatch(Request $request): bool {
		return $request->fnMatchHost('www.*');
	}
```

Azaz, ha a domain, ami megszólításra került a "**www.**mysite.com", akkor a Website azt mondja, hogy ő a megszólított alkalmazásrész, így a további vezérlést át is veszi. A vezérlés át is kerül a kiválasztott site route metódusához.

```php
	function route(Router $router) {
		$router->get('/', Index::class);
		$router->get(
			'/user/{userId}',
			UserProfile::class,
			['fullprofile'=>true]
		);
		$router->post('/user/upload', HandleUserUpload::class);
		$router->any('/*', Error404::class);
		;
	}
```

### Router
A siteunk paraméterként kap egy előre felparaméterezett Routert. Ezt a `$router`-t a **get**, **post**, **put**, **patch**, **delete**, illetve az **any** metódusokon keresztül érjük el. 

A fent felsorolt metódusok argumentumlistája mind megegyezik, pontosan az alábbiak szerint fest:

```php
	public function get|post|put|patch|delete|any(
		$pattern, 
		$responderClass = null, 
		array $attributes = []
	);
```

* **$pattern** - glob minta, amire ha illeszkedik az url, akkor a vezérlést megkapja a:
* **$responderClass** - egy példánya, akit a router már felkonfigurál a környezetnek megfelelően.
* **$attributes** - extra paraméterek, amiket adott esetben a plusz információként szeretnénk átadni a respondernek.

Mituán a responder megkapja a vezérlést, azt már nem adja ki a kezéből, válaszol és lezáródik a hívás.

A fenti szignatúrát használva az egyszerű routingot valósítottuk meg. A Phlex azonban további lehetőségeket is biztosít.

Ha a **pattern** nem / (perjel) karakterrel kezdődik, akkor nem glob minta illesztés történik, hanem reguláris kifejezésként lesz értelmezve a minta. 

#### Middleware, respond és redirect

Ha a routing metódusok nem kapnak más paramétert, mint az url illesztési mintát ($pattern), akkor egy **Handler** objektummal térnek vissza.

A Handler objektum négy darab publikus metódussal rendelkezik

* **addMiddleware**($middlewareClass, $attributes = [])
* **addMiddlewares**(array $middlewareGroup)
* **respond**($responderClass, $attributes = [])
* **redirect**($route)

Példa egy komplexebb route-ra:
```php
		$router->get( '/some-content/{page}' )
			->addMiddleware( LogMiddleware::class, ['type'=>'content'] )
			->addMiddleware( AuthMiddleware::class )
			->respond( ContentPage::class );
```
Amennyiben az url illeszkedik a fenti mintára, akkor előbb meghívódik a LogMiddleware, amelyik kap is egy paramétert, hogy a "content" típusú logba írjon. Ezt követi egy AuthMiddleware, mely ellenőrzi, hogy authentikált felhasználóval van e dolgunk. Amennyiben igen, akkor a **ContentPage** responder elkészíti a választ.

A middleware-ekből számtalant lehet egymás után fűzni, viszont a respond, illetve a redirect hívások a feladatuk elvégzése után befejezik a futtatást.

## Middleware



## PageResponderek
A Phlex 3+1 page respondert nyújt készen.
### 1. PageResponder

A responder ősből származó osztály, funkciója, hogy http kérésekre válaszoljon. Az összes következő responder PageResponder leszármazottja.

A `prepare()` és a `respond()` metódusokat kell megvalósítania a belőle származtatott válaszolóknak. A `prepare()` szolgál arra, hogy adatgyűjtéseket végezzen, a `respond()` pedig magát a választ kell a kimenetre helyezze (pl.: html kódot).

Az alábbi egyéb metódusokkal rendelkezik:

```php
// Egy újabb headert adhatunk a kimenethez (vagy írhatunk felül)
protected function addResponseHeader(string $name, string $value);
// A response kód állítható be vele
protected function setHttpResponseCode(int $code);
// A request objektumot adja vissza
protected function getRequest(): Request;
// A "$_POST" adatok érhetők el rajta keresztül
protected function getRequestParamBag(): ParameterBag;
// A "$_GET" adatok érhetőek el rajta keresztül
protected function getQueryParamBag(): ParameterBag;
// Az router által összegyűjtött adatok érhetőek el rajta keresztül
protected function getPathParamBag(): ParameterBag;
// A feltöltött fileok érhetőek el rajta keresztül
protected function getFileBag(): ParameterBag;
```

A fenti metódusok visszatérési típusai között a `Request` a `\Symfony\Component\HttpFoundation\Request`-ből származó objektum, a `ParameterBag`-ek a `Symfony\Component\HttpFoundation\ParameterBag`-ből származnak, a `FileBag` pedig a `Symfony\Component\HttpFoundation\FileBag`-ből.

### 2. TRexPageResponder

Ez a responder egy picivel okosabb a fentinél. Immáron a `respond()` metódussal rendelkezik, viszont egy újab abstract metódussal bővült, ami a `template()`. A TRex templatingről később tárgyalunk.

### 3. SmartPageResponder

A `SmartPageResponder` egy a való életre felkészített responder. Feladata egy valós webodlal html kódjának kiszolgálása. Immáron nem a `template()` metódust kell benne megvalósítani, hanem a `bodyTpl()` metódus vár feltöltésre, ami szintén egy template, de már csak a html kód body részté kell benne megvalósítani.

```php
// Az oldal <title> címe
protected $title = "Obviously you're not a golfer";
// Az alkalmazásunk JavaScript oldalának üzenhetünk vele
public function addServerData($key, $value);
// Betöltendő JS fájlt adhatunk hozzá
public function addJsInclude($src);
// Betöltendő CSS fájlt adhatunk hozzá
public function addCssInclude($src);
// Ez végzi a betöltéseket
// runtime hívása a headTpl() metódusban történik
protected function doImports();

// A template-ünk, egy egyszerű html szerkezet,
// ami két új templatemetódust invokál fordítási időben
protected function template() { ?>
	<!doctype html>
	<html lang="hu">
	<head>
		<?php $this->headTpl() ?>
	</head>
	<body>
	<?php $this->bodyTpl() ?>
	</body>
	</html>
<?php }

// A <head> template, ami az importokat végzi el
protected function headTpl() { ?>
	@var serverDataJson = json_encode($this->serverData);
	<title>{{.title}}</title>
	<meta charset="utf-8">
	<script>
		var serverData = {{serverDataJson}};
	</script>
	@php $this->doImports();
<?php }

abstract protected function bodyTpl();
```

### +1 JsonResponder

Ez a responder szerkezetileg nagyon egyszerű. Csak a `prepare()` metódusát kell megvalósítsuk, amiben a `$data` adattagját kell feltöltsük  adatokkal (illetve a httpHeadereket módosíthatjuk benne). Hívásakor a `$data` adattag tartalma kerül Json kódolva a kimenetre. Tipikusan AJAX kérésekre válaszol ez a fajta responder.

## CustomTag Responderek
Sokszor adódik, hogy egy-egy válasz elemet kiemelnénk a kódunkból, mert adott esetben külön cache-elhetővé akarjuk tenni, vagy több helyen használjuk fel.

## Responder Cache

## TRex

### Szintaxis

### TRexPageResponder példa

## Redfox

### Entity
### Model
### Repository
### Generátorok

## Files

## Attachment
