# 404 hiba oldaltartalom

> **Source:** https://unas.hu/tudastar/design/404-hiba-oldaltartalom  
> **Crawled:** 2025-09-17T08:12:22.965Z

---

404 hiba oldaltartalom A 404-es oldal abban az esetben jelenik meg, ha egy olyan linkre kattintott a látogató, amelyen nincs tartalom vagy nem létezik esetleg manuálisan írt be egy olyan URL-t a böngészőben, amelyen nem érhető el tartalom az áruházban (pl.

elgépelés miatt).

A sablonhoz tartozó fájl: content_notfound_1.html custom_content_top_disp Csak akkor igaz a feltétel, ha a 404-es hibaoldal feletti szerkeszthető tartalom nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Válasszon tartalmat legördülő menüben a 404 (oldal nem található) hibaoldal teteje opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_top_disp %} .....

{% endif %} custom_content_top A 404-es hibaoldal feletti szerkeszthető tartalmat adja vissza.

{{ custom_content_top }} custom_content_bottom_disp Csak akkor igaz a feltétel, ha a 404-es hibaoldal alatti szerkeszthető tartalom nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Válasszon tartalmat legördülő menüben a 404 (oldal nem található) hibaoldal alja opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_bottom_disp %} .....

{% endif %} custom_content_bottom A 404-es hibaoldal alatti szerkeszthető tartalmat adja vissza.

{{ custom_content_bottom }} ref_disp Csak akkor igaz a feltétel, ha az áruházban be van kapcsolva a főoldali termékajánló és legalább egy termék van is benne, ami megjelenhet.

Ezt a funkciót a Beállítások / Kinézet, Arculat / Ajánlók, TOP termékek menüpont alatt a Főoldali termék ajánló lapfülön a Főoldalon legyen termék ajánló beállítással tudod ki- és bekapcsolni.

{% if ref_disp %} .....

{% endif %} ref_product_list A főoldali termékajánlóban szereplő termékek listáját adja vissza egyben.

Ez a Beágyazott elemek > Termék lista ajánló sablon szerint jelenik meg.

{{ ref_product_list }} retargeting_div_notfound_disp Csak akkor igaz a feltétel, ha a Retargeting külső marketing rendszer be van kapcsolva az áruházban és a beállításainál a Válaszd ki, mely oldalakat szeretnéd egyedivé tenni résznél az Az oldal nem található (404) be van jelölve.

A funkciót a beállíthatod a Marketing / Külső marketing rendszerek menüpont alatt a Retargeting opciónál megjelenő Hozzáad gombra kattintva, amennyiben megadod a működéséhez szükséges adatokat.

{% if retargeting_div_notfound_disp %} .....

{% endif %} retargeting_div_notfound A Retargeting működéséhez szükséges div tag-et adja vissza.

{{ retargeting_div_notfound }} text.not_found Az oldal nem található szöveget adja vissza.

{{ text.not_found }} Az oldal nem található

---

*Original source: [https://unas.hu/tudastar/design/404-hiba-oldaltartalom](https://unas.hu/tudastar/design/404-hiba-oldaltartalom)*
