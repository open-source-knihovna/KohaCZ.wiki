
`wget -q -O- http://debian.knihovni-system-koha.cz/kohacz.asc | sudo apt-key add -`

`echo 'deb http://debian.knihovni-system-koha.cz jessie main' | sudo tee /etc/apt/sources.list.d/kohacz.list`

`apt-get update`

`apt-get install koha-common`



