Řešené odzkoušeno ve VuFind 2.x a 3.x.

1. Rozšiřte schema Solr editací souboru [schema.xml](https://gist.githubusercontent.com/xmorave2/cf6dbfcd65cfce215366644343bdd1d7/raw/acb3e23bbd4e382bc8952298788c24de36e8c3f9/schema.xml)
2. Upravte [marc_local.properties](https://gist.githubusercontent.com/xmorave2/cf6dbfcd65cfce215366644343bdd1d7/raw/acb3e23bbd4e382bc8952298788c24de36e8c3f9/marc_local.properties)
3. Upravte [SolrMarc.php ](https://gist.githubusercontent.com/xmorave2/cf6dbfcd65cfce215366644343bdd1d7/raw/acb3e23bbd4e382bc8952298788c24de36e8c3f9/SolrMarc.php)
4. Upravte [core.phtml ](https://gist.githubusercontent.com/xmorave2/cf6dbfcd65cfce215366644343bdd1d7/raw/acb3e23bbd4e382bc8952298788c24de36e8c3f9/core.phtml)
5. Přidejte do překladu [cs.ini](https://gist.githubusercontent.com/xmorave2/cf6dbfcd65cfce215366644343bdd1d7/raw/acb3e23bbd4e382bc8952298788c24de36e8c3f9/cs.ini)
6. Upravte šablonu [result-list.phtml](https://gist.githubusercontent.com/xmorave2/cf6dbfcd65cfce215366644343bdd1d7/raw/acb3e23bbd4e382bc8952298788c24de36e8c3f9/result-list.phtml)
7. Upravte [searchspecs.yaml](https://gist.githubusercontent.com/xmorave2/cf6dbfcd65cfce215366644343bdd1d7/raw/acb3e23bbd4e382bc8952298788c24de36e8c3f9/searchspecs.yaml) a [searches.ini](https://gist.githubusercontent.com/xmorave2/cf6dbfcd65cfce215366644343bdd1d7/raw/acb3e23bbd4e382bc8952298788c24de36e8c3f9/searches.ini)
8. Vytvořte [link-series787.phtml](https://gist.githubusercontent.com/xmorave2/cf6dbfcd65cfce215366644343bdd1d7/raw/acb3e23bbd4e382bc8952298788c24de36e8c3f9/link-series787.phtml)

Výsledkem jsou následující možnosti:
* možnost hledání podle názvu série s autocomplete
![autocomplete při vyhledávání](https://www.koha.cz/images/wiki/search_autocomplete_series.png)
* možnost řazení podle čísla dílu

![možnost řazení podle čísla dílu](https://www.koha.cz/images/wiki/sort.png)
* příklad zobrazení dílových informací ve výsledku hledání

![příklad zobrazení dílových informací ve výsledku hledání](https://www.koha.cz/images/wiki/search-results.png)
* příklad zobrazení dílových informací ve detailu záznamu

![příklad zobrazení dílových informací ve detailu záznamu](https://www.koha.cz/images/wiki/serie_detail.png)