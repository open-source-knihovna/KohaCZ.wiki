Tato stránka popisuje přesné rozvržení adresářů v souborovém systému, které Koha využívá. Může se hodit např. při migraci na nový server, pro rychlou obnovu ze zálohy, apod.

# Instalace Kohy

* ```/etc/koha``` -- konfigurace
* ```/etc/cron.hourly/koha-common``` -- cron job
* ```/etc/cron.daily/koha-common``` -- cron job
* ```/etc/cron.d/koha-common``` -- cron job
* ```/usr/sbin``` -- binárky
* ```/usr/share/doc``` -- release notes
* ```/usr/share/koha``` -- instalace Kohy
* ```/usr/share/man``` -- manuály

# Každá instance (knihovna - $name) má svá data

* ```/etc/koha/sites/$name``` -- konfigurace
* ```/ect/apache2/sites-enabled/$name``` -- nastavení Apache
* ```/var/lib/koha/$name``` -- data Zebra indexeru
* ```/var/lib/mysql/koha_$name``` -- MySQL databáze
* ```/var/log/koha/$name``` -- logy
* ```/var/lock/koha/$name``` -- run-time lock soubory
* ```/var/run/koha/$name``` -- sockety, atd.
* ```/var/spool/koha``` -- zálohy