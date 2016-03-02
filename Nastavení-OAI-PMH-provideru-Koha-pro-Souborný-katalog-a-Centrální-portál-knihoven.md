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

### Specifika setu pro CPK

**Pomohl vám tento návod?** Sdílejte také své zkušenosti na KohaCZ wiki. Pomůžete všem.