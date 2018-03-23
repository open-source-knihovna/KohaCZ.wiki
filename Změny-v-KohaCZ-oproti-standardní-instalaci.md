Na této stránce je seznam všech aktuálních změn v kódu, které jsme provedli oproti oficiální verzi Koha. Naším cílem je, aby těchto změn bylo co nejméně. Postupně se snažíme o jejich implementaci do komunitní distribuce systému. Kód pak prochází připomínkováním od dalších vývojářů a nakonec je i testován na kvalitu (QA). 
Tento proces vždy trvá nějaký čas, proto naše změny držíme ve vlastním repozitáři, aby bylo možné je využívat i v mezidobí, než se dostanou do oficiální verze kódu.

|Popis změny|Bug v Bugzilla|Commit|Stav|
|-----|---|------|----|
|Kontrola, že již měl čtenář dokument vypůjčený|[6906](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=6906)|[fb3731](https://github.com/open-source-knihovna/KohaCZ/commit/fb373168d6048d0b668ac269509faa60baa84d25)|Pushed to Master for 16.11, potřeba rozšířit o datum posledního půjčení a zpracovávání periodik
|Sjednocení vkládání informací o platbách do statistik|Závisí na [14826](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=14826)|[c661282](https://github.com/open-source-knihovna/KohaCZ/commit/c6612825e9d19bef0f15fa4d22b6dac8c2890dec)|Pushed to Master for 17.11|
|Režim počítání prodloužení registrace podle toho, zda ještě platí nebo ne|[17443](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=17443)|[b808be](https://github.com/open-source-knihovna/KohaCZ/commit/b808be4a34874b5d9fa531b1737147d6f49764a4)|Pushed to Master for 16.11, Pushed to Stable for 16.05.06|
|Možnost prominout zbývající část poplatku při placení|[11210](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=11210)|[a059951](https://github.com/open-source-knihovna/KohaCZ/commit/a059951fe79a78574078e58c436b6ec3ddb7d441)|Pushed to Master for 18.05, Pushed to Stable for 17.11.02 and 17.05.08|
|Možnost csv profilů při exportu z akvizice|[8612](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=8612)||Pushed to master for 17.11|
|Zobrazovat národní id autority v hledání autorit|Nejlepší by bylo toto: [11083](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=11083)|[021f15e](https://github.com/open-source-knihovna/KohaCZ/commit/021f15e20639d79aa08da8d634670e970032c9ad)|podpole $7 je CZ specialita, změna pravděpodobně nemá šanci projít QA|
|Zobrazovat pole 678 v hledání autorit|Nejlepší by bylo toto: [11083](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=11083)|[aad4ab4](https://github.com/open-source-knihovna/KohaCZ/commit/aad4ab4496e7d2d8bd224150ee5711136185c3de)|podpole $7 je CZ specialita, změna pravděpodobně nemá šanci projít QA|
|Podpůrné služby pro NCIP|[13930](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=13930)|[76f0fe5](https://github.com/open-source-knihovna/KohaCZ/commit/76f0fe53a2cef9d03667e8ac1d093a6130fd6332)|RESOLVED WONTFIX - NCIP bude založen na novém RESTful API|
|Odpisy s úbytkovým číslem|[14594](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=14594)|[76f0e53](https://github.com/open-source-knihovna/KohaCZ/commit/76f0fe53a2cef9d03667e8ac1d093a6130fd6332)|NEW|
|Možnost exportovat podle času změny, nejen podle data|[17444](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=17444)|[c147af3](https://github.com/open-source-knihovna/KohaCZ/commit/c147af321cf8f363a32fc79a9cef6ccbfba45293)|Pushed to Master for 16.11, Pushed to Stable for 16.05.05|
|Aktualizace národních autorit||[c5793c2](https://github.com/open-source-knihovna/KohaCZ/commit/c5793c2a0538263a4e7b20cb3729d7f1e7ad4780)||
|Chronologický termín v autoritách a indexace podpole $7||[6cb2365](https://github.com/open-source-knihovna/KohaCZ/commit/6cb2365a22cd502c302ba9ede15e1fa961525174#diff-9b7e7cbaca8caa824cfec3a469ab0f3aR72)||
|České řazení v Zebře|[16952](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=16952)|[c1f7597](https://github.com/open-source-knihovna/KohaCZ/commit/c1f7597673994ef665fde48e8915a348dc760f7f)|Pushed to Master for 16.11, Pushed to Stable for 16.05.06|
|Skript pro přenos dat do VuFindu|||Je lepší využít OAI-PMH (viz bug 15108 - Pushed to Master for 17.05)|
|XSL šablony pro export do Souborného katalogu a CPK||||

Souhrný commit více funkcí: https://github.com/open-source-knihovna/KohaCZ/commit/d911f43b13852cb284b69970586e81b53490cea1#diff-872338d59fbc99346a7a0be5e25694ed

Stav: říjen 2017