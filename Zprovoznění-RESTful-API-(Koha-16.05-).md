Vztahuje se k [bugu 17030](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=17030): Make REST api available on packages with plack enabled

### Co to udělá:
- vytvoří připojovací bod /api/v1/app.pl v plack.psgi
- aktivuje ProxyPass a ProxyPassReverse directivy pro Plack
- nastaví rewrite pravidla pro 'hezká' url (např.
  /api/v1/patrons místo /api/v1/app.pl/api/v1/patrons)

### Jak otestovat funkčnost:
- stáhněte následující soubory uložte je do /etc/koha (přepište stávající)
  debian/templates/apache-shared-intranet-plack.conf
  debian/templates/apache-shared-opac-plack.conf
- upravte soubor /etc/koha/sites/nazev_instance/plack.psgi v částech, které se týkají API
- ujistěte se, že Plack je zapnutý pro danou instanci:
  $ sudo koha-plack --enable nazev_instance
  $ sudo koha-plack --restart nazev_instance
  $ sudo service apache2 restart

Zkuste url_vaseho_opacu/api/v1/patrons/cislo_existujiciho_ctenare

Pokud uvidíte odpověď v JSON => ÚSPĚCH!