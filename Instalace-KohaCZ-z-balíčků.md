**Nejnovější verze balíčku KohaCZ je 16.05.05**

### Obecně o balíčcích
Instalace z balíčků je jednoduchá. Aktuálně jsou k dispozici balíčky pro architektury:
* amd64
* i386

Využít je můžete v operačních systémech Debian Jessie nebo Ubuntu a z něj odvozených distribucích (Xubuntu, Linaro atd.)

### Zprovoznění instalace z balíčků na vašem serveru
**Nejprve nainstalujte balíček apt-transport-https:**

`apt-get install apt-transport-https`

**Poté si stáhněte klíč:**

`wget -q -O- https://debian.koha.cz/kohacz.asc | sudo apt-key add -`

**Dále si přidejte náš repozitář do zdrojů**

pro amd64 a i386:

`echo 'deb https://debian.koha.cz jessie main' | sudo tee /etc/apt/sources.list.d/kohacz.list`

pro armhf (procesory na architektuře AMD Cortex) a další architektury (bez záruky): 

`echo 'deb https://debian.koha.cz dists/jessie/main/binary-i386/' | sudo tee /etc/apt/sources.list.d/kohacz.list`

**Obnovte seznam balíčků:**

`apt-get update`

**Nainstalujte Kohu:**

`apt-get install koha-common`

**Nebo ji aktualizujte na poslední verzi:**

`apt-get upgrade koha-common`

**Při změně závislostí (zpravidla nová hlavní verze):**

`apt-get dist-upgrade koha-common`

**Poznámka:** *Pokud máte databázi nainstalovanou na stejném serveru jako Kohu, a při upgradu Vám systém nabízí i upgrade databáze, tak jej proveďte nejprve samostatně a teprve poté upgradujte zbytek systému*



