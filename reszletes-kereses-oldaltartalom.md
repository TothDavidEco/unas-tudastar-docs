# Részletes keresés oldaltartalom

> **Source:** https://unas.hu/tudastar/design/reszletes-kereses-oldaltartalom  
> **Crawled:** 2025-09-17T08:13:23.158Z

---

Részletes keresés oldaltartalom A részletes keresés oldalon lehet különféle adatokra szűkítve keresést indítani.

A sablonhoz tartozó fájl: content_search_advanced_1.html searchcomplex_form A részletes keresés űrlapját adja vissza egyben.

Ez a lista az Beágyazott elemek > Részletes keresés űrlap sablonját használja.

{{ searchcomplex_form }} custom_content_bottom_disp Csak akkor igaz a feltétel, ha a nincs találat oldal alatti szerkeszthető tartalom nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Tartalom legördülő menünél a Nincs találat oldal alja opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_bottom_disp %} .....

{% endif %} custom_content_bottom A nincs találat oldal alatti szerkeszthető tartalmat adja vissza.

{{ custom_content_bottom }} custom_content_error_disp Csak akkor igaz a feltétel, ha a részletes keresés oldal alatti szerkeszthető tartalom nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Tartalom legördülő menünél a Részletes keresés oldal alja opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_bottom_disp %} .....

{% endif %} custom_content_error A részletes keresés oldal alatti szerkeszthető tartalmat adja vissza.

{{ custom_content_bottom }} fuzzy_suggestion_disp Csak akkor igaz a feltétel, ha van elírási javaslat az oldalon.

{% if fuzzy_suggestion_disp %} .....

{% endif %} fuzzy_suggestions Az elírási javaslatok tömbjét adja vissza.

{% for fuzzy_suggestion in fuzzy_suggestions %} .....

{% endfor %} fuzzy_suggestion.urlencode Az adott elírási javaslatot adja vissza URL-ben felhasználható formában.

{{ fuzzy_suggestion.urlencode }} fuzzy_suggestion.highlighted A keresési mintákat kijelölve adja vissza adott elírási javaslatot.

{{ fuzzy_suggestion.highlighted }} text.fuzzy_suggestion Az elírási javaslatok címét adja vissza.

{{ text.fuzzy_suggestion }} Erre gondolt?

---

*Original source: [https://unas.hu/tudastar/design/reszletes-kereses-oldaltartalom](https://unas.hu/tudastar/design/reszletes-kereses-oldaltartalom)*
