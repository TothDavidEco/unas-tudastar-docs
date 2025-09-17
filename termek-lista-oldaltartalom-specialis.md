# Termék lista oldaltartalom - speciális

> **Source:** https://unas.hu/tudastar/design/termek-lista-specialis-oldaltartalom  
> **Crawled:** 2025-09-17T08:13:39.024Z

---

Termék lista oldaltartalom - speciális A speciális termékek oldal tulajdonképpen egy terméklista oldal kerete, ami speciális kategóriák esetében használatos.

A speciális kategóriák végkategóriának számítanak ilyen tekintetben.

A sablonhoz tartozó fájl: content_product_list_spec_1.html custom_content_top_disp Csak akkor igaz a feltétel, ha az adott speciális kategória feletti szerkeszthető tartalom nem üres.

Ezt a Termékek / Speciális kategóriák kezelése menüpont alatt a Speciális kategória legördülő elemnél az adott speciális kategóriát kiválasztva a Kategória/Termék lista feletti tartalom szekcióban lehet szerkeszteni.

{% if custom_content_top_disp %} .....

{% endif %} custom_content_top Az adott speciális kategória feletti szerkeszthető tartalmat adja vissza.

{{ custom_content_top }} no_product Csak akkor igaz a feltétel, ha nincs termék az adott speciális kategóriában.

{% if no_product %} .....

{% endif %} product_list Az adott speciális kategóriában szereplő termékek listáját adja vissza egyben.

Ez a lista a Termék lista oldal sablont használja.

{{ product_list }} custom_content_bottom_disp Csak akkor igaz a feltétel, ha az adott speciális kategória alatti szerkeszthető tartalom nem üres.

Ezt a Termékek / Speciális kategóriák kezelése menüpont alatt a Speciális kategória legördülő elemnél az adott speciális kategóriát kiválasztva a Kategória/Termék lista alatti tartalom szekcióban lehet szerkeszteni.

{% if custom_content_bottom_disp %} .....

{% endif %} custom_content_bottom Az adott speciális kategória alatti szerkeszthető tartalmat adja vissza.

{{ custom_content_bottom }} text.no_product Üres kategória esetén megjelenő szöveget adja vissza.

{{ text.no_product }} Nincs ilyen termék

---

*Original source: [https://unas.hu/tudastar/design/termek-lista-specialis-oldaltartalom](https://unas.hu/tudastar/design/termek-lista-specialis-oldaltartalom)*
