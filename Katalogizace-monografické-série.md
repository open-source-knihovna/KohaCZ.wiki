**Níže popsaný způsob je zatím experimentální. Použití v produkčních systémech je vlastní nebezpečí do doby, než vyjde oficiální metodika od NKP.**

Údaje o monografické sérii se vkládájí do pole 787: Další související záznamy. Pole je opakovatelné.
Nejprve doplňte o případná chybějící podpole v katalogizačních šablonách.

![Pole 787](https://www.koha.cz/images/wiki/787_sablona_res.png)

Indikátory

| 1. |   2. |
|---|---|
| 0 nebo 1  |  8: musí být vyplněno |

Podpole

| podpole  |  popis |  hodnota|
|---|---|---|
| g  |  Díl |číslo bez tečky|
| i  |  Informace o vztahu |vždy uvést "**Z cyklu:**"|
| t  |  Název |Vyplní se název série|

Příklad vyplnění v editoru pro katalogizaci

![Zpracovnání v editoru](https://www.koha.cz/images/wiki/koha_dilovka.png)

### Podpole $t
Nastávají dvě možnosti:
série se pojmenuje podle [1. dílu](https://vufind.knihovna-uo.cz/vufind/Search/Results?lookfor=Game&type=Series787&limit=20&sort=series787_sort) (Game)
série se pojmenuje podle zažitého názvu ([Adrian Mole](https://vufind.knihovna-uo.cz/vufind/Search/Results?lookfor=%22Adrian+Mole%22&type=Series787&sort=series787_sort))
Protože nastávají různé kombinace, vydavatelé vydávají série po kusech a odlišně, metodologie se bude hodit.
Speciální případy:
Série obsahuje několik subsérii, např. R. A. Salvatore: [Legenda o Drizztovi](https://vufind.knihovna-uo.cz/vufind/Record/66574). Hlavní série by měla být uvedena jako první.

Příklad:

* [celá série](https://vufind.knihovna-uo.cz/vufind/Search/Results?lookfor=%22Legenda+o+Drizztovi%22&type=Series787&sort=series787_sort)

* [subsérie](https://vufind.knihovna-uo.cz/vufind/Search/Results?lookfor=%22Temn%C3%BD+elf%22&type=Series787&sort=series787_sort)

Pokud máte v databázi Koha metadata uložena ve výše popsané struktuře, můžete si nastavit jejich [zobrazování ve VuFindu](https://github.com/open-source-knihovna/KohaCZ/wiki/Indexace-metadat-monografick%C3%BDch-s%C3%A9ri%C3%AD-ve-Vufindu-a-jejich-vyu%C5%BE%C3%ADt%C3%AD-p%C5%99i-vyhled%C3%A1n%C3%AD) a rozhraní [Kohy](https://github.com/open-source-knihovna/KohaCZ/wiki/Zobrazen%C3%AD-metadat-monografick%C3%BDch-seri%C3%AD-v-rohran%C3%AD-Koha)

Zdroj informací: [blog NKP](http://katdotaz.nkp.cz/zobraz.phtml?id=704)