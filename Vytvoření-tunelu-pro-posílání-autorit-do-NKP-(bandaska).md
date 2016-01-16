### ## Návod pro Debian

Nainstalujte si na server `screen`, což umožní snadnou správu procesů na pozadí spuštěných z terminálu:

`sudo apt-get install screen`

Vytvořte tunel do bandasky pomocí ssh na portu 8888:

`screen ssh -p 57779 -L 8888:vega.nkp.cz:7777 bandaska@vega.nkp.cz`

Budete požádání o heslo, získáte ho od podpory firmy Cosmotron, která bandasku spravuje.

Poté zmáčkněte `CTRL + A` a pak jen `D` .. takto se odpojíte od procesu založeného pomocí `screen` a můžete se v klidu odhlásit ze stroje. 

Tímto máte vytvořený tunel do bandasky na adrese http://localhost:8888/ a můžete jej nadefinovat v intranetu Koha pod "New Z39.50/ZRU Update Server"
