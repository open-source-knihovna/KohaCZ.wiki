### V souboru /etc/koha/sites/nazev_instance/koha-conf.xml 

`<listen id="publicserver">tcp:@:9998</listen>`



### odkomentujte sekci “publicserver”

`<!-- PUBLICSERVER'S BIBLIOGRAPHIC RECORDS -->`

`<!-- This can be used to set up a public Z39.50/SRU server. -->`

`<server id="publicserver"  listenref="publicserver">`

### pokud nechcete používat pro připojení uživatelské jméno a heslo, zakomentujte

`<!--    <user></user>`

`<password></password>-->`

### v /etc/koha/zebradb/explain-biblios.xml nastavte port, kde poběží Z-server

`<host>localhost</host>`


### v /etc/koha/sites/jmeno_instance/zebra-biblios-dom.cfg zakomentujte sekci heslo

`#passwd: /etc/koha/sites/instance_name/zebra.passwd`


### poté restartujte Zebru

`koha-restart-zebra jmeno_instance`
`<port>9998</port>`

### ve firewallu Debianu povolte port, který jste nastavili výše

`iptables -I INPUT 1 -p tcp --dport 9998 -j ACCEPT`
`iptables-save`


