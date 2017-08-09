# Konfiguráció
A rendszer konfigurációja viszonylag könnyen gyorsan és fájdalommentesen megoldhatód, a **phlex px:configure** cli paranccsal. Ez a parancs, a lent említett fájlokat generálja majd neked (local.conf, config.php, .htaccess).

## Apache
### config/local.conf

A rendszer által generált vhost file az alábbiak szerint néz ki. Ami különlegessége van, hogy minden egyes hostot, amit a rendszered szolgál ki, egyetlen egy darab VirtualHost-ban definiálsz, tipikusan az alábbiak szerint.

```
<VirtualHost *:80>
	ServerName phlexproject.dev
	ServerAlias *.phlexproject.dev
	DocumentRoot "/htdocs/phlex-project/public/"
	ErrorLog /htdocs/phlex-project/var/log/error.log

    # You sholud allow overrides in this directory, or put content of .htaccess file here
    <Directory /htdocs/phlex-project/public>
        AllowOverride All
    </Directory>
</VirtualHost>
```
### public/.htaccess
Ennek a fájlnak a tartalmát természetesen - amennyiben módodban áll - beleteheted a vhost állományba is.

```
php_flag session.cookie_httponly on
php_flag log_errors on
php_flag display_errors off
php_value error_reporting 2147483647
php_value error_log /htdocs/phlex-project/var/log/app.log

Options -Indexes
Options +FollowSymlinks

RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_URI} !^/?(\!?(files|img|css|js))/?(.*)
RewriteRule . /index.php [L]a
```
Néhány php direktíván kívül beállításra kerül egy URL Rewriter is, ami minden egyes kérést - amihez nem tartozik a public mappán belül file - átirányít az index.php-re - azzal a kitétellel, hogyha a nem talált url file, img, css, js kulcsszavakkal kezdődik, akkor ott az apache-ra bízza a hibakezelést.
### public/files/.htaccess
Ez egy nagyon egyszerű file, alapesetben meggátolja, hogy az itt levő .php fileokat a php értelmező értelmezze, ugyanis ide kerülnek a felhasználók által felöltött állományok.

```
php_flag engine off
```

Ugyanitt beállíthatod azt is, hogy a files mappa tartalma ne kerüljön kiszolgálásra, hanem a hívás mindenképpen fusson át a routeren és adott esetben jogosultságellenőrzést fűzhetsz a feltöltött fájlok eléréséhez. (Ehhez módosítanod kell a fenti url rewrite szekciót is kicsit!)

## config/config.php

A phlex direkt nem bőven konfigurálható rendszer, hanem programozható, de egy minimális konfigurációt azért meg kell ejteni - már csak azért is, hogy a projekt hordozható legyen akár csak a development és a production környezetek között. A config.php-ben az alábbi kevés beállítás található:

```php
return [
	'domain' => 'phlexproject.dev', 
	// domain, ami alatt az alkalmazás elérhető
	'dev-mode' => true, 
	// development mód bekapcsolása
	'color-log' => true, 
	// a loggernek a színezés engedélyezése
	'database' => 'mysql://root:root@127.0.0.1:3306/phlex?charset=utf8', 
	// alap mysql kapcsolat url
	'thumbnailCrc32Salt' => "b4d9af8714a75b481fe20543aa322e76" 
	// a thumbnail generátor hash generátorának "sója"
];
```

## App/Env.php

Az Env.php az egész rendszerben közös, legyen szó fejlesztői környezetekről, éles rendszerről, vagy cli alkalmazásról.

Egy alap Env.php-ben az alábbi sorokat találjuk:

```php
class Env extends \Phlex\Sys\Environment {

	protected function initialize() {

		parent::initialize();

		// definiálja a Logger-eket
		ServiceManager::bind(LoggerInterface::class)->sharedService(Log::class);
		ServiceManager::bind(LoggerInterface::class, Access::class)->sharedService(SqlLog::class);
		ServiceManager::bind(LoggerInterface::class, Launcher::class)->sharedService(RequestLog::class);
		// létrehoz egy shared adatbázis szervízt
		ServiceManager::bind('database')->sharedService(Access::class, Env::get('database'));
	}

}
```
Az `initialize` metódus áll rendelkezésre ahhoz, hogy a saját beállításainkat megejtsd a környezeten, azaz, mint a fenti példában a szervízmenedzserhez hozzáadódnak a Loggerek, illetve egy adatbáziskapcsolat.

Az Env kifele csak egy statikus api-n keresztül kommunikál, belül természetesen egy singleton példányt hoz létre.

### Env::load();
Az alkalmazás inicializálásakor, legyen szó Cli interface-ről, vagy Webről, mindig az egyik első mozdulat az `Env::load()` metódus meghívása. Ebből egyik a fent említett load, ami betölti a config.php-ban tárolt adatokat és kiegészíti azokat még saját kulcsokkal. (lásd még: Cli px:getenv)

### Env::get(string $key = null);

A megfelelő kulcsokon levő adatok lekérdezése az `Env::get($key)` statikus metódus hívásával lehetséges. Ez a metódus hívható null paraméterrel is, ez esetben egy tömbbe adja vissza az összes rendelkezésre álló kulcsot. (Ez utóbbi hívást ne használd, csak szervízfunckió céljából létezik)

Ezekután visszatérve a fenti inicializáló kód adatbázis szervíz deklaráló sorára:
```
ServiceManager::bind('database')->sharedService(Access::class, Env::get('database'));
```
A fenti sor rögzít egy database nevű szervízt, és az ahhoz szükséges kapcsolat url-t a config.php-ban rögzített **database** kulcsról veszi. Ha olyan kulcsot kérsz az Env-től, amivel nem rendelkezik kivételt fog dobni, így biztos lehetsz, hogy például több adatbázis kapcsolat kezelése esetén mindegyik adatbázis kapcsolatot rögzítetted a te saját config.php-dban is.