Ez egy egyszerű Python alapú kalkulátor, amely moduláris felépítésben készült.

Funkciók
összeadás
kivonás
szorzás
osztás

felhasználói menü választás
 Használt technológiák
def → függvények
return → érték visszaadás
if / elif / else → feltételek
input() → adat bekérés
print() → kiírás
import → modul használat

Projekt struktúra
kalkulator/
│
├─ muveletek.py   # matematikai műveletek
└─ main.py        # fő program (menü)

Használat
Lépj be a mappába:
cd kalkulator
Indítsd el a programot:
python main.py
Válassz műveletet a menüből.
Add meg a számokat.

Példa futás
1 - Összeadás
2 - Kivonás
3 - Szorzás
4 - Osztás

Válassz műveletet: 1
Első szám: 5
Második szám: 3

Eredmény: 8
Fájlok leírása
muveletek.py
tartalmazza a matematikai függvényeket
külön modulban van a tiszta kód miatt
main.py
felhasználói input kezelése
menü megjelenítés
függvények meghívása
