# Nastavení
### Spuštění OAI provideru

_Administrace/Společná nastavení systému/Webové služby/OAI-PHM_
![Nastaveni setu](http://knihovni-system-koha.cz/images/pictures_wiki/OAI-settings.jpg)

| Volba       | hodnota           |
| ------------- |:-------------:|
| OAI-PMH      | **povolit** |
| OAI-PMH:archiveID      | **sigla**  (např. ABA001)    |
| OAI-PMH:AutoUpdateSets | **povolit**     |
| OAI-PMH:DeletedRecord| **nikdy nebude vymazána (persistent)**     |
| OAI-PMH:MaxCount| **50**    |

Poskytovaný konfigurační [soubor](https://github.com/open-source-knihovna/KohaCZ/blob/master/etc/oaiconf.yaml)
Soubor by měl mít práva 644.

### Nastavení OAI setu

_Koha -> Administrace -> Konfigurace OAI -> Nový Soubor_

![Nastaveni setu](http://knihovni-system-koha.cz/images/pictures_wiki/OAI_NKP.jpg)

Dále musíme nastavit mapování (Definovat mapování), které stanoví množinu dokumentů, které budou v OAI setu. Příklad uvádí případ, kdy do setu chcete zahrnout jen ty záznamy, které mají v poli 993 a podpoli $y hodnotu KN. Což znamená jen monografie. Další podmínky přidáte kliknutím na "OR".

![Mapovani OAI](http://knihovni-system-koha.cz/images/pictures_wiki/OAI_mapovani.jpg)

### Generování setu
Prvotní vytvoření setu provedeme z příkazové řádky zadáním

`/usr/share/koha/bin/migration_tool/build_oai_sets.pl -r`

V případě, že chceme set přegenoravat (před shrabováním)

`/usr/share/koha/bin/migration_tool/build_oai_sets.pl -i`

**Poznámka:** Automatizovat přegenerování můžete docílit snadno, přidáním příkazu do CRONu.

### Test funkčnosti
Váš OAI provider nyní běží na http://URL_vaseho_Koha_OPAC/cgi-bin/koha/oai.pl

`OAI-PMH xsi:schemaLocation="http://www.openarchives.org/OAI/2.0/ http://www.openarchives.org/OAI/2.0/OAI-PMH.xsd"><responseDate>2016-03-02T20:11:03Z</responseDate><request>http://opac.moderniknihovna.cz/opac/oai.pl</request><error code="badVerb">No verb supplied</error></OAI-PMH>`

Můžete vyzkoušet zadat pokusný dotaz, který by již měl vypsat data, upravte datum a název setu:
http://URL_vaseho_Koha_OPAC/cgi-bin/koha/oai.pl?verb=ListRecords&set=NKP&metadataPrefix=marccpk&from=2016-01-01
Výsledekby pak měl vypadat nějak takto

![Priklad OAI vystupu](http://knihovni-system-koha.cz/images/pictures_wiki/OAI_example.jpg)

### Specifika setu pro CPK

CPK vyžaduje používání holdingového pole 996 podle dohodnutého mapování. Do OAI setu je tedy nutné vkládat i jednotky zapsané v poli 996. Musíme tedy:

* vytvořit set CPK
* vytvořit v souboru oaiconf.yaml nový metadatový formát (např. marccpk)
* vytvořit xsl šablonu, která správně mapuje data do pole 996 (ModifyMARCforCPK.xsl), [vzor upravte podle svých požadavků](https://gist.github.com/black23/5a06c6fecea6414fb43f)

**Pomohl vám tento návod?** Sdílejte také své zkušenosti na KohaCZ wiki. Pomůžete všem.