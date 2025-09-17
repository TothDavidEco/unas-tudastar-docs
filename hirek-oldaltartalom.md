# Hírek oldaltartalom

> **Source:** https://unas.hu/tudastar/design/hirek-oldaltartalom  
> **Crawled:** 2025-09-17T08:12:41.417Z

---

Hírek oldaltartalom A hírek oldalon kerülnek összesítésre az áruházban létrehozott hírek.

A hírek box-szal ellentétben, itt az összes hír megjelenik.

A sablonhoz tartozó fájl: content_news_1.html Fontos! A hírek oldal működés szempontjából kétféle lehet.

Az egyik funkciója a hírek összesítése, listaszerű megjelenítése.

A másik pedig egy konkrét hír megjelenítése, amelyet ugyanez a sablon szolgál ki, melyhez az URL-ben használhatsz GET paramétert, például news=33190.

news_list_disp Csak akkor igaz a feltétel, ha legalább egy hírt létrehoztál az áruházban.

{% if news_list_disp %} .....

{% endif %} paging_disp Csak akkor igaz a feltétel, ha több hír van, mint amennyi egy oldalon megjelenhet.

{% if paging_disp %} .....

{% endif %} paging_content A lapozás részt adja vissza, amelynek külön sablonja van.

{{ paging_content }} news A hírek tömbjét adja vissza.

{% for news_item in news %} .....

{% endfor %} news_item.date Az adott hírhez tartozó dátumot adja vissza.

{{ news_item.date }} news_item.time_disp Csak akkor igaz a feltétel, ha az adott hírhez be van állítva óra és perc.

Ezt a Marketing / Hírek, Naptár menüpont alatt az adott hír szerkesztésénél a Hír időpontja opciónál lehet vezérelni a Óra és perc nem szükséges jelölőnégyzet segítségével.

{% if news_item.time_disp %} .....

{% endif %} news_item.time Az adott hírhez megadott időpontot adja vissza.

{{ news_item.time }} news_item.title Az adott hírhez megadott címet adja vissza.

{{ news_item.title }} news_item.url Az adott hír oldalára mutató link URL-t adja vissza.

{{ news_item.url }} news_item.img_exists Csak akkor igaz a feltétel, ha az adott hírnek létezik bevezető képe.

{% if news_item.img_exists %} .....

{% endif %} news_item.img_url Az adott hírhez tartozó bevezető kép forrás URL-t adja vissza.

{{ news_item.img_url }} Fontos! A news_item__ előtagú mezők a konkrét hír oldalra vonatkoznak, az összesítő hírek oldalon nincsenek értelmezve.

news_item__disp Csak akkor igaz a feltétel, ha egy konkrét hír oldalát tekinti meg aktuálisan.

{% if news_item__disp %} .....

{% endif %} news_item__date A konkrét hírnél megadott dátumot adja vissza.

{{ news_item__date }} news_item__time_disp Csak akkor igaz a feltétel, ha a konkrét hírnél van megadva időpont.

Ezt a Marketing / Hírek, Naptár menüpont alatt az adott hír szerkesztésénél a Hír időpontja opciónál lehet vezérelni a Óra és perc nem szükséges jelölőnégyzet segítségével.

{% if news_item__time_disp %} .....

{% endif %} news_item__time A konkrét hírnél megadott időpontot adja vissza.

{{ news_item__time }} news_item__title A konkrét hírnél megadott címet adja vissza.

{{ news_item__title }} news_item__content A konkrét hírnél megadott tartalmat adja vissza.

{{ news_item__content }} news_item__img_exists Csak akkor igaz a feltétel, ha a konkrét hírnek létezik bevezető képe.

{% if news_item__img_exists %} .....

{% endif %} news_item__img_url A konkrét hírhez megadott bevezető kép forrás URL-t adja vissza.

{{ news_item__img_url }} text.button_back A vissza gomb feliratát adja vissza.

{{ text.button_back }} Vissza text.button_details A részletek gomb feliratát adja vissza.

{{ text.button_details }} Részletek

---

*Original source: [https://unas.hu/tudastar/design/hirek-oldaltartalom](https://unas.hu/tudastar/design/hirek-oldaltartalom)*
