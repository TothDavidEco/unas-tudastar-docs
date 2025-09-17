# Beágyazott lapozás

> **Source:** https://unas.hu/tudastar/design/beagyazott-lapozas  
> **Crawled:** 2025-09-17T08:14:22.703Z

---

Beágyazott lapozás A lapozás oldal az adott oldalhoz tartozó lapozás funkciót adja vissza.

Ez tulajdonképpen nem egy teljes értékű oldal, hiszen csak egy részként jelenik meg az áruház vásárlói felületén.

A sablonhoz tartozó fájl: embed_paging_1.html Fontos! Az asztali és mobilos lapozáshoz külön szekció tartozik, mert a különböző nézetek esetén nem ugyanannyi oldalszám fér el a rendelkezésre álló képernyőszélesség mellett.

paging_disp Csak akkor igaz a feltétel, ha legalább egynél több oldalra férnek ki a tényleges oldal elemei, azaz lapozás szükséges.

{% if paging_disp %} .....

{% endif %} page_first Csak akkor igaz a feltétel, ha a látogató az első oldalon áll aktuálisan.

{% if page_first %} .....

{% endif %} page_direct_js_call A lapozáshoz használható direkt JS hívást adja vissza, benne az oldalszámhoz tartozó [page_selected] helyörzővel.

{{ page_direct_js_call }} page_direct_url A lapozáshoz használható direkt URL-t adja vissza, benne az oldalszámhoz tartozó [page_selected] helyörzővel.

{{ page_direct_url }} page_prev_url Az előző oldalra mutató link URL-t adja vissza.

{{ page_prev_url }} page_first_url Az első oldalra mutató link URL-t adja vissza.

{{ page_first_url }} page_last Csak akkor igaz a feltétel, ha a látogató az utolsó oldalon áll aktuálisan.

{% if page_last %} .....

{% endif %} page_last_url Az utolsó oldalra mutató link URL-t adja vissza.

{{ page_last_url }} page_next_url A következő oldalra mutató link URL-t adja vissza.

{{ page_next_url }} page_last_num Az utolsó oldal sorszámát adja vissza.

{{ page_last_num }} pages Az oldalak tömbjét adja vissza asztali nézethez.

{% for page in pages %} .....

{% endfor %} page.num Az adott oldal sorszámát adja vissza.

{{ page.num }} page.url Az adott oldalra mutató URL-t adja vissza.

{{ page.url }} page.actual Csak akkor igaz a feltétel, ha az adott oldal az aktuális oldal.

{% if page.actual %} .....

{% endif %} Fontos! Az ajax előtagú mezők csak a kategóriák alatt megjelenő terméklisták esetében működik a kategória oldalon.

ajax_page_prev_disp Csak akkor igaz a feltétel, ha a lapozás ajaxos.

{% if ajax_page_prev_disp %} .....

{% endif %} ajax_page_prev_onclick Az ajaxos visszaléptetéshez használt gomb onclick attribútum értékét adja vissza.

{{ ajax_page_prev_onclick }} ajax_page_next_disp Csak akkor igaz a feltétel, ha a lapozás ajaxos.

{% if ajax_page_next_disp %} .....

{% endif %} ajax_page_next_onclick Az ajaxos továbbléptetéshez használt gomb onclick attribútum értékét adja vissza.

{{ ajax_page_next_onclick }} ajax_first_page_forced Csak akkor igaz a feltétel, ha a lapozás ajaxos.

{% if ajax_first_page_forced %} .....

{% endif %} ajax_first_onclick Az ajaxos első oldalra léptetéshez használt gomb onclick attribútum értékét adja vissza.

{{ ajax_first_onclick }} ajax_last_page_forced Csak akkor igaz a feltétel, ha a lapozás ajaxos.

{% if ajax_last_page_forced %} .....

{% endif %} ajax_last_onclick Az ajaxos utolsó oldalra léptetéshez használt gomb onclick attribútum értékét adja vissza.

{{ ajax_last_onclick }} mobile_pages A oldalak tömbjét adja vissza a mobil nézethez.

{% for mobile_page in mobile_pages %} .....

{% endfor %} mobile_page.num Az adott oldal sorszámát adja vissza.

{{ mobile_page.num }} mobile_page.url Az adott oldalra mutató URL-t adja vissza.

{{ mobile_page.url }} mobile_page.actual Csak akkor igaz a feltétel, ha az adott oldal az aktuális oldal.

{% if mobile_page.actual %} .....

{% endif %} text.pagination A lapozás feliratot adja vissza.

{{ text.pagination }} lapozás

---

*Original source: [https://unas.hu/tudastar/design/beagyazott-lapozas](https://unas.hu/tudastar/design/beagyazott-lapozas)*
