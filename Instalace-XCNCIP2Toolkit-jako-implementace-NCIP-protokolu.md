Poznámka: níže opsaný postup funguje v systému Debian, ale s mírnými rozdíly bude funkční v dalších distribucích linuxu.

V podstatě máte dvě jednoduché možnosti rychlé instalace:
1. Za pomocí virtualizovaného prostředí Docker a připraveného buildu
2. Za pomocí BASH skriptu přímo do OS, ve kterém skript spustíte

## Instalace ve virtualizovaném Docker prostředí
1. nainstalujte si Docker [návod](https://docs.docker.com/installation/#installation)
2. stáhněte si obsah [obsah tohoto adresáře](https://github.com/eXtensibleCatalog/xcncip2toolkit/tree/master/dockerfile) na stroj, kde chcete NCIP provozovat (to lze snadno provést pomocí příkazu `git pull https://github.com/eXtensibleCatalog/xcncip2toolkit.git`, čímz stáhnete celý projekt a pak stačí vejít do dockerfile adresáře)
3. spusťte Docker instalaci příkazem `./install-koha.sh` a vyplňte pole, na která se Vás instalace zeptá
4. jakmile nespatříte žádný ERROR, pak spusťte Docker kontejner příkazem `./start.sh` (zastavit lze `./stop.sh`)
5. rozhraní XCNCIP2Toolkit běží na http://localhost:8080/koha-web/

## "Ruční" instalace bez Dockeru, prerekvizity

1. Stáhnout a nainstalovat závislosti `apt-get install git maven openjdk-7-jdk tomcat8`
2. Naklonovat xcncip2toolkit z Gitu do adresáře /opt 
* `cd /opt`
* `git clone https://github.com/eXtensibleCatalog/xcncip2toolkit.git`
3. Vytvořit v Koha uživatele, přes kterého bude NCIP provádět transakce
**TODO**
<pre>
Typ čtenáře: API bots (BOT)
Práva uživatele: cataloque
Login a heslo
</pre>

## Samotná instalace XCNCIP2Toolkit
1. Kompilace jádra xcncip2toolkit
`cd /opt/xcncip2toolkit/core/trunk`

Tento příkaz stáhne závislosti a skončí chybou: (to je očekávané chování)
`mvn install`

Tento příkaz už chybou neskončí:
`mvn install -Dmaven.test.skip`

2. Nastavení Koha connectoru pro xcncip2toolkit
`cd /opt/xcncip2toolkit/connectors/koha/3.xx/trunk/web/src/main/resources/`
`cp toolkit.properties.example toolkit.properties`

Nastavte takto: 
**TODO**

Kde vzít kódy jednotlivých oddělení ve vaší instalaci?
`https://VASE_URL(:port)/cgi-bin/koha/admin/branches.pl`

Texty musí být v Unicode, takže je nutné provést konverzi příkazem:

`native2ascii toolkit.properties > toolkit.properties.temp`
`mv toolkit.properties.temp toolkit.properties`

3. Kompilace Koha connectoru pro xcncip2toolkit po úspěšné konfiguraci:
 `cd /opt/xcncip2toolkit/connectors/koha/3.xx/trunk/`

Tento příkaz nesmí skončit chybou:
`mvn install -Dmaven.test.skip`

4. Symlink waru do Tomcatu
`ln -s /opt/xcncip2toolkit/connectors/koha/3.xx/trunk/web/target/koha-web-0.0.1-SNAPSHOT.war /var/lib/tomcat8/webapps/koha-web.war`

5. Certifikát 
**TODO**

6. Nastavení portu, pro otestování si nastavte port, na kterém chcete vyzkoušet funkčnost NCIPu (pokud Vám stačí 8080, tak můžete tento krok přeskočit). Tento příklad nastaví port na 9080 (defaultně je 8080).
`sed -i "s_8080_9080_g" /opt/apache-tomcat/conf/server.xml`

7. Spustíme Tomcat
`tomcat-start`

8. Zkontrolujeme funkčnost Tomcatu

  ip a port, který jste zadali např. 9.9.9.9:8090

9. Zkontrolujeme, že NCIP funguje

  ip_vaseho_serveru:port_ktery_jste_zvolili_v_nastaveni_Tomcatu/koha-web/
  např. 9.9.9.9:8090/koha-web/ 

10. Měla by se zobrazit stránka Responderu a můžeme otestovat jeho odpovědi na několika požadavcích

  TODO

13. Nechte si v MZK podepsat SSL certifikát pro šifrované spojení. V případě, že se na vytvoření vlastního certifikátu necítíte, je možné požádat MZK o jeho vystavení, podepsání a zaslání. 

  Napište na kozlovsky@mzk.cz

Pokud vás zajímá proces tvorby certifikátu můžete se podívat zde:

  http://stackoverflow.com/questions/21297139/how-do-you-sign-certificate-signing-request-with-your-certification-authority#answers

14. Jděte do /etc/ssl a vytvořte
<pre>
  HOME            = .
  RANDFILE        = $ENV::HOME/.rnd
  [ req ]
  default_bits        = 2048
  default_keyfile     = /etc/ssl/private/serverkey.pem
  distinguished_name  = server_distinguished_name
  req_extensions      = server_req_extensions
  string_mask         = utf8only
 [ server_distinguished_name ]
  countryName         = Country Name (2 letter code)
  countryName_default     = US
  stateOrProvinceName     = State or Province Name (full name)
  stateOrProvinceName_default = MD
  localityName            = Locality Name (eg, city)
  localityName_default        = Baltimore
  organizationName         = Organization Name (eg, company)
  organizationName_default    = Test CA, Limited
  commonName          = Common Name (e.g. server FQDN or YOUR name)
  commonName_default      = ZDE_JE_TŘEBA_UVÉST_IP_ADRESU_STROJE!!
  emailAddress            = Email Address
  emailAddress_default        = test@example.com
  [ server_req_extensions ]
  subjectKeyIdentifier        = hash
  basicConstraints        = CA:FALSE
</pre>
15. Spusťte  

  sudo openssl req -config /etc/ssl/private/openssl-server.cnf -nodes -newkey rsa:2048 -sha256 -out /etc/ssl/servercert.csr -outform PEM

Vytvoří se dva soubory:
/etc/ssl/servercert.csr 
/etc/ssl/private/serverkey.pe

16. Z důvodu bezpečnosti omezte práva u privátního klíče

  chmod go-r /etc/ssl/private/serverkey.pem

15. Soubor servercert.csr odešlete na ncip@mzk.cz k podpisu. Podepsaný veřejný klíč servercert.pem, který se vám vrátí uložte na server do složky, kterou vytvoříte:
  
  mkdir /opt/apache-tomcat/cert

**16. Konfigurace**
* `wget -O /opt/apache-tomcat/conf/server.xml http://files.jkozlovsky.cz/server.xml`

**17. Instalace APK**
* `sudo apt-get install libssl-dev libapr1-dev`
* `export TOMCAT_HOME='/opt/apache-tomcat`
* `cd $TOMCAT_HOME`
* `cd $TOMCAT_HOME/bin`
* `tar -xf tomcat-native.tar.gz`
* `cd tomcat-native-1.1.33-src/jni/native/`
* `./configure --with-apr=`which apr-1-config` --with-ssl=yes --prefix=$TOMCAT_HOME --with-java-home=/usr/lib/jvm/java-7-openjdk-amd64`
* `make`
* `make install`
* `cd $TOMCAT_HOME/bin`
* `sed -i 's*PRG="\"*PRG="\"\nJAVA_OPTS="\$JAVA_OPTS -Djava.library.path=/opt/apache-tomcat/lib"*g' catalina.sh`

**18. Restartujte Tomcat**
* `tomcat-stop`
* `tomcat-start`

**19. Správné nastavení tomcatu**

Ověřte navštívením https://IP_STROJE_KDE_JE_TOMCAT:8443/ - mělo by se Vám zobrazit hláška o tom, že použitý certifikát není důvěryhodný.

**20. Zabezpečte NCIP firewallem**
Příklad Základního nastavení iptables [ke stažení](https://gist.github.com/black23/4334e72cace83150fcb2)

V případě nejasností při instalaci nebo dotazů kontaktujte vývojový tým:

* Michal Denár: michal.denar@ceska-trebova.cz
* Jiří Kozlovský: kozlovsky@mzk.cz

Diskutovat můžete také on-line na našem Gitteru

[![Join the chat at https://gitter.im/open.source.knihovna/KohaCZ](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/open-source-knihovna/KohaCZ?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)