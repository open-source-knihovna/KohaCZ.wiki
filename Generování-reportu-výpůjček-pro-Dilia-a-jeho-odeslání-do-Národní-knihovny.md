Vybrané knihovny generují report o počtech výpůjček pro kolektivního [správce Dilia](http://www.dilia.cz/index.php/component/k2/item/8493-pujcovani-vydanych-del-v-knihovnach), který se následně odesílá ne server Národní knihovny.

1. stáhněte si skript [report_dilia.sh](https://gist.github.com/black23/c1610aebe8df9fd84f9d9b5885db6446)
2. upravte alespoň parametr ```INSTANCE``` (název instance vaší instalace Koha) a ```SIGLA``` (označení knihovny)
3. případně upravte ještě ```USERNAME``` a ```PASSWORD``` (přihlašovací údaje k ftp.nkp.cz)
4. nahrajte skript na server s Kohou
5. zařaďte skript do CRONu, aby se automaticky spouštěl, např. pro posílání 3.1., 3.4., 3.7. a 3.10.:
```
* * 3 1,4,7,10 * root /root/report_dilia.sh
```
6. vše následně bude probíhat automaticky