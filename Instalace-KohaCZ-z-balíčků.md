Instalace z balíčkoů je jednoduchá. Nejprve si stáhněte klíč:

`wget -q -O- http://debian.knihovni-system-koha.cz/kohacz.asc | sudo apt-key add -`


Dále si přidejte si náš repozitář do zdrojů

pro amd64
`echo 'deb http://debian.knihovni-system-koha.cz jessie main' | sudo tee /etc/apt/sources.list.d/kohacz.list`

pro i386 (procesory na architektuře AMD Cortex)

`echo 'deb http://debian.knihovni-system-koha.cz dists/jessie/main/binary-i386/' | sudo tee /etc/apt/sources.list.d/kohacz.list`

obnovte seznam balíčků
`apt-get update`

a naistalujte Kohu
`apt-get install koha-common`

nebo ji aktualizujte na poslední verzi
`apt-get upgrade koha-common`

Balíčky jsou aktuálně dostupné pro architektury:
* amd64
* i386

Služba je v testovacím režimu a nedoporučujeme zatím využití baláíčků v produkčních prostředích.


