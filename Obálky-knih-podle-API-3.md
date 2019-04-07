Projekt obálky knih pro instalace Koha s nativním OPAC (bez VUFIND) a s protokolem API 3.
Zobrazování obálek pracuje na základě JavaScriptu, který je připojen k html stránce pro klienta.  
Prohlížeč klienta volá server obálky knih www.obalkyknih.cz s identifikací knihy a ze serveru 
dostane řadu odkazů na obrázek obálky, obsah, anotaci, citaci. Server Koha, který poskytuje html 
stránku detailu knihy musí být v projektu registrován. Registrace je na http://www.obalkyknih.cz/signup