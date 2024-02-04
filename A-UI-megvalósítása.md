## Pár információ

A PyQt5 úgy működik, hogy van egy Main ablak, aminek beállítható egy központi Widget, amelyet tartalmazni fog. A widget-ek ugyanakkor több további widget-et is tartalmazhatnak. <br>
A kavarodás elkerülése végett, a widget-ek QGridLayout-ot használnak (ahogy fentebb írtam, a Main ablaknak van saját layout-ja, ezt nem fogjuk tudni átállítani).
A widget-ek egymással PySignal-okon keresztül kommunikálnak. A konvenció az, hogy ne használjunk több signal-t, inkább küldjünk a signal-okkal int kódokat, melyeknek a jelentését a kódban rögzítjük. Pl: 0 - exit, 1 - new tortura, stb

## A TorturApp UI-ja

A view könyvtár tartalmazza a MainWindow-t, melynek 3 widget-je van, melyeket signal által kapott jelzésre váltogat:
- manager
- setup
- welcome

A welcome_widget fogja üdvözölni a felhasználót, innen lehet új tortúrát indítani, vagy egy régebbit folytatni.
Amennyiben újat indítunk, a MainWindow a welcome widget-et a setup widget-re váltja, mely a view/setup alatt található. Ebben a widget-ben fog megjelenni az összes view/setup/widgets -ben lévő widget szépen sorban (tehát egyszerre csak egyet). Először a felhasználó a tábort és a korcsoportot választja ki, majd különféle plusz beállításokat ad meg (blokkok, feladatok száma, stb), végül feltöltheti a fájlokat (csapatok és feladatmegoldások). <br>
Ha megvan a setup vagy a welcome widget-ben a tortúra folytatása lett kiválasztva, a MainWindow a manager widget-re cseréli a central widget-jét. <br>
A manager widget a view/manager alatt található, és a mellette lévő widgets könyvtárban található widget-eket jeleníti meg a következőképpen:
- Felül, mint menübar végig látható lesz a menubar widget
- A menubar alatt a kettéosztott ablak bal oldalán végig látható lesz a team selector widget, melyen csapatot választhatunk ki
- A menubar alatt a kettéosztott ablak jobb oldalán változó widget-ek lesznek a menubar -tól  és a team selector -tól függően:
  - eredmény felvitele
  - blokkosított eredmény felvétele
  - blokk vége információ
  - javítás
  - tabella
  - név alapján csapat keresése
  - tortúra befejezése

