**FIXME !!**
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