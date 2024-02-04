## Általános cél
A tortúra közkedvelt (xd) tábori program, mely lényegében egy csapatos matematikaverseny. A csapatok megkapják a feladatot/feladatokat, megoldják, visszahozzák, és bediktálják az eredményt, majd megkapják, hogy adott feladatból mennyi lett jó. <br>
Célunk, hogy ennek a programnak a könnyed lebonyolításához egy szoftvert hozzunk létre, mely egyszerű és könnyen használható.

## A szoftver működése
Az alkalmazás elindítása után a felhasználó el tud indítani egy új tortúrát vagy ki tud választani egy régebbit. Új tortűra kiválasztása esetén a felhasználónak be kell tudni állítania az alábbi adatokat:
- tábor helyszíne, időpontja
- versenyző csapatok korcsoportja
- blokkok, feladatok száma, blokkos/egyesével adogatós
- csapatok továbbengedése (50% / 50%+1 / manuális továbbengedés)
- feladatok megoldásai
- csapatok (tagok)


Ezen adatok beállítása után vagy abban az esetben, ha a felhasználó a tortúra folytatására kattintott, a tortúra elkezdődik. A felhasználónak az alábbi funkciókat kell tudnia elérnie:
- Megoldás beadása
- Tabella/pontszámok
- Keresés név alapján, csapatok adatainak mutatása
- Hibajavítás
- Tortúra lezárása

## Technikai információk
A tortúra szoftvere a következőkből épül fel:
- main
  - logic : backend, a logikát, osztályokat tartalmazza
  - view : egyszerű UI, mely megjeleníti a szükséges dolgokat
    - stylesheet : tartalmazza a stílust, melyet az egész view-ra ráhúzva szép, rendezett felületet kapunk
  - api : a view és a logic között helyezkedik el, kettő közötti kommunikációt valósítja meg
  - docs : a tortúra során keletkező adatokat tárolja
- test
  - unittests : a backend unit tesztjeit tartalmazza
  - e2e : összetettebb, end to end teszteket tartalmaz

[The logic of the Tortura](https://drive.google.com/file/d/1aXhBN88J-ugiK_qK2IqJsWRX9foEMZdu/view?usp=sharing)

[The new Tortura plan](https://drive.google.com/file/d/1VqcsswOjJuzkHIWenGAptKsMrkVCYopR/view?usp=sharing)

[Tortúra struktúrája a reform után](https://docs.google.com/document/d/1hO_UjKdmaNBK6uB2TjssZRdhRITeJuK2kjCeBK2T0O0/edit#heading=h.lnw5hakcpvwk)
