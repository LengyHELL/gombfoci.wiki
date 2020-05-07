# Dokumentáció

A fájlok:
* [main.js](#mainjs)
* modules
    * [board.js](#boardjs)
        * [board objektum](#board-objektum)
        * [getMousePos függvény](#getMousePos-függvény)
        * [clickStart függvény](#clickStart-függvény)
        * [clickEnd függvény](#clickEnd-függvény)
        * [onWheel függvény](#onWheel-függvény)
    * [game.js](#gamejs)
        * [game objektum](#game-objektum)
        * [isMoving függvény](#isMoving-függvény)
        * [shade függvény](#shade-függvény)
        * [updateGame függvény](#updateGame-függvény)
        * [drawGame függvény](#drawGame-függvény)
    * [menu.js](#menujs)
        * [menu objektum](#menu-objektum)
        * [updateMenu függvény](#updateMenu-függvény)
        * [drawMenu függvény](#drawMenu-függvény)
    * [objects.js](#objectsjs)
        * [Ball objektum](#Ball-objektum)
        * [Rect objektum](#Rect-objektum)
        * [overlap függvény](#overlap-függvény)
        * [ballToBall függvény](#ballToBall-függvény)
        * [ballToRect függvény](#ballToRect-függvény)
    * [vector.js](#vectorjs)
        * [Vector objektum](#Vector-objektum)
        * [magn függvény](#magn-függvény)
        * [proj függvény](#proj-függvény)
        * [unit függvény](#unit-függvény)
        * [deg függvény](#deg-függvény)

## main.js
A játék futtatását teszi lehetővé, beállítja a méretet és a fő ciklus kezdeti állapotát.

## board.js
Ez a fájl a html canvas létrehozásáért és annak kezeléséért felelős. A játék többi eleme ezt a canvast használja a játék megjelenítésére. Az egyes függvények a felhasználó bemeneteit olvassák.

#### board objektum
A board.js fájl lényegi része, egy objektum amely megát a html canvast és különféle eseményfigyelőket tartalmaz. Függvényei inicializálják és beállítják az objektumot.

#### getMousePos függvény
Egy event listener segítségével lekéri a felhasználó egérmutatójának a canvas -hoz relatív pozícióját.

#### clickStart függvény
Lekéri a felhasználói egér gombjainak bemenetét.

#### clickEnd függvény
Jelzi, hogyha a felhasználó egérgombjai nyugalmi állapotban vannak.

#### onWheel függvény
A felhasználó egerén található görgő pozícióját olvassa.

## game.js
A játékmenet objektumát, és a játék frissítéséhez és megjelenítéséhez való függvényeket tartalmazza.

#### game objektum
Ez az objektum, tartalmaz minden változót, ami a játékmenet során használatba kerül. (pl.: játékosok, labda, ütés ereje, pontszámok stb.) Set függvénye segítségével állítja be a játékosok száma alapján változóit, és reset függvényével visszaállítja a játékosok felállását alaphelyzetbe a pontok nullázása nélkül.

#### isMoving függvény
A játékban levő labda és játékosok mozgása alapján ellenőrzi, hogy a játék mozgásban van-e. Ez azért van, mert mozgás közben a játékosok nem választhatóak ki és nem lőhetnek. A játék allásának ellenőrzése a játék megállása után történik.

#### shade függvény
A játék szüneteltetése esetén elsötétíti a képernyőt.

#### updateGame függvény
A játékosok állását, a labdát ellenőrzi és frissíti, továbbá a fizikai szimulációt, és az ütközések kezelését is ez a függvény végzi el.

#### drawGame függvény
Minden rajzolási periódusban törli és újrarajzolja a kimenetként adott képet, a játékosokról, labdáról, pályáról és felhasználói kezelőfelületről.

## menu.js
A menü rendszer működéséért felelős fájl, a menü paramétereit, beállítását, frissítését és kirajzolását teszi lehetővé.

#### menu objektum
A menü elrendezésnek és pozíciójának, továbbá a menü lista elemeinek listáját tartalmazza. Set függvényei az egyes esetekben megjelenítendő menük értékeit állítják be. (pl.: főmenü, szünet menü stb.)

#### updateMenu függvény
A felhasználó kurzor pozíciója alapján figyeli az egyes menü elemek kijelölését és azok kiválasztása esetén jelzi a kiválasztott listaelemet.

#### drawMenu függvény
A menü címét és listaelemeit jeleníti meg a menü beállított pozíciójában, továbbá jelzi a felhasználó kurzora által kijelölt menüelemet.

## objects.js
A játék által kezelt körök és téglalapok kezeléséhez és példányosításához adja meg az eszközöket.

#### Ball objektum
Egy kör objektum paramétereit írja le, legyen az játékos, vagy maga a labda. Tartalmaz pozíció, sügár, súly és típus információkat.

#### Rect objektum
Az előzőhöz hasonlóan, ezesetben egy téglalap objektumot ír le bal felső sarkának, szélességének, magasságának és típusának megfelelően.

#### overlap függvény
Két intervallum átfedését számolja, amennyiben történt átfedés köztük.

#### ballToBall függvény
Két Ball objektum ütközését vizsgálja, amely alapján a játék a lepattanás irányát és mértékét határozza meg.

#### ballToRect függvény
Egy Ball és egy Rect objektum ütközését vizsgálja, amely az előzőhöz hasonlóan visszapattanás irányának és mértékének megállapításához szükséges.

## vector.js
A játék fizikai reprezentálásához szükséges vektorokat és vektorműveleteket biztosítja.

#### Vector objektum
Egy kétdimenziós vektort ír le x és y koordináta alapján.

#### magn függvény
Egy paraméterül adott vektor hosszát számolja, amelyet visszatérési értékként ad vissza.

#### proj függvény
Kér két vektort, majd a másodiknak megadott vektor vetületét kiszámítja az elsőre, és azt adja visszatérési értékként.

#### unit függvény
Kiszámolja egy megadott vektor egységvektorát.

#### deg függvény
Két megadott vektor által legkisebb bezárt szöget számolja ki.