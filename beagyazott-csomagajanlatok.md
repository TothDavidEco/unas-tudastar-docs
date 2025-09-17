# Beágyazott csomagajánlatok

> **Source:** https://unas.hu/tudastar/design/beagyazott-csomagajanlatok  
> **Crawled:** 2025-09-17T08:14:09.050Z

---

Beágyazott csomagajánlatok A csomagajánlatok funkcióhoz tartozó sablon.

Ebben jelennek meg az egyes csomagajánlatok, amelyek kosárba helyezhetőek, megvásárolhatóak.

A funkciót a Marketing / Csomagajánlat menüpont alatt lehet aktiválni.

A sablonhoz tartozó fájl: embed_package_offers_1.html package_offers A csomagajánlatok tömbjét adja vissza.

{% for package_offer in package_offers %} .....

{% endfor %} package_offer.id Az adott csomagajánlat azonosítóját adja vissza.

{{ package_offer.id }} package_offer.name Az adott csomagajánlat nevét adja vissza.

{{ package_offer.name }} package_offer.original_price_disp Csak akkor igaz a feltétel, ha a csomagajánlat összértéke kisebb, mint a külön-külön lévő termékek értékének összege.

{% if package_offer.original_price_disp %} .....

{% endif %} package_offer.price Az adott csomagajánlat árát adja vissza formázva.

{{ package_offer.price }} package_offer.price_raw Az adott csomagajánlat árát adja adja vissza nyers számértékként.

{{ package_offer.price_raw }} package_offer.original_price Az adott csomagajánlatban szereplő termékek összértékét adja vissza formázva.

{{ package_offer.original_price }} package_offer.original_price_raw Az adott csomagajánlatban szereplő termékek összértékét adja vissza nyers számértékként.

{{ package_offer.original_price_raw }} package_offer.discount_percent Az adott csomagajánlathoz tartozó kedvezmény százalék értékét adja vissza.

{{ package_offer.discount_percent }} package_offer_items_[X] Az [X] azonosítójú csomagajánlathoz tartozó terméklistát adja vissza.

Ez a terméklista egy előre renderelt tartalom, amihez egy másik beágyazott sablon tartozik: embed_package_offer_items_1.html {{ package_offer_items_[package_offer.id] }} text.button_add_to_cart A kosárba gomb feliratát adja vissza.

{{ text.button_add_to_cart }} Kosárba text.package_offer_error_title A csomagajánlat kosárbatételekor felmerülő hibaüzenet címét adja vissza.

{{ text.package_offer_error_title }} Hiba a kosárba tételkor text.package_offer_error_title_sub A csomagajánlat kosárbatételekor felmerülő hibaüzenet leírását adja vissza.

{{ text.package_offer_error_title_sub }} Kérem vegye fel a kapcsolatot az áruház üzemeltetőjével!

---

*Original source: [https://unas.hu/tudastar/design/beagyazott-csomagajanlatok](https://unas.hu/tudastar/design/beagyazott-csomagajanlatok)*
