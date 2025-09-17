# getCart válasz

> **Source:** https://unas.hu/tudastar/design/js-api-cart-response  
> **Crawled:** 2025-09-17T08:15:15.414Z

---

getCart válasz A getCart kérés válaszában az alábbi adatok találhatóak.

sum float A bruttó kosárértéket tartalmazza.

items object A kosárban található tételeket tartalmazza.

items[0-n] object Az adott indexű (sorszámú) tétel.

items[0-n].id integer A termék egyedi azonosítója.

Csak valós termék esetében van értéke.

items[0-n].sku string A termék cikkszáma.

items[0-n].name string A termék neve.

items[0-n].unit string A termék elsődleges mennyiségi egysége.

items[0-n].qty float A tétel mennyisége.

items[0-n].prices object A tételhez tartozó árak.

items[0-n].prices.price float A tételhez tartozó ár.

items[0-n].prices.price_net float A tételhez tartozó nettó ár.

items[0-n].prices.price_gross float A tételhez tartozó bruttó ár.

items[0-n].prices.price_unit float A termékhez tartozó egységár.

items[0-n].prices.price_unit_net float A termékhez tartozó nettó egységár.

items[0-n].prices.price_unit_gross float A termékhez tartozó bruttó egységár.

items[0-n].prices_in_base_currency float A tételhez tartozó árak alap pénznemben.

items[0-n].prices_in_base_currency.price float A tételhez tartozó ár alap pénznemben.

items[0-n].prices_in_base_currency.price_net float A tételhez tartozó nettó ár alap pénznemben.

items[0-n].prices_in_base_currency.price_gross float A tételhez tartozó bruttó ár alap pénznemben.

items[0-n].prices_in_base_currency.price_unit float A termékhez tartozó egységár alap pénznemben.

items[0-n].prices_in_base_currency.price_unit_net float A termékhez tartozó nettó egységár alap pénznemben.

items[0-n].prices_in_base_currency.price_unit_gross float A termékhez tartozó bruttó egységár alap pénznemben.

items[0-n].variants object Termék változatok.

items[0-n].variants[1-3] object A termék egy választható tulajdonsága, változata.

Ebből maximum három lehet egy terméknek.

items[0-n].variants[1-3].name string A változat neve.

items[0-n].variants[1-3].value string A változat értéke.

---

*Original source: [https://unas.hu/tudastar/design/js-api-cart-response](https://unas.hu/tudastar/design/js-api-cart-response)*
