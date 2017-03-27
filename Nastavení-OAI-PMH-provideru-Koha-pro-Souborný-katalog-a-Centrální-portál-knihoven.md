# Nastavení
### Spuštění OAI provideru

_Administrace -> Společná nastavení systému -> Webové služby -> OAI-PMH_
![Nastaveni setu](http://knihovni-system-koha.cz/images/pictures_wiki/OAI-settings.jpg)

| Volba       | hodnota           |
| ------------- |:-------------:|
| OAI-PMH      | **povolit** |
| OAI-PMH:archiveID      | **sigla**  (např. ABA001)    |
| OAI-PMH:AutoUpdateSets | **povolit**     |
| OAI-PMH:ConfFile | **/etc/koha/oaiconf.yaml**|
| OAI-PMH:DeletedRecord| **nikdy nebude vymazána (persistent)**     |
| OAI-PMH:MaxCount| **50**    |

Poskytovaný konfigurační [soubor](https://github.com/open-source-knihovna/KohaCZ/blob/master/etc/oaiconf.yaml)
Soubor by měl mít práva 644.

### Nastavení OAI setu

_Koha -> Administrace -> Konfigurace OAI -> Nový Soubor_

| Volba       | hodnota           |
| ------------- |:-------------:|
| setSpec      | **NKP** |
| SetName      | **Souborný katalog** |

Takto pak vypadá vyplněná tabulka s parametru OAI setu:
![Nastaveni setu](http://knihovni-system-koha.cz/images/pictures_wiki/OAI_NKP.jpg)

Dále musíme nastavit mapování (Definovat mapování), které stanoví množinu dokumentů, které budou v OAI setu. Příklad uvádí případ, kdy do setu chcete zahrnout jen ty záznamy, které mají v poli 993 a podpoli $y hodnotu (kód typu dokumentu), která do OAI chcete zahrnout. Našem příkladě je to "KN", což znamená jen monografie. Kód zadejte podle své instalace. Další podmínky přidáte kliknutím na "OR".

![Mapovani OAI](http://knihovni-system-koha.cz/images/pictures_wiki/OAI_mapovani.jpg)

### Generování setu
Prvotní vytvoření setu provedeme z příkazové řádky zadáním

`/usr/share/koha/bin/migration_tools/build_oai_sets.pl -r`

V případě, že chceme set přegeneravat (před shrabováním)

`/usr/share/koha/bin/migration_tools/build_oai_sets.pl -i`

**Poznámka:** Automatizovat přegenerování můžete docílit snadno, přidáním příkazu do CRONu. Například může vypadat takto:

`40 18 * * * root koha-foreach --enabled /usr/share/koha/bin/migration_tools/build_oai_sets.pl -i -r
`
### Test funkčnosti
Váš OAI provider nyní běží na http://URL_vaseho_Koha_OPAC/cgi-bin/koha/oai.pl Po zadání dostanete výsledek odpovídající prázdnému dotazu

![Vysledek bad verb](http://knihovni-system-koha.cz/images/pictures_wiki/oai_bad_verb.jpg)

Můžete vyzkoušet zadat pokusný dotaz, který by již měl vypsat data, upravte datum a název setu:
http://URL_vaseho_Koha_OPAC/cgi-bin/koha/oai.pl?verb=ListRecords&set=NKP&metadataPrefix=marccpk&from=2016-01-01

Výsledek by pak měl vypadat nějak takto

![Priklad OAI vystupu](http://knihovni-system-koha.cz/images/pictures_wiki/OAI_example.jpg)

Pokud vše funguje, můžete přejít na domluvu s Národní knihovnou, která je [popsána v tomto článku.](https://github.com/open-source-knihovna/KohaCZ/wiki/Spolupr%C3%A1ce-se-Souborn%C3%BDm-katalogem-Caslin)

### Možné komplikace při přechodu na HTTPS
Pokud nasadíte na server zabezpěčenou komunikaci SSL až později, je třeba změnu Soubornému katalogu raději ohlásit. Změní se totiž logicky URL OAI setu. Je výhodnější shrabovat přímo správnou adresu, než nechávat server přesměrovávat provoz z původní nezabezpečené adresy an zabezpečenou. Zároveň tak zajistíte vyzkoušení a vyhnete se nečekaným a nechtěným výpadkům shrabování.

### Specifika setu pro CPK

CPK vyžaduje používání holdingového pole 996 podle dohodnutého mapování. Do OAI setu je tedy nutné vkládat i jednotky zapsané v poli 996. Musíme tedy:

* vytvořit set CPK
* nastavit mapování (podobně jako u set pro souborný katalog)
* vytvořit v souboru oaiconf.yaml nový metadatový formát (např. marccpk)
* vytvořit xsl šablonu, která správně mapuje data do pole 996 (ModifyMARCforCPK.xsl), [vzor upravte podle svých požadavků](https://gist.github.com/black23/5a06c6fecea6414fb43f)

**Pomohl vám tento návod?** Sdílejte také své zkušenosti na KohaCZ wiki. Pomůžete všem.