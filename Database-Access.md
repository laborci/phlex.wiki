## Access

Magát a kapcsolatot kezelő osztály, konstruktorában egy connection url-t kap, amiben minden a kapcsolat felépítéshez szükséges paraméter szerepel. Az access nagyon sok metódussal segíti a hozzáférést az adatbázishoz, melyek között szerepel az összes CRUD metódus és még egy rakás egyéb segédmetódus is. A teljesség igénye nélkül a következőket használhatod

### Lekérdezések
#### SqlBuilder
Mielőtt a lekérdezések részletezéséről olvashatnál, ismerd meg az SqlBuilder-t. Majdnem minden lekérdező metódus ugyan azt a lentebbi szignatúrát használja érdemes most elolvasnod, hogy mit is tud ez a funkció.

```php
method(string $sql, ...$sqlParams)
```
Ez egy nagyon egyszerű és nagyon kényelmes interface-t kínál az SqlInjection támadásokkal szemben, ugyanis a paramétereket nem az sql-be kell befűzd kézzel, hanem rábízod az SqlBuilderre az alábbiak szerint. Amellett, hogy a funkció hasznos, a használata olvashatóvá teszi a kódodat is.

```php
$rows = $access->getRows("SELECT * FROM @1 WHERE id=$2 AND age>$3", 'user', 12345, 18);
```
Aminek az eredménye az alábbi SQL:

```sql
SELECT * FROM `user` WHERE id='12345' AND age>18
```

Az SqlBuilder nagyon egyszerű string behelyettesítésen alapul, viszont minden paraméterként átadott stringet escape-el, ellehetetlenítve az SQL Injection-t. Valószínüleg nem kíván további magyarázatot a fenti példa, de a biztonság kedvéért: a $2 és $3 stringek lesznek lecserélve a $userId és $minAge argumentumokra. A @1 string viszont SQL entitásként lesz kezelve, azaz backtick aposztrófok közé teszi a rendszer. Ezzel a szignatúrával a Phlex adatbáziskezelő rétegében sok helyen találkozhatsz!

#### getRows(string $sql, ...$sqlParams)
Ez az alapműködés. Visszaadja a sorokat az SQL-ed alapján.

#### getRowsWithKey(string $sql, ...$sqlParams)
Nagyon hasonlít a getRows-ra, a különbség annyi, hogy a sorokat egy asszociatív tömbben adja vissza, mégpedig úgy, hogy az első érték lesz a tömb kulcsa.

#### getRow(string $sql, ...$sqlParams)
Egyetlen egy sort ad vissza. Ha az sql-ed alapján több sor is lenne az eredmény, csak az első lesz az, amit ez a hívás válaszként ad.

#### getRowById(string $table, int $id)
Egy sort ad vissza a megadott táblából, mégpedig az id mezőre szűrve.

#### getRowsById(string $table, array $ids)
Nagyon hasonló a fentihez, csak több sort ad vissza, hiszen több azonosítót is fogad az $ids tömbben.

#### getValue(string $sql, ...$sqlParams)
Egyetlen egy sornak egyetlen egy értékét fogja visszaadni.

```
$userName = $access->getValue("SELECT name FROM user WHERE id=$1", $userId);
```

#### getValues(string $sql, ...$sqlParams)
Lekérdezi az $sql alapján a sorokat, de csak az első értékeket adja vissza, nem a teljes sorokat. Így tudsz lekérdezni például csak neveket egy user táblából.

#### getValuesWithKey(string $sql, ...$sqlParams)
A getValues-hoz hasonlóan értékeket ad vissza, mégpedig az SQL-edben szereplő második mező alapján. Ugyanis az első mező lesz a tömb kulcsa, amiben az értékeket megkapod.

### Beszúrás

#### insert(string $table, array $data, bool $ignore = false):int

A nevének megfelelően egy sort szúr be a paraméterként kapott táblába. Az adatokat egy asszociatív tömbben kell átadnod ($data). Ha `INSERT IGNORE` szerű beszúrást szeretnéd, akkor az $ignore argumentumot igazra kell állítanod. A metódus a beszúrt sor azonosítójával tér vissza.

### Módosítás

#### update(string $table, Filter $filter, array $data):int
Az inserthez hasonló szignatúrával találkozhatsz az update metódusban is. Mely táblába ($table) milyen adatokat ($data) szeretnél beszúrni. Visszatérési értékként a módosított rekordok számát kapod.

Viszont észreveheted, hogy egy új argumentumot is használunk, ami a filter, amivel az UPDATE sql WHERE szegmensét tudod megadni. Ennek részletezéséről később olvashatsz a Filterek bemutatásánál.

#### updateById(string $table, int $id, array $data):int
Nagyon hasonló a fenti metódushoz, csak ez nem Filtert használ, hanem egyetlen sort módosít a megadott $id szerint.

### Törlés

#### delete(string $table, Filter $filter):int
Töröl a megadott táblából a megadott Filter mentén. Visszatérésként a törölt sorok számát adja vissza.

#### deleteById(string $table, int $id):int
Egy sort töröl a táblából a megadott azonosító alapján.

### Escape & Quote
#### buildSQL(string $sql, array $sqlParams = []):string
#### quote($subject, bool $quote = true):string
#### quoteArray(array $array, bool $quote = true):array
#### escapeSQLEntity($subject):string
#### escapeSQLEntities(array $array):array

### Tranzakciók
#### beginTransaction():bool
#### commit():bool
#### rollBack():bool
#### inTransaction():bool

### Table manipulation
#### tableExists(string $table):bool
#### getTableType(string $table):string
#### renameTable(string $from, string $to):void
#### addTable(string $table, string $properties):void
#### deleteTable(string $table):void
#### addView(string $view, string $select):void
#### deleteView(string $view):void

### Field manipulation
#### fieldExists(string $table, string $field):bool
#### addField(string $table, string $field, string $properties):void
#### deleteField(string $table, string $field):void
#### getFieldList(string $table):array
#### getFieldData(string $table):array
#### getEnumValues(string $tableName, string $field):array
