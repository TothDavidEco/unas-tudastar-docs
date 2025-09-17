# Kosár oldaltartalom

> **Source:** https://unas.hu/tudastar/design/kosar-oldaltartalom  
> **Crawled:** 2025-09-17T08:12:52.993Z

---

Kosár oldaltartalom A kosár oldalon lehet megtekinteni az eddig összeválogatott termékeinket a legnagyobb részletességgel.

Ez a megrendelés folyamat első lépcsője, azonban a tényleges megrendelés folyamatának nem képezi a részét a folyamatjelzőben.

A sablonhoz tartozó fájl: content_cart_1.html custom_content_top_disp Csak akkor igaz a feltétel, ha a kosár oldal feletti szerkeszthető tartalom nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Válasszon tartalmat legördülő menünél a Kosár oldal teteje opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_top_disp %} .....

{% endif %} custom_content_top A kosár oldal feletti szerkeszthető tartalmat adja vissza.

{{ custom_content_top }} custom_content_bottom_disp Csak akkor igaz a feltétel, ha a kosár oldal alatti szerkeszthető tartalom nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Tartalom legördülő menünél a Kosár oldal alja opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_bottom_disp %} .....

{% endif %} custom_content_bottom A kosár oldal alatti szerkeszthető tartalmat adja vissza.

{{ custom_content_bottom }} start_script A kosár oldal működéséhez szükséges szkriptet adja vissza.

{{ start_script }} form_start A kosár oldal működéséhez szükséges form nyitó tag-et adja vissza.

{{ form_start }} form_end A kosár oldal működéséhez szükséges form lezáró tag-et adja vissza.

{{ form_end }} cart_disp Csak akkor igaz a feltétel, ha a kosárban legalább egy termék van.

{% if cart_disp %} .....

{% endif %} unit_disp Csak akkor igaz a feltétel, ha be van kapcsolva a mennyiségi egység kijelzése.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Termék megjelenések szekciójában lévő Mennyiség egység megjelenítése kapcsolóval lehet ki- és bekapcsolni.

{% if unit_disp %} .....

{% endif %} price_net_disp Csak akkor igaz a feltétel, ha engedélyezve van a nettó ár megjelenítése a megrendelési folyamat során.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Marketing lapfül További beállítások szekciójában lévő A vásárlási folyamatban a NETTÓ árak is megjelenjenek kapcsolóval lehet ki- és bekapcsolni.

{% if price_net_disp %} .....

{% endif %} shipping_free_alert_box_disp Csak akkor igaz a feltétel, ha be van kapcsolva az ingyenes szállítás kalkulátor.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Kosár oldal szekciójában lévő Ingyenes szállítás kalkulátor megjelenjen a kosár alatt kapcsolóval lehet ki- és bekapcsolni.

{% if shipping_free_alert_box_disp %} .....

{% endif %} shipping_not_free_disp Csak akkor igaz a feltétel, ha be van kapcsolva az ingyenes szállítás kalkulátor és még nem érte el az ingyenes szállítási költség határát.

{% if shipping_not_free_disp %} .....

{% endif %} shipping_free_text Az ingyenes szállítás kalkulátor szövegét adja vissza.

{{ shipping_free_text }} discount_value_calc_alert_box_disp Csak akkor igaz a feltétel, ha be van kapcsolva a végösszegkedvezmény kalkulátor kosár oldalon.

Ezt a Marketing / Kedvezmények / Végösszeg kedvezmény menüpont alatt a Beállítások lapfülön a Kosár oldalon kalkulátor megjelenítése végösszeg kedvezmény eléréséhez kapcsolóval lehet ki- és bekapcsolni.

{% if discount_value_calc_alert_box_disp %} .....

{% endif %} discount_value_calc_value A végösszeg kedvezmény kalkulátor szövegét adja vissza.

{{ discount_value_calc_value }} stock_alert_disp Csak akkor igaz a feltétel, ha be van kapcsolva a hosszabb szállítási időre figyelmeztetés funkció.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Működés lapfül Kosár szekciójában lévő Figyelmeztetés hosszabb szállítási időre a kosár oldalon, ha valamely termék nincs raktáron kapcsolóval lehet ki- és bekapcsolni.

{% if stock_alert_disp %} .....

{% endif %} weight_disp Csak akkor igaz a feltétel, ha be van kapcsolva kosár oldalon az összsúly kijelzése.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Kosár oldal szekciójában lévő A kosár oldalon a kosárban levő termékek tömegének kijelzése kapcsolóval lehet ki- és bekapcsolni.

{% if weight_disp %} .....

{% endif %} weight_text A kosárban lévő termékek tömegét összegző szöveget adja vissza.

{{ weight_text }} products A kosárban lévő termékek tömbjét adja vissza.

Itt nem csak tényleges termékekre kell gondolni, termékként szerepelnek az ajándékok, kedvezmények, plusz szolgáltatások is.

Így előfordulhatnak olyan mezők, amelyek csak a valós termékeknél vannak értelmezve, azaz nem jelennek meg minden elemnél.

{% for product in products %} .....

{% endfor %} product.img_exists Csak akkor igaz a feltétel, ha van feltöltve kép a termékhez.

{% if product.img_exists %} .....

{% endif %} product.url Az adott termék részletek oldalára mutató link URL-t adja vissza.

{{ product.url }} product.img_alt Az adott termék képének alt attribútumát adja vissza.

{{ product.img_alt }} product.type Az adott termék típusát adja vissza.

Ez abban az esetben lényeges, ha nem valós termékről van szó, ennek segítségével lehet közöttük különbséget tenni.

{{ product.type }} product.name Az adott termék nevét adja vissza.

{{ product.name }} product.sku Az adott termék cikkszámát adja vissza.

{{ product.sku }} product.img_url Az adott termék kép forrás URL-t adja vissza.

Alapértelmezetten 100x100-as méretben adja vissza a képet, de felülbírálható.

A maximális szélességet a product_img_maxwidth, a maximális magasságot a product_img_maxheight back-end változóval lehet megadni.

{{ backvar(product_img_maxwidth,200) }} {{ backvar(product_img_maxheight,200) }} ...

{{ product.img_url }} product.img_retina_exists Csak akkor igaz a feltétel, ha be van állítva a retina képarányhoz minimum és maximum érték a shop_config.img_retina_min és shop_config.img_retina_max design beállítások segítségével és a beállításokban megadott értékeknek megfelelően lehetőség van a termékhez retina kép legenerálására.

Ilyen esetben az alapértelmezett vagy a sablonban definiált képméret biztosítja az alapját a generált retina kép méretének.

{% if product.img_retina_exists %} .....

{% endif %} product.img_retina_url Az adott termékhez tartozó retina kép forrás URL-t adja vissza.

{{ product.img_retina_url }} product.img_retina_size Az adott termékhez tartozó retina kép méretének arányát adja vissza az alap képhez viszonyítva.

{{ product.img_retina_size }} product.plus_item Csak akkor igaz a feltétel, ha az adott termék nem egy valódi termék, hanem egy plusz szolgáltatás, csomagajánlat, ajándék, kupon vagy kedvezmény.

{% if product.plus_item %} .....

{% endif %} product.is_package_offer_item Csak akkor igaz a feltétel, ha az adott termék egy csomagajánlat részét képezi.

{% if product.is_package_offer_item %} .....

{% endif %} product.no_stock_disp Csak akkor igaz a feltétel, ha az adott termékből nincs elegendő a raktáron.

Ez a Rendelhető termékeknél fontos, ahol akkor is rendelhető a termék, ha nincs belőle elegendő a raktárban.

{% if product.no_stock_disp %} .....

{% endif %} product.variant_[1|2|3]_disp Csak akkor igaz a feltétel, ha az adott terméknél az [1|2|3].

változat értéknél van adat.

{% if product.variant_1_disp %} .....

{% endif %} product.variant_[1|2|3]_title Az adott termék [1|2|3].

változat nevét adja vissza.

{{ product.variant_1_title }} product.variant_[1|2|3]_value Az adott termék [1|2|3].

változat értékét adja vissza.

{{ product.variant_1_value }} product.params_disp Csak akkor igaz a feltétel, ha az adott terméknek vannak olyan paraméterei, amelyek a megrendelési folyamatban engedélyezve vannak.

Ezt a Beállítások / Termék beállítások / Termék paraméterek menüpont alatt az adott paraméter Módosít gombjára kattintva az Itt is megjelenjen beállításnál a Vásárló számára (vásárló profil, megrendelési folyamat) érték bejelölésével lehet módosítani.

{% if product.params_disp %} .....

{% endif %} product.params Az adott termék kosár oldalon megjelenő paramétereinek a tömbjét adja vissza.

{% for param in product.params %} .....

{% endfor %} param.id Az adott paraméter azonosítóját adja vissza.

{{ param.id }} param.title Az adott paraméter nevét adja vissza.

{{ param.title }} param.value Az adott paraméter értékét adja vissza.

{{ param.value }} product.sale_disp Csak akkor igaz a feltétel, ha az adott termék akciós.

{% if product.sale_disp %} .....

{% endif %} product.qty_discount_disp Csak akkor igaz a feltétel, ha az adott termékre vonatkozik mennyiségi kedvezmény.

{% if product.qty_discount_disp %} .....

{% endif %} product.price_net Az adott termék nettó árát adja vissza.

{{ product.price_net }} product.price_gross Az adott termék bruttó árát adja vissza.

{{ product.price_gross }} product.qty Az adott termék mennyiségét adja vissza.

{{ product.qty }} product.cart_input_error_disp Csak akkor igaz a feltétel, ha az adott terméknél probléma volt a megadott mennyiséggel a kosár frissítésénél.

{% if product.cart_input_error_disp %} .....

{% endif %} product.cart_input_data_min Az adott termék minimálisan vásárolható mennyiségét adja vissza.

{{ product.cart_input_data_min }} product.cart_input_data_max Az adott termék maximálisan vásárolható mennyiségét adja vissza.

{{ product.cart_input_data_max }} product.cart_input_data_step Az adott termékhez beállított lépésközt adja vissza.

{{ product.cart_input_data_step }} product.unit Az adott termékhez tartozó mennyiségi egységet adja vissza.

{{ product.unit }} product.total_price Az adott termékhez tartozó teljes árat adja vissza.

Ez beállítástól függően nettó vagy bruttó érték lehet.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Működés lapfül Kosár szekciójában az A kosárban az összesítésnél melyik ár jelenjen meg beállítással lehet módosítani.

{{ product.total_price }} product.total_price_net Az adott termékhez tartozó teljes nettó árat adja vissza.

{{ product.total_price_net }} product.total_price_gross Az adott termékhez tartozó teljes bruttó árat adja vissza.

{{ product.total_price_gross }} product.button_delete_disp Csak akkor igaz a feltétel, ha az adott terméket törölni lehet a kosárból.

{% if product.button_delete_disp %} .....

{% endif %} product.button_delete_onclick_value Az adott termék törlés gombjának onclick attribútum értékét adja vissza.

{{ product.button_delete_onclick_value }} product.point_disp Csak akkor igaz a feltétel, ha az adott termék vásárlása után jár pont a pontgyűjtő számlára.

{% if product.point_disp %} .....

{% endif %} product.point_amount Az adott termék vásárlása után járó pontokat adja vissza.

{{ product.point_amount }} product.point_value Az adott termék vásárlása után járó pontok mennyiségét adja vissza.

{{ product.point_value }} product.point_unit Az adott termék vásárlása után járó pontok mértékegységét adja vissza.

{{ product.point_unit }} product.expiration_time Az adott termékhez tartozó foglaltsági dátumot adja vissza, hogy meddig foglalja a rendszer a terméket a vásárló számára.

{{ product.expiration_time }} cart_reserving_system_on Csak akkor igaz a feltétel, ha a kosár foglalás funkció aktív az áruházban.

Ezt a Megrendelések / Foglalások menüpont alatt a Beállítások lapfül Kosár foglalás funkció használata beállítással lehet aktiválni.

{% if cart_reserving_system_on %} .....

{% endif %} Fontos! A Kosár foglalás funkció csak VIP csomag mellett vehető igénybe plusz díj ellenében.

total_points_disp Csak akkor igaz a feltétel, ha a kosárban lévő termékek közül legalább az egyik vásárlása után jár pont a pontgyűjtő számlára.

{% if total_points_disp %} .....

{% endif %} total_points A kosárban lévő termékek vásárlása után járó pontok mennyiségét adja vissza.

{{ total_points }} total_price_net A rendelés teljes nettó összegét adja vissza.

Ez nem tartalmazza még a kedvezményeket és a szállítási költséget.

{{ total_price_net }} total_price_gross A rendelés teljes bruttó összegét adja vissza.

Ez nem tartalmazza még a kedvezményeket és a szállítási költséget.

{{ total_price_gross }} total_discount_amount_disp Csak akkor igaz a feltétel, ha van összegszerű kedvezmény a kosáron.

{% if total_discount_amount_disp %} .....

{% endif %} total_discount_amount Az összegszerű kedvezmény összegét adja vissza.

{{ total_discount_amount }} total_discount_amount_without_sign Az összegszerű kedvezmény összegét adja vissza előjel nélkül.

{{ total_discount_amount_without_sign }} total_discount_percent_disp Csak akkor igaz a feltétel, ha van százalékos kedvezmény a kosáron.

{% if total_discount_percent_disp %} .....

{% endif %} total_discount_percent_value A százalékos kedvezmény mértékét adja vissza.

{{ total_discount_percent_value }} total_discount_percent_price A százalékos kedvezmény összegét adja vissza.

{{ total_discount_percent_price }} total_discount_percent_price_without_sign A százalékos kedvezmény összegét adja vissza előjel nélkül.

{{ total_discount_percent_price_without_sign }} total_save_disp Csak akkor igaz a feltétel, ha a megrendelés kapcsán van bármilyen megtakarítás.

{% if total_save_disp %} .....

{% endif %} total_save_net A megrendeléshez tartozó megtakarítások nettó összegét adja vissza.

{{ total_save_net }} total_save_gross A megrendeléshez tartozó megtakarítások bruttó összegét adja vissza.

{{ total_save_gross }} shipping_cost_disp Csak akkor igaz a feltétel, ha be van kapcsolva a kosár oldalon a szállítási költség kijelzése.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Kosár oldal szekciójában lévő Szállítási költség megjelenjen a kosárban beállítással lehet módosítani.

{% if shipping_cost_disp %} .....

{% endif %} shipping_cost Az alapértelmezett vagy korábban kiválasztott szállítási módhoz tartozó szállítási költséget adja vissza.

{{ shipping_cost }} total_price A megrendelés végösszegét adja vissza.

{{ total_price }} coupon_disp Csak akkor igaz a feltétel, ha a kupon kedvezmény rendszer aktív az áruházban.

Ezt a Marketing / Kuponok, ajándékkártyák menüpont alatt a Kupon használata kapcsolóval lehet ki- és bekapcsolni.

{% if coupon_disp %} .....

{% endif %} coupon_id A korábban már megadott kuponkódot adja vissza.

{{ coupon_id }} offer_disp Csak akkor igaz a feltétel, ha be van kapcsolva a kosár oldali árajánlat nyomtatása funkció.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Működés lapfül Kosár szekciójában lévő Kosárról lehessen árajánlatot nyomtatni beállítással lehet módosítani.

{% if offer_disp %} .....

{% endif %} offer_url Az árajánlat nyomtatás funkcióhoz tartozó gomb URL-t adja vissza.

{{ offer_url }} button_order_onclick A megrendelés gomb onclick attribútumának értékét adja vissza.

{{ button_order_onclick }} store_disp Csak akkor igaz a feltétel, ha engedélyezve van a kosár mentése az áruházban.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Működés lapfül Kosár szekciójában lévő Kosár tárolása beállítás A vásárló eltárolhatja az áruházban (SERVER, csak belépés után működik) és A vásárló eltárolhatja saját számítógépére (COOKIE) opcióival lehet aktiválni.

{% if store_disp %} .....

{% endif %} store_url A kosár mentésére szolgáló gomb URL-t adja vissza.

{{ store_url }} restore_disp Csak akkor igaz a feltétel, ha engedélyezve van a kosár visszaállítása az áruházban.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Működés lapfül Kosár szekciójában lévő Kosár tárolása beállítás A vásárló eltárolhatja az áruházban (SERVER, csak belépés után működik) és A vásárló eltárolhatja saját számítógépére (COOKIE) opcióival lehet aktiválni.

{% if restore_disp %} .....

{% endif %} restore_url A kosár visszaállítására szolgáló gomb URL-t adja vissza.

{{ restore_url }} marketing_gift_disp Csak akkor igaz a feltétel, ha valamelyik termékhez vagy a kosárértékhez tartozik ajándék termék és az még nincs kiválasztva.

{% if marketing_gift_disp %} .....

{% endif %} marketing_gift_script Az ajándéktermék szekció betöltéséhez szükséges szkriptet adja vissza.

{{ marketing_gift_script }} marketing_up_disp Csak akkor igaz a feltétel, ha valamelyik termékhez tartoznak hasonló termékek és be van állítva, hogy kosár oldalon megjelenjenek listaként.

{% if marketing_up_disp %} .....

{% endif %} marketing_up_script A hasonló termékek rész betöltéséhez szükséges szkriptet adja vissza.

{{ marketing_up_script }} marketing_cross_disp Csak akkor igaz a feltétel, ha valamelyik termékhez tartoznak kiegészítő termékek és be van állítva, hogy kosár oldalon megjelenjenek listaként.

{% if marketing_cross_disp %} .....

{% endif %} marketing_cross_script A kiegészítő termékek rész betöltéséhez szükséges szkriptet adja vissza.

{{ marketing_cross_script }} shipping_methods_disp Csak akkor igaz a feltétel, ha legalább egy szállítási mód van az áruházban és be van kapcsolva a kosár oldali szállítási módok listázása funkció.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Kosár oldal szekciójában lévő Az összes szállítási módhoz tartozó szállítási költség megjelenjen a kosár oldalon kapcsolóval van lehetőséged ki- és bekapcsolni.

{% if shipping_methods_disp %} .....

{% endif %} shipping_methods Az áruházban elérhető szállítási módok tömbjét adja vissza.

{% for method in shipping_methods %} .....

{% endfor %} method.name Az adott szállítási mód nevét adja vissza.

{{ method.name }} method.price Az adott szállítási módhoz tartozó szállítási költséget adja vissza.

{{ method.price }} main_cat_url A főkategória oldalra mutató link URL-t adja vissza.

{{ main_cat_url }} cetelem_disp Csak akkor igaz a feltétel, ha be van kapcsolva a Cetelem áruhitel speciális fizetési mód megjelenése kosár oldalon.

Ezt a Beállítások / Fizetés, Szállítás, Logisztika / Bankkártyás, Speciális fizetési módok menüpont alatt a Cetelem speciális fizetési mód beállításainál a Megjelenjen a kosár oldalon a hitel kalkulátor kapcsolóval lehet állítani.

{% if cetelem_disp %} .....

{% endif %} cetelem_content A Cetelem áruhitelhez kapcsolódó tartalmat adja vissza.

{{ cetelem_content }} cofidis_disp Csak akkor igaz a feltétel, ha be van kapcsolva a Cofidis áruhitel speciális fizetési mód megjelenése kosár oldalon.

Ezt a Beállítások / Fizetés, Szállítás, Logisztika / Bankkártyás, Speciális fizetési módok menüpont alatt a Cofidis speciális fizetési mód beállításainál a Megjelenjen a kosár oldalon a hitel kalkulátor kapcsolóval lehet állítani.

{% if cofidis_disp %} .....

{% endif %} cofidis_content A Cofidis áruhitelhez tartozó tartalmat adja vissza.

{{ cofidis_content }} product.subscription_period_disp Csak akkor igaz a feltétel, ha az adott termék előfizetésként lett kosárba helyezve.

{% if product.subscription_period_disp %} .....

{% endif %} product.subscription_period Az adott előfizetésként szereplő termék ciklusának hosszát adja vissza napokban.

{{ product.subscription_period }} text.daily A naponta címke feliratát adja vissza.

{{ text.daily }} naponta text.chosen_period A választott előfizetési ciklus szövegét adja vissza.

{{ text.chosen_period }} Választott előfizetési ciklus: text.in_cart_time A foglalás funkcióhoz tartozó foglaltsági szöveget adja vissza.

{{ text.in_cart_time }} Kosárban lehet [time] ideig text.product_name A név címke feliratát adja vissza.

{{ text.product_name }} Név text.quantity A mennyiség címke feliratát adja vissza.

{{ text.quantity }} Mennyiség text.button_modify A módosít gomb feliratát adja vissza.

{{ text.button_modify }} Módosít text.total_amount Az összesen címke feliratát adja vissza.

{{ text.total_amount }} Összesen text.total_net A nettó összegzés címke feliratát adja vissza.

{{ text.total_net }} Összesen (Nettó) text.total_gross A bruttó összegzés címke feliratát adja vissza.

{{ text.total_gross }} Összesen(Bruttó) text.discount A kedvezmény címke feliratát adja vissza.

{{ text.discount }} Kedvezmény text.shipping_cost A szállítási költség címke feliratát adja vissza.

{{ text.shipping_cost }} Szállítási költség text.total_price A végösszeg címke feliratát adja vissza.

{{ text.total_price }} Végösszeg text.coupon_code A kuponkód mező feliratát adja vissza.

{{ text.coupon_code }} Kuponkód text.button_check A kuponkód ellenőrzés gomb feliratát adja vissza.

{{ text.button_check }} Ellenőrzés text.button_back A vissza gomb feliratát adja vissza.

{{ text.button_back }} Vissza text.print_bid Az árajánlat nyomtatás gomb feliratát adja vissza.

{{ text.print_bid }} Árajánlat nyomtatása text.button_cart_store A kosár mentése gomb feliratát adja vissza.

{{ text.button_cart_store }} Kosár elmentése text.cart_store_text A kosár mentése gombhoz tartozó leírást adja vissza.

{{ text.cart_store_text }} Amennyiben a kosárba helyezett termékeket nem most kívánja megvásárolni, akkor a kosár tartalmát az alábbi gomb megnyomásával eltárolhatja.

Ha később úgy dönt, hogy megrendeli a termékeket, egyszerűen vissza tudja állítani a teljes tartalmat és befejezheti a rendelést.

A kosár tartalmának eltárolása nem jelenti a termék lefoglalását! text.button_cart_restore A kosár visszaállítása gomb feliratát adja vissza.

{{ text.button_cart_restore }} Kosár visszaállítása text.cart_restore_text A kosár visszaállítása gombhoz tartozó leírást adja vissza.

{{ text.cart_restore_text }} Ön korábban elmentette a kosár tartalmát.

Ezen gomb megnyomásával könnyedén visszaállíthatja azt és folytathatja a megrendelést.

text.button_order A megrendelés gomb feliratát adja vissza.

{{ text.button_order }} Megrendelés text.stock_alert Az alacsony raktárkészletre és hosszabb szállítási időre figyelmeztető szöveget adja vissza.

{{ text.stock_alert }} A csillaggal jelölt termékek jelenleg nincsenek ilyen mennyiségben raktáron, így szállításuk hosszabb időt vehet igénybe! text.credit_calculator A hitelkalkulátor címét adja vissza.

{{ text.credit_calculator }} Hitelkalkulátor text.cetelem_custom_text_2 A Cetelem hitelkalkulátor szövegezését adja vissza.

Az [unas_shop_company_name] rész automatikusan lecserélődik a megfelelő webáruház névre.

{{ text.cetelem_custom_text_2 }} [unas_shop_company_name] a Magyar Cetelem Bank Zrt.

hitelközvetítője, a Bank a hitelbírálathoz szükséges dokumentumok meghatározásának, valamint a hitelbírálat jogát fenntartja.

A Bank a pénzügyi szervezetek Magatartási Kódexének alávetette magát.

text.no_product_in_cart Az üres kosárhoz tartozó szöveget adja vissza.

{{ text.no_product_in_cart }} Nincs termék a kosárban! text.price Az ár címke feliratát adja vissza.

{{ text.price }} Ár text.order_summary Az összegző rész feliratát adja vissza.

{{ text.order_summary }} Megrendelés összegzés text.plus_service A plusz szolgáltatás tétel feliratát adja vissza.

{{ text.plus_service }} Plusz szolgáltatás text.net A nettó címke feliratát adja vissza.

{{ text.net }} Nettó text.gross A bruttó címke feliratát adja vissza.

{{ text.gross }} Bruttó text.button_cart_empty A kosár ürítése gomb feliratát adja vissza.

{{ text.button_cart_empty }} Kosár ürítése text.saving A megtakarítás címke feliratát adja vissza.

{{ text.saving }} Megtakarítás text.discount_amount Az összegszerű kedvezmény címke feliratát adja vissza.

{{ text.discount_amount }} Kedvezmény (összeg szerű) text.button_coupon_delete A kupon törlése gomb feliratát adja vissza.

{{ text.button_coupon_delete }} Kupon törlése text.payment_status A fizetés állapota címke feliratát adja vissza.

{{ text.payment_status}} Fizetés állapota text.not_paid A nincs kiegyenlítve feliratot adja vissza.

{{ text.not_paid }} Nincs kiegyenlítve! text.product_not_enough_qty_on_stock_warning A készlethiány miatti hosszabb szállításra felhívó szöveget adja vissza.

{{ text.product_not_enough_qty_on_stock_warning }} A termék nincs raktáron a megadott mennyiségben, a kiszállítása hosszabb időt vehet igénybe.

---

*Original source: [https://unas.hu/tudastar/design/kosar-oldaltartalom](https://unas.hu/tudastar/design/kosar-oldaltartalom)*
