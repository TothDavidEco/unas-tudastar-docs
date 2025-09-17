# Start oldaltartalom

> **Source:** https://unas.hu/tudastar/design/start-oldaltartalom  
> **Crawled:** 2025-09-17T08:13:28.603Z

---

Start oldaltartalom Start oldalba bekerülő elemeket tartalmazza, melyek használata beállítástól függ.

Ilyenek a plusz menü vagy főkategória start oldalként történő beállítása.

Plusz menüt a Tartalom / Plusz menük, Oldalak menüpont alatt a kívánt plusz menüt kiválasztva a Módosít gombra kattintva az Egyéb beállítások lehetőség Legyen a főoldal jelölőnégyzettel lehet beállítani start oldalnak.

A főkategóriát a Beállítások / Alapbeállítások menüpont alatt a Működés lapfül További beállítások szekciójában a A főoldal a kategória oldal legyen kapcsolóval lehet beállítani start oldalnak.

A sablonhoz tartozó fájl: content_start_1.html custom_content_top_disp Csak akkor igaz a feltétel, ha a start oldal feletti szerkeszthető tartalom nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Tartalom legördülő menünél a Start oldal teteje opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_top_disp %} .....

{% endif %} custom_content_top A start oldal feletti szerkeszthető tartalmat adja vissza.

{{ custom_content_top }} custom_content_bottom_disp Csak akkor igaz a feltétel, ha a start oldal alatti szerkeszthető tartalom nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Tartalom legördülő menünél a Start oldal alja opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_bottom_disp %} .....

{% endif %} custom_content_bottom A start oldal alatti szerkeszthető tartalmat adja vissza.

{{ custom_content_bottom }} ref_disp Csak akkor igaz a feltétel, ha az áruházban aktív a főoldali termékajánló és legalább egy termék van is benne, ami megjelenhet.

Ezt a funkciót a Beállítások / Kinézet, Arculat / Ajánlók, TOP termékek menüpont alatt a Főoldali termék ajánló lapfülön a Főoldalon legyen termék ajánló beállítással lehet ki- és bekapcsolni.

{% if ref_disp %} .....

{% endif %} ref_product_list A főoldali termékajánlóban szereplő termékek listáját adja vissza egyben.

A termék lista a Beágyazott elemek > Termék lista ajánló sablon alapján jelenik meg.

{{ ref_product_list }} retargeting_div_home_disp Csak akkor igaz a feltétel, ha a Retargeting külső marketing rendszer be van kapcsolva az áruházban és a beállításainál a Válaszd ki mely oldalakat szeretnéd egyedivé tenni résznél a Kezdőlap be van jelölve.

A funkciót a Marketing / Külső marketing rendszerek menüpont alatt a Retargeting sorában megjelenő Hozzáad gombra kattintva majd a működéséhez szükséges adatokat megadva lehet kezelni.

{% if retargeting_div_home_disp %} .....

{% endif %} retargeting_div_home A Retargeting működéséhez szükséges div tag-et adja vissza.

{{ retargeting_div_home }} layout_config_containers A sablonszerkesztőhöz tartozó objektumot adja vissza, amely a konténereket tartalmazza és azokon belül az összes szükséges adatot a tartalom felépítéséhez.

Ezen tudunk végigiterálni, hogy dinamikusan felépítsük a tartalmat.

{{ layout_config_containers }} layout_config_containers[x] Az adott sorszámú (1-n) konténer adatait adja vissza.

{{ layout_config_containers[x] }} layout_config_containers[x].blocks Az adott sorszámú (1-n) konténer blokkjainak a tömbjét adja vissza.

{{ layout_config_containers[x].blocks }} layout_config_containers[x].breakpoints Az adott sorszámú (1-n) konténer töréspontjainak a tömbjét adja vissza.

{{ layout_config_containers[x].breakpoints }} layout_config_containers[x].breakpoints[default] Az adott sorszámú (1-n) konténer alapértelmezett törésponjának a tömbjét adja vissza.

{{ layout_config_containers[x].[default] }} layout_config_containers[x].breakpoints[default] Az adott sorszámú (1-n) konténer alapértelmezett törésponjának a tömbjét adja vissza.

{{ layout_config_containers[x].[default] }} layout_config_containers[x].breakpoints[default].size Az adott sorszámú (1-n) konténer alapértelmezett töréspontra beállított méretét adja vissza.

{{ layout_config_containers[x].[default].size }} layout_config_containers[x].breakpoints[default].order Az adott sorszámú (1-n) konténer alapértelmezett töréspontra beállított sorrend értékét adja vissza.

{{ layout_config_containers[x].[default].order }} Fontos! A sablonszerkesztő csak VIP csomag-ban elérhető az admin felületen! layout_config_not_placed_blocks Az összes olyan blokkot tartalmazza, amely nincs elhelyezve a sablonszerkesztővel az oldalon.

{{ layout_config_not_placed_blocks }} layout_config_all_placed_blocks Az összes olyan blokkot tartalmazza, amely el van helyezve a sablonszerkesztővel az oldalon {{ layout_config_all_placed_blocks }}

---

*Original source: [https://unas.hu/tudastar/design/start-oldaltartalom](https://unas.hu/tudastar/design/start-oldaltartalom)*
