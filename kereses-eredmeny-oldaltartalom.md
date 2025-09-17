# Keresés eredmény oldaltartalom

> **Source:** https://unas.hu/tudastar/design/kereses-eredmeny-oldaltartalom  
> **Crawled:** 2025-09-17T08:12:50.656Z

---

Keresés eredmény oldaltartalom A keresési eredmény oldal lehet egy terméklista vagy egy hibaüzenet ami jelzi, hogy mi volt a probléma a kereséssel.

A sablonhoz tartozó fájl: content_search_result_1.html no_product Csak akkor igaz a feltétel, ha a keresés eredménye üres, mert nincs a feltételeknek megfelelő termék.

{% if no_product %} .....

{% endif %} too_many Csak akkor igaz a feltétel, ha túl sok a találat és így nem jeleníti meg őket a rendszer.

{% if too_many %} .....

{% endif %} too_short Csak akkor igaz a feltétel, ha túl rövid keresési kifejezést adott meg.

{% if too_short %} .....

{% endif %} product_list A keresés eredményét reprezentáló termék listát adja vissza egyben.

A lista a Beágyazott elemek > Termék lista sablonját használja.

{{ product_list }} complex_disp Csak akkor igaz a feltétel, ha komplex keresés oldalról indított keresés eredményeként jutott az oldalra.

{% if complex_disp %} .....

{% endif %} complex_url A komplex keresés oldalra visszamutató link URL-t adja vissza.

{{ complex_url }} retargeting_div_search_disp Csak akkor igaz a feltétel, ha a Retargeting külső marketing rendszer be van kapcsolva az áruházban és a beállításainál a Válaszd ki mely oldalakat szeretnéd egyedivé tenni résznél a Keresés oldalak be van jelölve.

A funkciót a Marketing / Külső marketing rendszerek menüpont alatt a Retargeting opciónál megjelenő Hozzáad gombra kattintva, majd a működéséhez szükséges adatokat megadva lehet kezelni.

{% if retargeting_div_search_disp %} .....

{% endif %} retargeting_div_search A Retargeting működéséhez szükséges div tag-et adja vissza.

{{ retargeting_div_search }} fuzzy_suggestion_disp Csak akkor igaz a feltétel, ha van elírási javaslat az oldalon.

{% if fuzzy_suggestion_disp %} .....

{% endif %} query_suggestion_disp Csak akkor igaz a feltétel, ha van keresési javaslat az oldalon.

{% if query_suggestion_disp %} .....

{% endif %} fuzzy_suggestions Az elírási javaslatok tömbjét adja vissza.

{% for fuzzy_suggestion in fuzzy_suggestions %} .....

{% endfor %} fuzzy_suggestion.urlencode Az adott elírási javaslatot adja vissza URL-ben felhasználható formában.

{{ fuzzy_suggestion.urlencode }} fuzzy_suggestion.highlighted A keresési mintákat kijelölve adja vissza adott elírási javaslatot.

{{ fuzzy_suggestion.highlighted }} query_suggestions A keresési javaslatok tömbjét adja vissza.

{% for query_suggestion in query_suggestions %} .....

{% endfor %} query_suggestion.urlencoded Az adott keresési javaslatot adja vissza URL-ben felhasználható formában.

{{ query_suggestion.urlencoded }} query_suggestion.highlighted A keresési mintákat kijelölve adja vissza adott keresési javaslatot.

{{ query_suggestion.highlighted }} text.query_suggestion A keresési javaslatok címét adja vissza.

{{ text.query_suggestion }} Keresési javaslat: text.fuzzy_suggestion Az elírási javaslatok címét adja vissza.

{{ text.fuzzy_suggestion }} Erre gondolt? text.search_no_product A nincs találat üzenetét adja vissza.

{{ text.search_no_product }} Nincs a Feltételnek megfelelő Termék! text.too_many_search_result A túl sok találat üzenetét adja vissza.

{{ text.too_many_search_result }} Túl sok találat! Kérem szűkítse a keresés feltételeit! text.too_short_search_word A túl rövid kifejezés üzenetét adja vissza.

{{ text.too_short_search_word }} Túl rövid kereső kifejezést adott meg! text.button_new_search Az új keresés indítása gomb feliratát adja vissza.

{{ text.button_new_search }} Új keresés indítása

---

*Original source: [https://unas.hu/tudastar/design/kereses-eredmeny-oldaltartalom](https://unas.hu/tudastar/design/kereses-eredmeny-oldaltartalom)*
