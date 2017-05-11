_Upozornění: Funkcionalita nutná pro zasílání záznamů zatím není součástí oficiáního balíčku, úprava zatím prochází schvalovacím procesem a testováním. Naše dosavadní testování prokázalo bezproblémovou funkčnost. Pokud chcete tuto funkci používat musíte [použít balíček](https://github.com/open-source-knihovna/KohaCZ/wiki/Jak-vytvo%C5%99it-deb-bal%C3%AD%C4%8Dek-Kohy) vytvořený z repozitáře KohaCZ._

## Prerekvizity
### Nastavení systému
Dále je nutné nastavit adresu serveru pro posílání záznamů. Nastavení naleznete v intranetu Koha s sekci Administrace/Další parametru/Z39.50/SRU servery, volba "Nový Z39.50/ZRU Update Server".

Vyplňte tyto hodnoty:

| Parametr                            | Hodnota                        |
| ----------------------------------- | ------------------------------ |
| Hostitel                            | 127.0.0.1                      |
| Port                                | 8888                           |
| Databáze                            | nkp_auth8                      |
| Id uživatele                        | _uživatelské jméno pro bandasku_ |
| Heslo                               | _heslo pro bandasku_             |
| Syntaxe                             | MARC21                         |
| Kódování                            | utf8                           |
| XSLT soubor                         | /etc/koha/xslt/auth_update.xsl |
| Neodesílaná pole                    | 942                            |
| Pole pro identifikátor              | 100$7                          |
| Pole pro zprávu                     | 900$a                          |
| Zpráva při vytváření nového záznamu | J-NÁVRH                        |
| Zpráva při aktualizaci záznamu      | J-OPRAVA                       |

Uživatelské jméno a heslo k zasílání návrhů a úprav autoritních záznamů získáte v Národní knihovně.

V administraci aktivujte volbu `EnablePushingToAuthorityServer`
![](https://www.koha.cz/images/github/EnablePushingToAuthorityServer.png)
 
### Vytvoření tunelu a připojení
Nainstalujte si na server `screen`, což umožní snadnou správu procesů na pozadí spuštěných z terminálu:

`sudo apt-get install screen`

Vytvořte tunel do bandasky pomocí ssh na portu 8888:

`screen ssh -p 57779 -L 8888:vega.nkp.cz:7777 bandaska@vega.nkp.cz`

Budete požádání o heslo, vyžádejte si jej od podpory firmy Cosmotron, která bandasku spravuje a **zdůrazněte, že potřebujete heslo pro SSH přístup!**

**V okně terminálu se objeví hláška This service is prohibited to je v pořádku.**

Poté stikem `CTRL + A` a následně `D` docílíte odpojení od procesu založeného pomocí `screen` a můžete se v klidu odhlásit ze stroje.

Tímto máte vytvořený tunel do bandasky na adrese http://localhost:8888/ 

### Odeslání záznamu z prostředí systému Koha
Vyhledejte záznam, který chcete upravit a proveďte změny, následně záznam uložte. V detailu máte k dispozici tlačítko pro odeslání záznamu do AUT.
![Talčítko pro poslání změny](https://www.koha.cz/images/github/z39update.png)

