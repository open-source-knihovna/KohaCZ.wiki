Zde je seznam několika základních Z-serverů, které se vám mohou hodit při katalogizaci v systému Koha. Včetně zahraničních zdrojů.

Nastavíte v _Administrace/Z39.50/SRU servery_

| Server       | hostitel: port           | databáze |syntaxe | kódování |typ záznamu | typ serveru
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|:-------------:|:-------------:|
| **Centrální porták knihoven (CPK)**    | www.knihovny.cz:9000 |cpk |USMARC | UTF8 | bibliografický | Z39.50
| **CPK, set akademických knihoven**    | www.knihovny.cz:9000 |cpk_univ |USMARC | UTF8 | bibliografický | Z39.50
| **CPK, zahraniční zdroje**    | www.knihovny.cz:9000 |cpk_zahr |USMARC | UTF8 | bibliografický | Z39.50
| **Báze autorit Národní knihovny**    | aleph.nkp.cz:9991 |aut-utf |USMARC | UTF8 |autoritní | Z39.50
| **Souborný katalog ČR (SKC)**    | aleph.nkp.cz:9991 |skc-utf |USMARC | UTF8 |bibliografický | Z39.50
| **SKC: zvukové dokumenty**    | aleph.nkp.cz:9991 |skca |USMARC | UTF8 |bibliografický | Z39.50
| **SKC: kartografické dokumenty**    | aleph.nkp.cz:9991 |skcmp |USMARC | UTF8 |bibliografický | Z39.50
| **SKC: hudebniny**    | aleph.nkp.cz:9991 |skch |USMARC | UTF8 |bibliografický | Z39.50
| **Česká národní bibliografie (ČNB)**    | aleph.nkp.cz:9991 |cnb-utf |USMARC | UTF8 |bibliografický | Z39.50
| **SKC periodika**    | aleph.nkp.cz:9991 |skcp-utf |USMARC | UTF8 |bibliografický | Z39.50
| **Ohlášené knihy (NKOK)**    | aleph.nkp.cz:9991 |NKOK |USMARC | UTF8 |bibliografický | Z39.50
| **Moravská zemská knihovna biblio**    | aleph.mzk.cz:9991 |MZK01-utf |USMARC | UTF8 |bibliografický | Z39.50
| **Súborný katalóg SR** [*](https://www.kis3g.sk/dokumenty/Z39_50_Info.pdf)   | z3950.snk.sk:1111 |clas01 |USMARC | UTF8 |bibliografický | Z39.50
| **Súborný katalóg periodík (Univerzitná knižnica Bratislava)** [*](https://www.kis3g.sk/dokumenty/Z39_50_Info.pdf)   | z3950.snk.sk:1111 |clas02 |USMARC | UTF8 |bibliografický | Z39.50
| **Lokálny katalóg (Univerzitná knižnica Bratislava)** [*](https://www.kis3g.sk/dokumenty/Z39_50_Info.pdf)   | z3950.snk.sk:1111 |clas05 |USMARC | UTF8 |bibliografický | Z39.50
| **Library of Congress**    | lx2.loc.gov:210 |LCDB |USMARC | UTF8 |bibliografický | Z39.50
| **Library of Congress Authority**    | 140.147.249.67:210 |NAF |USMARC | UTF8 |autoritní | Z39.50

Pokud potřebujete získávat záznamy z dalších zdrojů, které neposkytují Z39.50 přímo, můžete k tomu využít službu Centrálního portálu knihoven (CPK). Služba nahradila Jednotnou informační bránu (JIB), která byla ukončena ke konci roku 2018. Více informací na [na webu Knihovny.cz.](https://www.knihovny.cz/Portal/Page/materialy-a-nastroje-pro-knihovny#z39-50)