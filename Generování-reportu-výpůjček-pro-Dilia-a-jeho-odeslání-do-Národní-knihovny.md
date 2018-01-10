Vybrané knihovny generují report o počtech výpůjček, který se následně odesílá ne server Národní knihovny.


1. stáhněte si skript [report_dilia.sh](https://gist.github.com/black23/c1610aebe8df9fd84f9d9b5885db6446)
2. upravte řádek 3 název instance vaší instalace Koha
3. zadejte uživatelské jméno a heslo pro vstup na FTP server na posledním řádku (dodá NK)
4. nauhrajte jej na server s Kohou
5. zařaďte skript do CRONu, aby se automaticky spouštěl
6. vše následně bude probíhat automaticky