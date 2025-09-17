# Termék lista oldaltartalom

> **Source:** https://unas.hu/tudastar/design/termek-lista-oldaltartalom  
> **Crawled:** 2025-09-17T08:13:36.764Z

---

Termék lista oldaltartalom A termékek oldal tulajdonképpen egy terméklista oldal kerete, ami olyan normál kategóriák esetében használatos, amelyek végkategóriák.

A sablonhoz tartozó fájl: content_product_list_1.html custom_content_top_disp Csak akkor igaz a feltétel, ha az adott kategória feletti szerkeszthető tartalom nem üres.

Ezt a Termékek / Kategóriák kezelése menüpont alatt az adott kategória szerkesztésénél a Kategória/Termék lista feletti tartalom szekcióban lehet szerkeszteni.

{% if custom_content_top_disp %} .....

{% endif %} custom_content_top Az adott kategória feletti szerkeszthető tartalmat adja vissza.

{{ custom_content_top }} no_product Csak akkor igaz a feltétel, ha nincs termék az adott kategóriában.

{% if no_product %} .....

{% endif %} product_list Az adott kategóriában szereplő termékek listáját adja vissza egyben.

Ez lista a Termék lista oldal sablont használja.

{{ product_list }} search_complex_disp Csak akkor igaz a feltétel, ha az adott kategória oldala üres, azaz nincs benne egy termék sem.

{% if search_complex_disp %} .....

{% endif %} search_complex A részletes kereső űrlapot adja vissza egyben.

Ez a Részletes keresés űrlap oldal sablonját használja.

{{ search_complex }} custom_content_bottom_disp Csak akkor igaz a feltétel, ha az adott kategória alatti szerkeszthető tartalom nem üres.

Ezt a Termékek / Kategóriák kezelése menüpont alatt az adott kategória szerkesztésénél a Kategória/Termék lista alatti tartalom szekcióban lehet szerkeszteni.

{% if custom_content_bottom_disp %} .....

{% endif %} custom_content_bottom Az adott kategória alatti szerkeszthető tartalmat adja vissza.

{{ custom_content_bottom }} text.no_product Üres kategória esetén megjelenő szöveget adja vissza.

{{ text.no_product }} Nincs ilyen termék text.no_product_in_category Üres kategória esetén megjelenő másik szöveget adja vissza.

{{ text.no_product_in_category }} A kategóriában nincsenek termékek

---

*Original source: [https://unas.hu/tudastar/design/termek-lista-oldaltartalom](https://unas.hu/tudastar/design/termek-lista-oldaltartalom)*
