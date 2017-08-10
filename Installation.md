# Installáció
#### 1. Hozd létre a projektet!

```
composer create-project laborci/phlex-project **MyAwesome** --stability dev
cd MyAwesome
```
#### 2. Installáld a JS függőségeket!
```
npm insall
bower install
```
#### 3. Futtasd le a build scriptet

```
npm run build
```
#### 4. Hozz létre egy üres adatbázist a projektedhez!

#### 5. Konfiguráld a környezetet!
```
./phlex px:configure
```
A fenti parancs két fájlt hoz léter a **config** könytárban és egy *.htaccess* fájlt a **public** mappában. A *config/local.conf* fájlt töltds be az apache webszervered konfigurációi közé!

#### 6. Inicializáld az applikációt

```
./phlex app:init
```
Ennek hatására léterjön egy user tábla az adatbázisban és belekerül egy darab felhasználó (login: **elvis@presley.com**, password: **vegas**)

#### 7. Teszteld a böngészőben!

Az 5-ös pontban megadott domain-en (pl:yourawesome.com) teszteld, hogy sikerült e minden! (http://www.yourawesome.com és http://admin.youravesome.com)
