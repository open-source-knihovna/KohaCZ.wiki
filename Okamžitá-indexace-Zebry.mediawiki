1. Zakomentovat řádek z rebuild_zebra v souboru /etc/cron.d/koha-common, je to tento první řádek:
  */5 * * * * root test -x /usr/sbin/koha-rebuild-zebra && koha-rebuild-zebra -q $(koha-list --enabled)

2. V souboru 
 /etc/default/koha-common nastavit USE_INDEXER_DAEMON="no" na "yes"

3. Pro verzi 3.18.4 a starší: v souboru 
 /etc/default/koha-common 
nastavit 
 ALTERNATE_INDEXER_DAEMON="koha-index" 
Při upgrade na verzi 3.18.4 a novější nezapoměňte řádek naopak zakomentovat nebo smazat.

4. Restartovat Kohu: 
 service koha-common restart