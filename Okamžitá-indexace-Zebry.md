**Upozornění:** Od verze **16.05** je okamžitá indexace zapnuta ve výchozím nastavení a tento návod není třeba aplikovat!

Výchozí nastavení Zebry je takové, že se reindexace provádí jednou za 5 minut. To je však vhodné pouze pro malé knihovny, které katalogizují záznamy nebo je importují pouze minimálně. Většina knihoven tedy bude volit nastavení, kdy se Zebra reindexuje při každé změně v záznamech.

1. Zakomentovat řádek z rebuild_zebra v souboru `/etc/cron.d/koha-common`, je to tento první řádek:
<pre>*/5 * * * * root test -x /usr/sbin/koha-rebuild-zebra && koha-rebuild-zebra -q $(koha-list --enabled)</pre>

2. V souboru `/etc/default/koha-common` nastavit 
<pre>USE_INDEXER_DAEMON="no" na "yes"</pre>

3. Pro verzi 3.18.4 a starší: v souboru `/etc/default/koha-common` nastavit 
<pre>ALTERNATE_INDEXER_DAEMON="koha-index"</pre> 
Při upgrade na verzi 3.18.4 a novější nezapoměňte řádek naopak zakomentovat nebo smazat.

4. Restartovat Kohu: 
<pre>service koha-common restart</pre>