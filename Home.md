# Dokumentáció

A fájlok:
* [main.js](##main.js)
* modules
    * [board.js](##board.js)
        * [board](####board) objektum
        * [getMousePos](####getMousePos) függvény
        * [clickStart](####clickStart) függvény
        * [clickEnd](####clickEnd) függvény
        * [onWheel](####onWheel) függvény
    * [game.js](##game.js)
        * [game](####game) objektum
        * [isMoving](####isMoving) függvény
        * [shade](####shade) függvény
        * [updateGame](####updateGame) függvény
        * [drawGame](####drawGame) függvény
    * [menu.js](##menu.js)
        * [menu](####menu) objektum
        * [updateMenu](####updateMenu) objektum
        * [drawMenu](####drawMenu) objektum
    * [objects.js](##objects.js)
        * [Ball][####Ball] objektum
        * [Rect][####Rect] objektum
        * [overlap][####overlap] függvény
        * [ballToBall][####ballToBall] függvény
        * [ballToRect][####ballToRect] függvény
    * [vector.js](##vector.js)
        * [Vector](####Vector) objektum
        * [magn](####Vector) függvény
        * [proj](####Vector) függvény
        * [unit](####Vector) függvény
        * [deg](####Vector) függvény

## main.js
A játék futtatását teszi lehetővé, beállítja a méretet és a fő ciklus kezdeti állapotát.

## board.js
Ez a fájl a html canvas létrehozásáért és annak kezeléséért felelős. A játék többi eleme ezt a canvast használja a játék megjelenítésére. Az egyes függvények a felhasználó bemeneteit olvassák.

#### board
A board.js fájl lényegi része, egy objektum amely megát a html canvast és különféle eseményfigyelőket tartalmaz. Függvényei inicializálják és beállítják az objektumot.

#### getMousePos
Egy event listener segítségével lekéri a felhasználó egérmutatójának a canvas -hoz relatív pozícióját.

#### clickStart
Lekéri a felhasználói egér gombjainak bemenetét.

#### clickEnd
Jelzi, hogyha a felhasználó egérgombjai nyugalmi állapotban vannak.

#### onWheel
A felhasználó egerén található görgő pozícióját olvassa.

## game.js
A játékmenet objektumát, és a játék frissítéséhez és megjelenítéséhez való függvényeket tartalmazza.

#### game
Ez az objektum, tartalmaz minden változót, ami a játékmenet során használatba kerül. (pl.: játékosok, labda, ütés ereje, pontszámok stb.) Set függvénye segítségével állítja be a játékosok száma alapján változóit, és reset függvényével visszaállítja a játékosok felállását alaphelyzetbe a pontok nullázása nélkül.

#### isMoving
A játékban levő labda és játékosok mozgása alapján ellenőrzi, hogy a játék mozgásban van-e. Ez azért van, mert mozgás közben a játékosok nem választhatóak ki és nem lőhetnek. A játék allásának ellenőrzése a játék megállása után történik.

#### shade
A játék szüneteltetése esetén elsötétíti a képernyőt.

#### updateGame
A játékosok állását, a labdát ellenőrzi és frissíti, továbbá a fizikai szimulációt, és az ütközések kezelését is ez a függvény végzi el.

#### drawGame
Minden rajzolási periódusban törli és újrarajzolja a kimenetként adott képet, a játékosokról, labdáról, pályáról és felhasználói kezelőfelületről.

## menu.js
A menü rendszer működéséért felelős fájl, a menü paramétereit, beállítását, frissítését és kirajzolását teszi lehetővé.

#### menu
A menü elrendezésnek és pozíciójának, továbbá a menü lista elemeinek listáját tartalmazza. Set függvényei az egyes esetekben megjelenítendő menük értékeit állítják be. (pl.: főmenü, szünet menü stb.)

#### updateMenu
A felhasználó kurzor pozíciója alapján figyeli az egyes menü elemek kijelölését és azok kiválasztása esetén jelzi a kiválasztott listaelemet.

#### drawMenu
A menü címét és listaelemeit jeleníti meg a menü beállított pozíciójában, továbbá jelzi a felhasználó kurzora által kijelölt menüelemet.

## objects.js
A játék által kezelt körök és téglalapok kezeléséhez és példányosításához adja meg az eszközöket.

#### Ball
Egy kör objektum paramétereit írja le, legyen az játékos, vagy maga a labda. Tartalmaz pozíció, sügár, súly és típus információkat.

#### Rect
Az előzőhöz hasonlóan, ezesetben egy téglalap objektumot ír le bal felső sarkának, szélességének, magasságának és típusának megfelelően.

#### overlap
Két intervallum átfedését számolja, amennyiben történt átfedés köztük.

#### ballToBall
Két Ball objektum ütközését vizsgálja, amely alapján a játék a lepattanás irányát és mértékét határozza meg.

#### ballToRect
Egy Ball és egy Rect objektum ütközését vizsgálja, amely az előzőhöz hasonlóan visszapattanás irányának és mértékének megállapításához szükséges.

## vector.js
A játék fizikai reprezentálásához szükséges vektorokat és vektorműveleteket biztosítja.

#### Vector
Egy kétdimenziós vektort ír le x és y koordináta alapján.

#### magn
Egy paraméterül adott vektor hosszát számolja, amelyet visszatérési értékként ad vissza.

#### proj
Kér két vektort, majd a másodiknak megadott vektor vetületét kiszámítja az elsőre, és azt adja visszatérési értékként.

#### unit
Kiszámolja egy megadott vektor egységvektorát.

#### deg
Két megadott vektor által legkisebb bezárt szöget számolja ki.