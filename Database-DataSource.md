## DataSource
A data source nem más, mint egy tovább egyszerűsítő réteg egy tábla adatainak manipulálásához. Ez egy nagyon egyszerű osztály, a fő feladatát nem is a benne megfogalmazott funkcionalitás jelenti. Egy DataSource objektum két alapvető értékkel kerül inicializálásra: 

* Adatbázis kapcsolat
* Táblanév

Ez a kettő együtt jelenti az adatforrást. Az adatforrás metódusai:
#### __construct($table, $database)
A tábla egyértelmű, a $database argumentum viszont annak a Szervíznek a neve, melyet a ServiceManager::get metódusának adva egy Access-t kapunk válaszul.
#### getAccess():Access
#### getTable():string
#### getDatabase():string
A fenti metódusokkal lehet lekérdezni az adatforrás tulajdonságait. Az alábbi metódusok pedig egyszerűsítő rétegként helyezkednek el az Access felett.
#### pick(int $id)
#### collect(array $ids)
#### insert(array $data)
#### update(int $id, array $data)
#### delete(int $id)