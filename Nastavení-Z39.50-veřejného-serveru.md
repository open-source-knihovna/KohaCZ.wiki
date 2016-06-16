V souboru /etc/koha/sites/nazev_instance/koha-conf.xml 

`<listen id="publicserver">tcp:@:9998</listen>`



odkomentujte sekci “publicserver”

`<!-- PUBLICSERVER'S BIBLIOGRAPHIC RECORDS -->`

`<!-- This can be used to set up a public Z39.50/SRU server. -->`

`<server id="publicserver"  listenref="publicserver">`

