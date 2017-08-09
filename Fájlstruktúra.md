# Fájlstruktúra

A projekted az alábbiak szerint fog szerveződni. Természetesen ettől eltérhetsz, de nem véletlen találtuk ki ezt a struktúrát, ha jót akarsz magadnak, akkor követed! :)

```
🗂 Your Awesome Webapplicatoon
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
