_Níže popsané postupy zpřístupní možnost odesílání SMS Kohou v rámci standarních notifikací. Tzn., že navazují na ostatní související procesy a nastavení._

**Doba potřebná k realizaci: 5 minut**

# Instalace ovladače a nastavení Koha
### Instalace ovladače pro Perl


Pokud máte v systému k dispozici repozitář KohaCZ (=instalovali jste "českou" Kohu), můžete drivery nainstalovat standardní cestou:

`apt-get install libsms-send-cz-neogate-perl`

nebo 

`apt-get install libsms-send-cz-smsmidlet-perl`

nebo 

`apt-get install libsms-send-cz-konzulta-perl`

Jinak využijte CPAN repozitáře, například

`cpan install SMS::Send::CZ::Neogate`

nebo

`cpan install SMS::Send::CZ::Smsmidlet`

nebo

`cpan install SMS::Send::CZ::Konzulta`

V současné době jsou k dispozici ovladače pro tyto české služby:
*  CZ::Neogate (http://www.smsbrana.cz)
*  CZ::Smsmidlet (http://smsmidlet.com)
*  CZ::Konzulta (http://sms-operator.cz)

Dále nastavte Kohu tak, aby využila ovladače k posílání SMS. Je nutné správně vepsat název ovladače (včetně dvojteček) a dále uživatelské jméno a heslo. To vám sdělí poskytovatel služby. 

_Administrace -> Čtenáři -> Základní ->  SMSSendDriver_
![Nastaveni SMS](http://knihovni-system-koha.cz/images/pictures_wiki/sms_driver.png)

Dále vytvořte odpovídající texty u všechy typů oznámení, které chcete posílat jako SMS. Nezapomínejte, že SMS má délku jen 160 znaků.

_Nástroje -> Oznámení a potvrzení_
![Text SMS](http://knihovni-system-koha.cz/images/pictures_wiki/sms_text.png)

# Nastavení na straně služby
### Neogenia
Přihlašte se do služby a klikněte na menu Nastavení účtu

![Nastaveni SMS](http://knihovni-system-koha.cz/images/pictures_wiki/neogenia_setup.png)

_Nastavení účtu -> SMS Connect -> SMS connect přes HTTP_

![Nastaveni SMS](http://knihovni-system-koha.cz/images/pictures_wiki/connect.jpg)

Zvolte pokročilé přihlašování přes HASH a omezte možnost odesílání z vašeho účtu pouze z vaší IP.

### SMSmidlet
Přihlašte se do služby a klikněte na menu Nastavení

![Nastavení](http://knihovni-system-koha.cz/images/pictures_wiki/smsmidlet-nastaveni.png)

_Nastavení -> SMSAGENT -> nastavení IP Vašeho serveru - omezení přístupu_

![Omezení přístupu](http://knihovni-system-koha.cz/images/pictures_wiki/smsmidlet-ip.png)

Omezte možnost odesílání z vašeho účtu pouze z vaší IP.

***
_Pokud máte zájem o vytvoření ovladače pro jinou službu, napište na info@koha.cz._