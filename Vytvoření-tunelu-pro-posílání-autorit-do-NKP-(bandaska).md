_Upozornění: Funkcionalita nutná pro zasílání záznamů zatím není součástí oficiáního balíčku, úprava zatím prochází schvalovacím procesem a testováním. Naše dosavadní testování prokázalo bezproblémovou funkčnost. Pokud chcete tuto funkci používat musíte [použít balíček](https://github.com/open-source-knihovna/KohaCZ/wiki/Jak-vytvo%C5%99it-deb-bal%C3%AD%C4%8Dek-Kohy) vytvořený z repozitáře KohaCZ._

### Prerekvizity

Nainstalujte si na server `screen`, což umožní snadnou správu procesů na pozadí spuštěných z terminálu:

`sudo apt-get install screen`

Vytvořte tunel do bandasky pomocí ssh na portu 8888:

`screen ssh -p 57779 -L 8888:vega.nkp.cz:7777 bandaska@vega.nkp.cz`

Budete požádání o heslo, vyžádejte si jejod podpory firmy Cosmotron, která bandasku spravuje a **zdůrazněte, že potřebujete heslo pro SSH přístup!**

Poté zmáčkněte `CTRL + A` a pak jen `D` .. takto se odpojíte od procesu založeného pomocí `screen` a můžete se v klidu odhlásit ze stroje. 

Tímto máte vytvořený tunel do bandasky na adrese http://localhost:8888/ 

### Nastavení systému
Dále je nutné nastavit adresu serveru pro posílání záznamů. Nastavení naleznete v intranetu Koha s sekci Administrace/Další parametru/Z39.50/SRU servery, volba "Nový Z39.50/ZRU Update Server".

Vyplňte tyto hodnoty:

| Hostitel  | Port | Databáze | Syntaxe  | Kódování | XSLT soubor                    | Neodesílaná pole | Pole pro identifikátor | Pole pro zprávu | Zpráva při vytváření nového záznamu | Zpráva při aktualizaci záznamu |
| --------- | ---- | -------- | -------- | -------- | ------------------------------ | ---------------- | ------------- | --------------- | ----------------------------------- | ------------------------------ |
| 127.0.0.1 | 8888 | nkp_auth | MARC21   | utf8     | /etc/koha/xslt/auth_update.xsl | 942              | 100$7          | 900$a          | J-NAVRH                             | J-OPRAVA                       |

Dále je třeba vyplnit i pole "Id uživatele" a  "Heslo"
