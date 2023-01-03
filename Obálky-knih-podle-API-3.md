Projekt obálky knih pro instalace Koha s nativním OPAC (bez VUFIND) a s protokolem API 3.
Zobrazování obálek pracuje na základě JavaScriptu, který je připojen k html stránce pro klienta.  
Prohlížeč klienta volá server obálky knih www.obalkyknih.cz s identifikací knihy a ze serveru 
dostane řadu odkazů na obrázek obálky, obsah, anotaci, citaci. Server Koha, který poskytuje html 
stránku detailu knihy musí být v projektu registrován. Registrace je na http://www.obalkyknih.cz/signup
Podrobný návod s vysvětlivkami naleznete na <br>
http://www.koha-community.cz/ObalkyKnihProKohaAPI3.pdf <br>
Kód JavaScriptu [stáhnete zde](https://gist.github.com/black23/a7cd2d892ef201a9ce2f206b07aeb32b). <br> 
Autorem uvedeného Java Scriptu je Jakub Kotrla.

Výše uvedené řešení není udržováno autorem. Doporučujeme používat [zásuvný modul ObálkyKnih](https://gitlab.com/open-source-knihovna/plugin-obalky-knih), který podporuje zobrazování obálek v rozhraní pro knihovníky i OPAC systému Koha.
Instalační balíčky je stažení, [naleznete zde](https://gitlab.com/open-source-knihovna/plugin-obalky-knih/-/releases).



