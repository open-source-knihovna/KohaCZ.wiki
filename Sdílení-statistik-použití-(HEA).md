Hea je projekt sběru anonymizovaných dat z instalací systému Koha. Díky němu mají vývojáři a všichni další zájemci možnost zjistit, jaké verze systému jsou nejpoužívanější, jak velké jsou fondy knihoven a jaké nastavení používají.

# Důležité odkazy
## Význam slova hea
http://maoridictionary.co.nz/word/1006
## Výsledky sběru dat
http://hea.koha-community.org
## Seznam zúčastněných knihoven
http://hea.koha-community.org/libraries

# Nastavení systému
## Administrace Koha
/cgi-bin/koha/admin/preferences.pl

Ve společných nastaveních systému vyhledejte "hea" a nastavte tyto parametry
* UsageStats: "sdílet"
* UsageStatsCountry: "Czech Republic"
* UsageStatsLibraryName: _název knihovny_
* UsageStatsLibraryType: např. "veřejná"
* UsageStatsLibraryUrl: _webová adresa knihovny_

## Test funkčnosti
1. Přihlaste se na server jako root
2. Příkaz `set | grep koha` by měl vypsat alespoň `KOHA_CONF` a `PERL5LIB`
3. Pokud uvedené proměnné chybí, editujte soubor `/root/.bashrc` a přidejte do něj tyto řádky:
 ```
export KOHA_CONF=/etc/koha/sites/[název_instance]/koha-conf.xml

export PERL5LIB=/usr/share/koha/lib
```
4. Vynuťte opětovné načtení .bashrc a pak zopakujte bod 2

 ```
 . /root/.bashrc
```
5. Otestujte odesílání statistik s vynucenou aktualizací dat

 ```
/usr/share/koha/bin/cronjobs/share_usage_with_koha_community.pl -v -f
```
6. Mělo by se zobrazit
`Data need to be updated`
7. Zopakujte test znovu, ale bez parametru -f (force)
8. Mělo by se zobrazit
`Data don't need to be updated`