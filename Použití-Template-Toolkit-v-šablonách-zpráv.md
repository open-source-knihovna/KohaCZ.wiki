Od verze Koha 16.11. lze využívat [syntaxi Template Toolkit](http://template-toolkit.org/docs/manual/index.html#section_Template_Manual_Syntax). Využítí tohoto nástroje v systému Koha zatím není příliš zdokumentováno, přinášíme tedy příklady, které vám pomohou.

### Přizpůsobení textu e-mailu/SMS podle pohlaví adresáta:

`[% IF borrowers.sex == "M" %]Vážený čtenáři[% ELSE %]Vážená čtenářko[% END %], zasíláme vám seznam vašich dnešních výpůjček.
Vaše knihovna`