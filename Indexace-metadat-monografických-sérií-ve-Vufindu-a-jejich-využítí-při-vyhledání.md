Řešení odzkoušeno ve VuFind 2.x, 3.x a 4.x.

Nejprve musíte mít v databázi Koha správně vytvořená [metadata monografických sérií.](https://github.com/open-source-knihovna/KohaCZ/wiki/Katalogizace-monografick%C3%A9-s%C3%A9rie)

1. Rozšiřte schema Solr editací souboru [schema.xml](https://gist.githubusercontent.com/xmorave2/cf6dbfcd65cfce215366644343bdd1d7/raw/b617ef8c43eee5eb5f2d25b91cd3d78e26694488/schema.xml)
2. Upravte [marc_local.properties](https://gist.githubusercontent.com/xmorave2/cf6dbfcd65cfce215366644343bdd1d7/raw/b617ef8c43eee5eb5f2d25b91cd3d78e26694488/marc_local.properties)
3. Upravte [SolrMarc.php ](https://gist.githubusercontent.com/xmorave2/cf6dbfcd65cfce215366644343bdd1d7/raw/acb3e23bbd4e382bc8952298788c24de36e8c3f9/SolrMarc.php)
4. Přidejte do překladu [cs.ini](https://gist.githubusercontent.com/xmorave2/cf6dbfcd65cfce215366644343bdd1d7/raw/acb3e23bbd4e382bc8952298788c24de36e8c3f9/cs.ini)
5. Upravte [searchspecs.yaml](https://gist.githubusercontent.com/xmorave2/cf6dbfcd65cfce215366644343bdd1d7/raw/acb3e23bbd4e382bc8952298788c24de36e8c3f9/searchspecs.yaml) a [searches.ini](https://gist.githubusercontent.com/xmorave2/cf6dbfcd65cfce215366644343bdd1d7/raw/b617ef8c43eee5eb5f2d25b91cd3d78e26694488/searches.ini)
6. Vytvořte [link-series787.phtml](https://gist.githubusercontent.com/xmorave2/cf6dbfcd65cfce215366644343bdd1d7/raw/acb3e23bbd4e382bc8952298788c24de36e8c3f9/link-series787.phtml)
7. **Pro Vufind 4.x**: Vytvořte [data-series787.phtml](https://gist.githubusercontent.com/xmorave2/cf6dbfcd65cfce215366644343bdd1d7/raw/9bfc232ca67c4d84ddcb6e07547150ed7920f921/data-series787.phtml)
8. Upravte [core.phtml ](https://gist.githubusercontent.com/xmorave2/cf6dbfcd65cfce215366644343bdd1d7/raw/8b02cb49f2bdbee44287e20ceb139cb8baa9e34d/core.phtml)
9. Upravte šablonu [result-list.phtml](https://gist.githubusercontent.com/xmorave2/cf6dbfcd65cfce215366644343bdd1d7/raw/acb3e23bbd4e382bc8952298788c24de36e8c3f9/result-list.phtml)

Výsledkem jsou následující možnosti:
* možnost hledání podle názvu série s autocomplete
![autocomplete při vyhledávání](https://www.koha.cz/images/wiki/search_autocomplete_series.png)
* možnost řazení podle čísla dílu

![možnost řazení podle čísla dílu](https://www.koha.cz/images/wiki/sort.png)
* příklad zobrazení dílových informací ve výsledku hledání

![příklad zobrazení dílových informací ve výsledku hledání](https://www.koha.cz/images/wiki/search-results.png)
* příklad zobrazení dílových informací ve detailu záznamu

![příklad zobrazení dílových informací ve detailu záznamu](https://www.koha.cz/images/wiki/serie_detail.png)

Popsané řešení tedy umožňuje nejen zobrazovat informaci o sérii, do které titul spadá a číslo dílů, který představuje, ale i sestavovat celé série kliknutím na její název. Usnadní tedy vyřizování požadavků uživatelů jak u "přiznaných", tak u nepravých sérií (nemají označení dílu v pramenech pro popis podle MARC21/RDA). Navíc každná následující díl stačí opatřit metatadaty a je automaticky zařazen do posloupnosti série bez nutnosti editovat záznamy předchozích dílů.