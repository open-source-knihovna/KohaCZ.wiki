# Instalace
Poznámka: níže opsaný postup funguje v systému Debian, ale s mírnými rozdíly bude funkční v dalších distribucích linuxu.

## Prerekvizity

1. Stáhnout a nainstalovat závislosti

  `sudo apt-get install git maven openjdk-7-jdk tomcat8`

2. Naklonovat xcncip2toolkit z Gitu do adresáře /opt

  `cd /opt`

  `git clone https://github.com/eXtensibleCatalog/xcncip2toolkit.git`

3. Vytvořit v Koha uživatele, přes,kterého bude NCIP provádět transakce
### TODO
  Typ čtenáře: API bots (BOT)
  Práva: cataloque
  Login a heslo

## Samotná instalace NCIP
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
### TODO

Kde vzít kódy jednotlivých oddělení ve vaší instalaci?

  `https://VASE_URL/cgi-bin/koha/admin/branches.pl`

Texty musí být v Unicode, takže je nutné provést konverzi příkazem:

  `native2ascii toolkit.properties > toolkit.properties.temp`

  `mv toolkit.properties.temp toolkit.properties`

3. Kompilace Koha connectoru pro xcncip2toolkit po úspěšné konfiguraci:
 
  `cd /opt/xcncip2toolkit/connectors/koha/3.xx/trunk/`

Tento příkaz nesmí skončit chybou:

  `mvn install -Dmaven.test.skip`

4. Symlink waru do Tomcatu

  ln -s /opt/xcncip2toolkit/connectors/koha/3.xx/trunk/web/target/koha-web-0.0.1-SNAPSHOT.war /var/lib/tomcat8/webapps/koha-web.war


5. Doplnění instalace Kohy o potřebné soubory (rozšíření SVC API)

  wget -O /usr/share/koha/intranet/cgi-bin/svc/ncip https://github.com/jirislav/Koha/raw/master/svc/ncip

  mkdir /usr/share/koha/lib/C4/NCIP

  wget -O /usr/share/koha/lib/C4/NCIP/LookupItem.pm https://github.com/jirislav/Koha/raw/master/C4/NCIP/LookupItem.pm

  wget -O /usr/share/koha/lib/C4/NCIP/LookupItemSet.pm https://github.com/jirislav/Koha/raw/master/C4/NCIP/LookupItemSet.pm

  wget -O /usr/share/koha/lib/C4/NCIP/LookupUser.pm https://github.com/jirislav/Koha/raw/master/C4/NCIP/LookupUser.pm

  wget -O /usr/share/koha/lib/C4/NCIP/LookupRequest.pm https://github.com/jirislav/Koha/raw/master/C4/NCIP/LookupRequest.pm

  wget -O /usr/share/koha/lib/C4/NCIP/CancelRequestItem.pm https://github.com/jirislav/Koha/raw/master/C4/NCIP/CancelRequestItem.pm

  wget -O /usr/share/koha/lib/C4/NCIP/RequestItem.pm https://github.com/jirislav/Koha/raw/master/C4/NCIP/RequestItem.pm

  wget -O /usr/share/koha/lib/C4/NCIP/RenewItem.pm https://github.com/jirislav/Koha/raw/master/C4/NCIP/RenewItem.pm

  wget -O /usr/share/koha/lib/C4/NCIP/NcipUtils.pm https://github.com/jirislav/Koha/raw/master/C4/NCIP/NcipUtils.pm

 wget -O /usr/share/koha/lib/C4/Reserves.pm https://github.com/jirislav/Koha/raw/master/C4/Reserves.pm

6. Nastavit práva

  chmod +x /usr/share/koha/intranet/cgi-bin/svc/ncip

7. Certifikát TODO

  
8. Nastavení portu, pro otestování si nastavte port, na kterém chcete vyzkoušet funkčnost NCIPu (pokud Vám stačí 8080, tak můžete tento krok přeskočit)

  # Tento příklad nastaví port na 9080 (defaultně je 8080)
  sed -i "s_8080_9080_g" /opt/apache-tomcat/conf/server.xml

9. Spustíme Tomcat

  tomcat-start

10. Zkontrolujeme funkčnost Tomcatu

  ip a port, který jste zadali např. 9.9.9.9:8090

11. Zkontrolujeme, že NCIP funguje

  ip_vaseho_serveru:port_ktery_jste_zvolili_v_nastaveni_Tomcatu/koha-web/
  např. 9.9.9.9:8090/koha-web/ 

12. Měla by se zobrazit stránka Responderu a můžeme otestovat jeho odpovědi na několika požadavcích

  TODO

13. Nechte si v MZK podepsat SSL certifikát pro šifrované spojení. V případě, že se na vytvoření vlastního certifikátu necítíte, je možné požádat MZK o jeho vystavení, podepsání a zaslání. 

  Napište na kozlovsky@mzk.cz

Pokud vás zajímá proces tvorby certifikátu můžete se podívat zde:

  http://stackoverflow.com/questions/21297139/how-do-you-sign-certificate-signing-request-with-your-certification-authority#answers

14. Jděte do /etc/ssl a vytvořte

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

15. Spusťte  

  sudo openssl req -config /etc/ssl/private/openssl-server.cnf -nodes -newkey rsa:2048 -sha256 -out /etc/ssl/servercert.csr -outform PEM

Vytvoří se dva soubory:
/etc/ssl/servercert.csr 
/etc/ssl/private/serverkey.pe

16. Z důvodu bezpečnosti omezte práva u privátního klíče

  chmod go-r /etc/ssl/private/serverkey.pem

15. Soubor servercert.csr odešlete na ncip@mzk.cz k podpisu. Podepsaný veřejný klíč servercert.pem, který se vám vrátí uložte na server do složky, kterou vytvoříte:
  
  mkdir /opt/apache-tomcat/cert

16. Konfigurace

  
  wget -O /opt/apache-tomcat/conf/server.xml http://files.jkozlovsky.cz/server.xml

17. Instalace APK

  sudo apt-get install libssl-dev libapr1-dev

  export TOMCAT_HOME='/opt/apache-tomcat

  cd $TOMCAT_HOME

  cd $TOMCAT_HOME/bin

  tar -xf tomcat-native.tar.gz

  cd tomcat-native-1.1.33-src/jni/native/

  ./configure --with-apr=`which apr-1-config` --with-ssl=yes --prefix=$TOMCAT_HOME --with-java-home=/usr/lib/jvm/java-7-openjdk-amd64

  make

  sudo make install

  cd $TOMCAT_HOME/bin

  sed -i 's*PRG="\$0"*PRG="\$0"\nJAVA_OPTS="\$JAVA_OPTS -Djava.library.path=/opt/apache-tomcat/lib"*g' catalina.sh

18. Rsatartujte Tomcat

  tomcat-stop

  tomcat-start

19. Správné nastavení tomcatu ověřte navštívením https://IP_STROJE_KDE_JE_TOMCAT:8443/ - mělo by se Vám zobrazit něco jako tento certifikát není důvěryhodný.

20. Zabezpečte NCIP firewallem

Základní nastavení iptables:
[https://gist.github.com/black23/4334e72cace83150fcb2 Příklad ke stažení]

[[Kategorie:Koha]]
