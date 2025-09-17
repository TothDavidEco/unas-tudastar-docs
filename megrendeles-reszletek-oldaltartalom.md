# Megrendelés részletek oldaltartalom

> **Source:** https://unas.hu/tudastar/design/megrendeles-reszletek-oldaltartalom  
> **Crawled:** 2025-09-17T08:13:02.720Z

---

Megrendelés részletek oldaltartalom A sablonhoz tartozó fájl: content_order_details_1.html tabs_disp Csak akkor igaz a feltétel, ha legalább egy lapfül van, ami megjelenhet az oldalon.

{% if tabs_disp %} .....

{% endif %} tab_orders_disp Csak akkor igaz a feltétel, ha belépett a vásárló.

{% if tab_orders_disp %} .....

{% endif %} tab_modify_disp Csak akkor igaz a feltétel, ha belépett a vásárló.

{% if tab_modify_disp %} .....

{% endif %} tab_discount_disp Csak akkor igaz a feltétel, ha a belépett vásárlónak valamilyen kedvezménye van.

Ezeket a Marketing / Kedvezmények / Végösszeg kedvezmény illetve a Marketing / Pontgyűjtés menüpontok alatt van lehetőséged beállítani.

{% if tab_discount_disp %} .....

{% endif %} tab_favourites_disp Csak akkor igaz a feltétel, ha az áruházban be van kapcsolva a kedvencek funkció.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Termék megjelenések szekciójában lévő Termék funkciók használata beállításhoz tartozó Kedvencekhez adom jelölőnégyzettel van lehetőséged beállítani.

{% if tab_favourites_disp %} .....

{% endif %} tab_saved_filters_disp Csak akkor igaz a feltétel, ha be van kapcsolva a menthető szűrés funkció.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Működés lapfül Szűrés szekciójában van lehetőséged módosítani a A vásárló elmentheti a szűrést beállítással.

{% if tab_saved_filters_disp %} .....

{% endif %} tab_subscriptions_disp Csak akkor igaz a feltétel, ha a Termék előfizetés VIP+ funkcióra előfizettél és be van kapcsolva az előfizetés funkció.

{% if tab_subscriptions_disp %} .....

{% endif %} tab_saved_delivery_points_disp Csak akkor igaz a feltétel, ha a csomagpontok tárolásához tartozó funkció aktív.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Fizetés, szállítás, ellenőrzés szekciójában találod Választott csomagpont mentése visszatérő vásárláshoz néven.

{% if tab_saved_delivery_points_disp %} .....

{% endif %} tab_saved_delivery_points_url Az csomagpontokra mutató link URL-jét adja vissza.

{{ tab_saved_delivery_points_url }} tab_subscriptions_url Az előfizetések listájára mutató link URL-jét adja vissza.

{{ tab_subscriptions_url }} tab_favourites_url A kedvencek lapfülhöz tartozó link URL-t adja vissza.

{{ tab_favourites_url }} tab_saved_filters_url A mentett szűrések lapfülhöz tartozó link URL-t adja vissza.

{{ tab_saved_filters_url }} tab_logout_url A kilépés lapfülhöz tartozó link URL-t adja vissza.

{{ tab_logout_url }} tab_discount_url A kedvezmények lapfülhöz tartozó link URL-t adja vissza.

{{ tab_discount_url }} tab_orders_url A megrendelések lapfülhöz tartozó link URL-t adja vissza.

{{ tab_orders_url }} tab_modify_url Az adatmódosítás lapfülhöz tartozó link URL-t adja vissza.

{{ tab_modify_url }} form_print A megrendelés részleteinek nyomtatásához szükséges form elemet adja vissza.

{{ form_print }} package_number_disp Csak akkor igaz a feltétel, ha a megrendeléshez tartozik csomagszám.

{% if package_number_disp %} .....

{% endif %} package_number A megrendeléshez tartozó csomagszámot adja vissza.

{{ package_number }} package_number_url_disp Csak akkor igaz a feltétel, ha a megrendeléshez tartozó csomagszámhoz tartozik URL is.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Egyéb adatok szekciójában lévő Státusz értesítő levélben a csomagszámra kattintva a csomag nyomon követése beállítással lehet módosítani.

{% if package_number_url_disp %} .....

{% endif %} package_number_url A megrendeléshez tartozó csomagszám URL-jét adja vissza.

{{ package_number_url }} invoice_number_disp Csak akkor igaz a feltétel, ha a megrendeléshez tartozik számla sorszámmal.

{% if invoice_number_disp %} .....

{% endif %} invoice_number A megrendeléshez tartozó számla sorszámát adja vissza.

{{ invoice_number }} order_key A megrendelés azonosítóját adja vissza.

{{ order_key }} order_status A megrendelés státuszát adja vissza.

{{ order_status }} order_date A megrendelés leadásának dátumát adja vissza.

{{ order_date }} order_status_text_disp Csak akkor igaz a feltétel, ha a megrendelés státusznak van szövege.

{% if order_status_text_disp %} .....

{% endif %} order_status_text A megrendelés státusz szövegét adja vissza.

{{ order_status_text }} status_histories_disp Csak akkor igaz a feltétel, ha a megrendelésnek több, mint egy státusza volt, amióta létrejött és be van kapcsolva a megrendelés státusztörténet kijelzése.

Ezt a Beállítások / Alapbeállítások menüpont Vásárló lapfülének Profil szekciójában lévő Megjelenjen a profilban a megrendelés státusz történet beállítással lehet bekapcsolni.

{% if status_histories_disp %} .....

{% endif %} Fontos! A megrendelés státusz történet funkció csak VIP csomagban érhető el! status_histories A megrendelés státusztörténetének a tömbjét adja vissza.

{% for status in status_histories %} .....

{% endfor %} status.date Az adott státusz időpontját adja vissza, amikor ebbe a státuszba került a megrendelés.

{{ status.date }} status.name Az adott státusz nevét adja vissza.

{{ status.name }} language A megrendelés leadásánál használt nyelvet adja vissza.

{{ language }} username_title A felhasználónév címkeként használt szövegét adja vissza.

Ez a szöveg a bejelentkezési mód beállításától függ, amit a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Belépés szekciójában található Belépés típusa beállítással lehet módosítani.

{{ username_title }} E-mailF.név contact_name A megrendeléshez tartozó nevet adja vissza.

{{ contact_name }} contact_username A megrendeléshez tartozó felhasználónevet vagy e-mail címet adja vissza.

{{ contact_username }} contact_phone_disp Csak akkor igaz a feltétel, ha megadásra került telefonszám a megrendelésnél.

{% if contact_phone_disp %} .....

{% endif %} contact_phone A megrendeléshez tartozó telefonszámot adja vissza.

{{ contact_phone }} contact_mobile_disp Csak akkor igaz a feltétel, ha megadásra került mobilszám a megrendelésnél.

{% if contact_mobile_disp %} .....

{% endif %} contact_mobile A megrendeléshez tartozó mobilszámot adja vissza.

{{ contact_mobile }} contact_name A megrendeléshez tartozó kapcsolattartó nevét adja vissza.

{{ contact_name }} contact_username A megrendeléshez tartozó felhasználónevet adja vissza.

{{ contact_username }} [billing|shipping]_name A megrendeléshez tartozó számlázási/szállítási nevet adja vissza..

{{ billing_name }} [billing|shipping]_country_disp Csak akkor igaz a feltétel, ha a számlázásnál/szállításnál megadásra került ország.

{% if billing_country_disp %} .....

{% endif %} [billing|shipping]_country A megrendeléshez tartozó számlázási/szállítási országot adja vissza.

{{ billing_country }} [billing|shipping]_zip_disp Csak akkor igaz a feltétel, ha a számlázásnál/szállításnál megadásra került irányítószám.

{% if billing_zip_disp %} .....

{% endif %} [billing|shipping]_zip A megrendeléshez tartozó számlázási/szállítási irányítószámot adja vissza.

{{ billing_zip }} [billing|shipping]_county_disp Csak akkor igaz a feltétel, ha a számlázásnál/szállításnál megadásra került régió/megye.

{% if billing_county_disp %} .....

{% endif %} [billing|shipping]_county A megrendeléshez tartozó számlázási/szállítási régiót/megyét adja vissza.

{{ billing_county }} [billing|shipping]_county_title A számlázási/szállítási régió/megye címkéjét adja vissza {{ billing_county_title }} [billing|shipping]_city A megrendeléshez tartozó számlázási/szállítási várost adja vissza.

{{ billing_city }} [billing|shipping]_street A megrendeléshez tartozó számlázási/szállítási utcát adja vissza.

{{ billing_street }} recipient_name_disp Csak akkor igaz a feltétel, ha a megrendelésnél megjelenik átvevői név.

Ez abban az esetben igaz, ha csomagpontos szállítási módról van szó és adminisztrátori felületen be van kapcsolva ennek láthatósága.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Regisztráció szekciójában lévő Átvételi pont választása esetén mely regisztrációnál megadott adat legyen az átvevő neveként rögzítve beállítással lehet módosítani.

{% if recipient_name_disp %} .....

{% endif %} recipient_name A megrendeléshez tartozó átvevő nevet adja vissza.

{{ recipient_name }} vat_disp Csak akkor igaz a feltétel, ha megadásra került adószám a megrendelésnél.

{% if vat_disp %} .....

{% endif %} vat_number A megrendeléshez tartozó adószámot adja vissza.

{{ vat_number }} eu_vat_disp Csak akkor igaz a feltétel, ha megadásra került közösségi (EU) adószám a megrendelésnél.

{% if eu_vat_disp %} .....

{% endif %} eu_vat_number A megrendeléshez tartozó közösségi (EU) adószámot adja vissza.

{{ eu_vat_number }} customer_params_disp Csak akkor igaz a feltétel, ha vannak vásárlói paraméterek a megrendelésnél.

{% if customer_params_disp %} .....

{% endif %} customer_params A vásárlói paraméterek tömbjét adja vissza.

{% for param in customer_params %} .....

{% endfor %} param.id Az adott paraméter azonosítóját adja vissza.

{{ param.id }} param.title Az adott paraméter nevét adja vissza.

{{ param.title }} param.value Az adott paraméter értékét adja vissza.

{{ param.value }} price_net_disp Csak akkor igaz a feltétel, ha engedélyezve van a nettó ár megjelenítése megrendelés folyamat során.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Marketing lapfül További beállítások szekciójában lévő A vásárlási folyamatban a NETTÓ árak is megjelenjenek kapcsolóval lehet ki- és bekapcsolni.

{% if price_net_disp %} .....

{% endif %} products A megrendelésben szereplő termékek tömbjét adja vissza.

Itt nem csak tényleges termékekre kell gondolni, termékként szerepelnek az ajándékok, kedvezmények, plusz szolgáltatások is.

Így előfordulhatnak olyan mezők, amelyek csak a valós termékeknél vannak értelmezve, azaz nem jelennek meg minden elemnél.

{% for product in products %} .....

{% endfor %} product.img_disp Csak akkor igaz a feltétel, ha meg vannak adva a kép generálásához szükséges img_maxwidth és img_maxheight back-end változók.

{{ backvar(img_maxwidth,140) }} {{ backvar(img_maxheight,140) }} .....

{% if product.img_disp %} .....

{% endif %} product.img_exists Csak akkor igaz a feltétel, ha van feltöltve kép a termékhez.

{% if product.img_exists %} .....

{% endif %} product.url Az adott termék részletek oldalára mutató link URL-t adja vissza.

{{ product.url }} product.type Az adott termék típusát adja vissza.

Ez abban az esetben lényeges, ha nem tényleges termékről van szó, ennek segítségével lehet közöttük különbséget tenni.

{{ product.type }} product.sku Az adott termék cikkszámát adja vissza.

{{ product.sku }} product.name Az adott termék nevét adja vissza.

{{ product.name }} product.img_url Az adott termék képének forrás URL-t adja vissza.

{{ product.img_url }} product.img_alt Az adott termék képének alt attribútumát adja vissza.

{{ product.img_alt }} product.img_retina_exists Csak akkor igaz a feltétel, ha be van állítva a retina képarányhoz minimum és maximum érték a shop_config.img_retina_min és shop_config.img_retina_max design beállítások segítségével és a beállításokban megadott értékeknek megfelelően lehetőség van a termékhez retina kép legenerálására.

Ilyen esetben az alapértelmezett vagy a sablonban definiált képméret biztosítja az alapját a generált retina kép méretének.

{% if product.img_retina_exists %} .....

{% endif %} product.img_retina_url Az adott termékhez tartozó retina kép forrás URL-t adja vissza.

{{ product.img_retina_url }} product.img_retina_size Az adott termékhez tartozó retina kép méretének arányát adja vissza az alap képhez viszonyítva.

{{ product.img_retina_size }} product.plus_item Csak akkor igaz a feltétel, ha az adott termék nem egy valódi termék, hanem egy plusz szolgáltatás, csomagajánlat, ajándék, kupon vagy kedvezmény.

{% if product.plus_item %} .....

{% endif %} product.is_package_offer_item Csak akkor igaz a feltétel, ha az adott termék egy csomagajánlat részét képezi.

{% if product.is_package_offer_item %} .....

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

{% endif %} product.params Az adott termék kosár oldalon megjelenő paramétereinek tömbjét adja vissza.

{% for param in product.params %} .....

{% endfor %} param.id Az adott paraméter azonosítóját adja vissza.

{{ param.id }} param.title Az adott paraméter nevét adja vissza.

{{ param.title }} param.value Az adott paraméter értékét adja vissza.

{{ param.value }} product.price_net Az adott termék nettó árát adja vissza.

{{ product.price_net }} product.price_gross Az adott termék bruttó árát adja vissza.

{{ product.price_gross }} product.qty Az adott termék mennyiségét adja vissza.

{{ product.qty }} product.unit Az adott termékhez tartozó mennyiségi egységét adja vissza.

{{ product.unit }} product.total_price Az adott termékhez tartozó teljes árat adja vissza, ez beállítástól függően nettó vagy bruttó érték is lehet.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Működés lapfül Kosár szekciójában a A kosárban az összesítésnél melyik ár jelenjen meg beállítással lehet módosítani.

{{ product.total_price }} product.total_price_net Az adott termékhez tartozó teljes nettó árat adja vissza.

{{ product.total_price_net }} product.total_price_gross Az adott termékhez tartozó teljes bruttó árat adja vissza.

{{ product.total_price_gross }} product.info_disp Csak akkor igaz a feltétel, ha az adott termékhez tartoznak plusz információk is.

Ilyenek a Tétel státuszok, További tétel státuszok és a termékhez tartozó Letölthető tartalom.

{% if product.info_disp %} .....

{% endif %} product.item_statuses Az adott termékhez tartozó tétel státuszok tömbjét adja vissza.

Ilyen tétel státuszokat a Beállítások / Vásárlási folyamat / Megrendelés státuszok, típusok menüpont alatt a Tétel státuszok és További tétel státuszok lapfülek alatt lehet létrehozni.

{% for item_status in product.item_statuses %} .....

{% endfor %} item_status.title Az adott tétel státusz nevét adja vissza.

{{ item_status.title }} item_status.value Az adott tétel státusz értékét adja vissza.

{{ item_status.value }} product.online_content_disp Csak akkor igaz a feltétel, ha az adott termékhez online tartalom is tartozik.

Ilyen letölthető tartalmat a Termékek / Termékek kezelése menüpont alatt az adott terméket szerkesztve az Egyéb lapfül Egyéb szekciójában lévő Online letölthető tartalom részen lehet beállítani.

{% if product.online_content_disp %} .....

{% endif %} product.online_content_url Az adott termékhez tartozó online tartalom URL-t adja vissza.

{{ product.online_content_url }} product.point_disp Csak akkor igaz a feltétel, ha az adott termék vásárlása után járt pont a pontgyűjtő számlára.

{% if product.point_disp %} .....

{% endif %} product.point_amount Az adott termék vásárlása után kapott pontokat adja vissza.

{{ product.point_amount }} product.point_value Az adott termék vásárlása után kapott pontok mennyiségét adja vissza.

{{ product.point_value }} product.point_unit Az adott termék vásárlása után kapott pontok mértékegységét adja vissza.

{{ product.point_unit }} total_points_disp Csak akkor igaz a feltétel, ha járt pont a gyűjtőszámlára a megrendelés után.

{% if total_points_disp %} .....

{% endif %} total_points A megrendelés után kapott pontok számát adja vissza.

{{ total_points }} coupon_disp Csak akkor igaz a feltétel, ha megrendelésben lett felhasználva kuponkód.

{% if coupon_disp %} .....

{% endif %} coupon_id A megrendelésben megadott kuponkódot adja vissza.

{{ coupon_id }} total_price_net A teljes nettó összeget adja vissza, mely nem tartalmazza még a kedvezményeket és a szállítási költséget.

{{ total_price_net }} total_price_gross A teljes bruttó összeget adja vissza, mely nem tartalmazza még a kedvezményeket és a szállítási költséget.

{{ total_price_gross }} total_discount_amount_disp Csak akkor igaz a feltétel, ha van összegszerű kedvezmény a kosáron.

{% if total_discount_amount_disp %} .....

{% endif %} total_discount_amount Az összegszerű kedvezmény összegét adja vissza.

{{ total_discount_amount }} total_discount_percent_disp Csak akkor igaz a feltétel, ha van százalékos kedvezmény a kosáron.

{% if total_discount_percent_disp %} .....

{% endif %} total_discount_percent_value A százalékos kedvezmény mértékét adja vissza.

{{ total_discount_percent_value }} total_discount_percent_price A százalékos kedvezmény összegét adja vissza.

{{ total_discount_percent_price }} shipping_cost_disp Csak akkor igaz a feltétel, ha be van kapcsolva a kosár oldalon a szállítási költség kijelzése.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Kosár oldal szekciójában lévő Szállítási költség megjelenjen a kosárban beállítással lehet módosítani.

{% if shipping_cost_disp %} .....

{% endif %} shipping_cost Az alapértelmezett vagy korábban kiválasztott szállítási módhoz tartozó szállítási költséget adja vissza.

{{ shipping_cost }} other_cost_disp Csak akkor igaz a feltétel, ha legalább egy költségvonzattal rendelkező megrendelés paraméter ki lett választva.

{% if other_cost_disp %} .....

{% endif %} other_cost A kiválasztott, költségvonzattal rendelkező megrendelés paraméterek összköltségét adja vissza.

{{ other_cost }} total_price A megrendelés végösszegét adja vissza.

{{ total_price }} handling_price_disp Csak akkor igaz a feltétel, ha a megrendeléshez tartozik kezelési költség.

{% if handling_price_disp %} .....

{% endif %} handling_price A megrendeléshez tartozó kezelési költséget adja vissza.

{{ handling_price }} [shipping|payment]_method_name A megrendeléshez beállított szállítási/fizetési mód nevét adja vissza.

{{ shipping_method_name }} payment_method_logo_disp Csak akkor igaz a feltétel, ha a megrendeléshez beállított fizetési módhoz tartozik logó.

{% if payment_method_logo_disp %} .....

{% endif %} payment_method_logo_img_url A megrendeléshez beállított fizetési mód logójának forrás URL-t adja vissza.

{{ payment_method_logo_img_url }} payment_method_logo_alt A megrendeléshez beállított fizetési mód logójának alt attribútum értékét adja vissza.

{{ payment_method_logo_alt }} payment_method_logo_link_target A megrendeléshez beállított fizetési mód logóján lévő link target attribútum értékét adja vissza.

{{ payment_method_logo_link_target }} payment_method_logo_link_disp Csak akkor igaz a feltétel, ha a megrendeléshez beállított fizetési módhoz tartozó logónak van linkje.

{% if payment_method_logo_link_disp %} .....

{% endif %} payment_method_logo_link_url A megrendeléshez beállított fizetési mód logójához tartozó link URL-t adja vissza.

{{ payment_method_logo_link_url }} payment_status_disp Csak akkor igaz a feltétel, ha a megrendelésnél be van kapcsolva a fizetés kezelés.

{% if payment_status_disp %} .....

{% endif %} payment_status_title A fizetés állapotának feliratát adja vissza.

{{ payment_status_title }} payment_status_amount A fizetés állapotához tartozó összeget adja vissza.

{{ payment_status_amount }} payment_status A fizetés állapotához tartozó kódot adja vissza.

{{ payment_status }} pending | completed | not_enough | payback payment_method_pay_disp Csak akkor igaz a feltétel, ha még nincs fizetve a megrendelés.

Ez az online fizetési módoknál érdekes, amelyek esetén ezen az oldalon is el tudja a vásárló indítani a fizetési folyamatot vagy a beállítások függvényében fizetési módot válthat.

{% if payment_method_pay_disp %} .....

{% endif %} payment_method_change_disp Csak akkor igaz a feltétel, ha van lehetőség a fizetési mód változtatására.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Fizetés, szállítás, ellenőrzés szekciójában lévő Speciális fizetési hiba esetén a vásárló választhasson a többi fizetési lehetőség közül kapcsolóval van lehetőség beállítani.

{% if payment_method_change_disp %} .....

{% endif %} button_pay_text A fizetés indítása gomb feliratát adja vissza.

{{ button_pay_text }} button_pay_onclick A fizetés gomb onclick attribútum értékét adja vissza.

{{ button_pay_onclick }} button_change_onclick A fizetési mód váltása gomb onclick attribútum értékét adja vissza.

{{ button_change_onclick }} order_params_disp Csak akkor igaz a feltétel, ha az áruházban van létrehozva legalább egy megrendelés paraméter, melyet a Beállítások / Vásárlási folyamat / Megrendelés paraméterek menüpont alatt lehet létrehozni.

{% if order_params_disp %} .....

{% endif %} order_params A megrendelés paraméterek tömbjét adja vissza.

{% for param in order_params %} .....

{% endfor %} param.id Az adott paraméter azonosítóját adja vissza.

{{ param.id }} param.title Az adott megrendelés paraméter nevét adja vissza.

{{ param.title }} param.value Az adott megrendelés paraméter értékét adja vissza.

{{ param.value }} param.file_link_disp Csak akkor igaz a feltétel, ha az adott megrendelés paraméter fájl típusú.

{% if param.file_link_disp %} .....

{% endif %} param.file_link_url Az adott megrendelés paraméter értékéhez tartozó fájl URL-t adja vissza.

{{ param.file_link_url }} comment_disp Csak akkor igaz a feltétel, ha a megrendelésnél megadásra került megjegyzés.

{% if comment_disp %} .....

{% endif %} comment A megrendelésnél megadott megjegyzést adja vissza.

{{ comment }} shipping_comment_disp Csak akkor igaz a feltétel, ha a szállítói megjegyzés funkció be van kapcsolva az áruházban és a megrendelésnél megadásra került szállítói megjegyzés.

Ezt a funkciót a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Adatok megadása szekciójában lévő A vásárló a szállító számára külön megjegyzést adhat meg kapcsolóval lehet aktiválni.

{% if shipping_comment_disp %} .....

{% endif %} shipping_comment A megrendelésnél megadott szállítói megjegyzést adja vissza.

{{ shipping_comment }} other_content_disp Csak akkor igaz a feltétel, ha a megrendeléshez tartozik további egyéb tartalom.

{% if other_content_disp %} .....

{% endif %} other_content A megrendeléshez tartozó további egyéb tartalmat adja vissza.

{{ other_content }} button_restore_onclick A kosár feltöltése az adott termékekkel gomb onclick attribútum értékét adja vissza.

{{ button_restore_onclick }} button_print_onclick A megrendelés nyomtatása gomb onclick attribútum értékét adja vissza.

{{ button_print_onclick }} button_return_disp Csak akkor igaz a feltétel, ha az áruházban be van kapcsolva a visszáru kezelés funkció és a megrendelés lezárt státuszban van.

{% if button_return_disp %} .....

{% endif %} button_return_onclick A megrendelés visszaküldése gomb onclick attribútum értékét adja vissza.

{{ button_return_onclick }} Fontos! A visszáru kezelés funkciója csak a VIP csomag mellett vehető igénybe plusz díj ellenében.

payment_method_use_oneclick_checkbox Csak akkor igaz a feltétel, ha a kiválasztott fizetési mód oneclick típusú és tartozik hozzá a használatát vezérlő jelölőnégyzet.

{% if payment_method_use_oneclick_checkbox %} .....

{% endif %} payment_method_use_oneclick_pass Csak akkor igaz a feltétel, ha a kiválasztott fizetési mód oneclick típusú és tartozik hozzá egy jelszó beviteli mező.

{% if payment_method_use_oneclick_pass %} .....

{% endif %} payment_method_oneclick_pass_required Csak akkor igaz a feltétel, ha a kiválasztott fizetési mód oneclick típusú és a hozzá tartozó jelszó beviteli mező kitöltése kötelező.

{% if payment_method_oneclick_pass_required %} .....

{% endif %} product.subscription_period_disp Csak akkor igaz a feltétel, ha az adott termék előfizetésként lett kosárba helyezve.

{% if product.subscription_period_disp %} .....

{% endif %} product.subscription_period Az adott előfizetésként szereplő termék ciklusának hosszát adja vissza napokban.

{{ product.subscription_period }} layout_config_containers A sablonszerkesztőhöz tartozó objektumot adja vissza, amely a konténereket tartalmazza és azokon belül az összes szükséges adatot a tartalom felépítéséhez.

Ezen tudunk végigiterálni, hogy dinamikusan felépítsük a tartalmat.

{{ layout_config_containers }} layout_config_containers[x] Az adott sorszámú (1-n) konténer adatait adja vissza.

{{ layout_config_containers[x] }} layout_config_containers[x].blocks Az adott sorszámú (1-n) konténer blokkjainak a tömbjét adja vissza.

{{ layout_config_containers[x].blocks }} layout_config_containers[x].breakpoints Az adott sorszámú (1-n) konténer töréspontjainak a tömbjét adja vissza.

{{ layout_config_containers[x].breakpoints }} layout_config_containers[x].breakpoints[default] Az adott sorszámú (1-n) konténer alapértelmezett törésponjának a tömbjét adja vissza.

{{ layout_config_containers[x].[default] }} layout_config_containers[x].breakpoints[default] Az adott sorszámú (1-n) konténer alapértelmezett törésponjának a tömbjét adja vissza.

{{ layout_config_containers[x].[default] }} layout_config_containers[x].breakpoints[default].size Az adott sorszámú (1-n) konténer alapértelmezett töréspontra beállított méretét adja vissza.

{{ layout_config_containers[x].[default].size }} layout_config_containers[x].breakpoints[default].order Az adott sorszámú (1-n) konténer alapértelmezett töréspontra beállított sorrend értékét adja vissza.

{{ layout_config_containers[x].[default].order }} Fontos! A sablonszerkesztő csak VIP csomag-ban elérhető az admin felületen! layout_config_not_placed_blocks Az összes olyan blokkot tartalmazza, amely nincs elhelyezve a sablonszerkesztővel az oldalon.

{{ layout_config_not_placed_blocks }} layout_config_all_placed_blocks Az összes olyan blokkot tartalmazza, amely el van helyezve a sablonszerkesztővel az oldalon {{ layout_config_all_placed_blocks }} text.subscriptions Az előfizetések oldal címét adja vissza.

{{ text.subscriptions }} Előfizetések text.daily A naponta címke feliratát adja vissza.

{{ text.daily }} naponta text.chosen_period A választott előfizetési ciklus szövegét adja vissza.

{{ text.chosen_period }} Választott előfizetési ciklus: text.order_key A megrendelés azonosító címke feliratát adja vissza.

{{ text.order_key }} Megrendelés száma text.order_status A megrendelés állapota cimke feliratát adja vissza.

{{ text.order_status }} Megrendelés állapota text.order_date A megrendelés dátuma címke feliratát adja vissza.

{{ text.order_date }} Megrendelés dátuma text.contact_data A kapcsolattartói adatok szekció feliratát adja vissza.

{{ text.contact_data }} Kapcsolattartó adatai text.name A kapcsolattartó név címke feliratát adja vissza.

{{ text.name }} Név text.phone_number A kapcsolattartó telefonszám címke feliratát adja vissza.

{{ text.phone_number }} Telefonszám text.mobile_phone_number A kapcsolattartó mobilszám címke feliratát adja vissza.

{{ text.mobile_phone_number }} Mobilszám text.billing_data A számlázási adatok szekció feliratát adja vissza.

{{ text.billing_data }} Számlázási adatok text.shipping_data A szállítási adatok szekció feliratát adja vissza.

{{ text.shipping_data }} Szállítási adatok text.name A szállítási/számlázási név címke feliratát adja vissza.

{{ text.name }} Név text.country A szállítási/számlázási ország címke feliratát adja vissza.

{{ text.country }} Ország text.zip_code A szállítási/számlázási irányítószám címke feliratát adja vissza.

{{ text.zip_code }} Irányítószám text.city A szállítási/számlázási város címke feliratát adja vissza.

{{ text.city }} Település text.street_address A szállítási/számlázási utca címke feliratát adja vissza.

{{ text.street_address }} Utca, házszám text.recipient_name Az átvevő neve címke feliratát adja vissza.

{{ text.recipient_name }} Átvevő neve text.company_vat_number Az adószám címke feliratát adja vissza.

{{ text.company_vat_number }} Cég esetén adószám text.eu_vat_number A közösségi (EU) adószám címke feliratát adja vissza.

{{ text.eu_vat_number }} EU adószám text.ordered_products A megrendelt termékek címke feliratát adja vissza.

{{ text.ordered_products }} Megrendelt termékek text.product_name A megnevezés címke feliratát adja vissza.

{{ text.product_name }} Megnevezés text.quantity A mennyiség címke feliratát adja vissza.

{{ text.quantity }} Mennyiség text.downloadable_content A letölthető tartalom címke feliratát adja vissza.

{{ text.downloadable_content }} Letölthető tartalom text.button_download A letöltés gomb feliratát adja vissza.

{{ text.button_download }} Letöltéshez KLIKK IDE>>> text.total_net A nettó összegzés címke feliratát adja vissza.

{{ text.total_net }} Összesen (nettó) text.total_gross A bruttó összegzés címke feliratát adja vissza.

{{ text.total_gross }} Összesen (bruttó) text.discount A kedvezmény címke feliratát adja vissza.

{{ text.discount }} Kedvezmény text.shipping_cost A szállítási költség címke feliratát adja vissza.

{{ text.shipping_cost }} Szállítási költség text.discount_amount Az összegszerű kedvezmény címke feliratát adja vissza.

{{ text.discount_amount }} Kedvezmény (összeg szerű) text.coupon_code A kuponkód mező feliratát adja vissza.

{{ text.coupon_code }} Kuponkód text.total_price A végösszeg címke feliratát adja vissza.

{{ text.total_price }} Végösszeg text.plus_service A plusz szolgáltatás tétel feliratát adja vissza.

{{ text.plus_service }} Plusz szolgáltatás text.order_summary Az összegző rész feliratát adja vissza.

{{ text.order_summary }} Megrendelés összegzés text.note A megjegyzés mező címkéjének a feliratát adja vissza.

{{ text.note }} Megjegyzés text.note_for_shipping A szállítói megjegyzés mező címkéjének a feliratát adja vissza.

{{ text.note_for_shipping }} Megjegyzés a szállító számára text.handling_price A kezelési költség címke feliratát adja vissza.

{{ text.handling_price }} Fizetéssel kapcsolatos kezelési költség text.payment_method A fizetési mód címke feliratát adja vissza.

{{ text.payment_method }} Fizetési mód text.shipping_method A szállítási mód címke feliratát adja vissza.

{{ text.shipping_method }} Szállítási mód text.other_order_data Az egyéb megrendelés adatok szekció feliratát adja vissza.

{{ text.other_order_data }} Egyéb megrendelés adatok text.other_customer_data Az egyéb vásárlói adatok szekció feliratát adja vissza.

{{ text.other_customer_data }} Egyéb vásárló adatok text.price Az ár címke feliratát adja vissza.

{{ text.price }} Ár text.net A nettó címke feliratát adja vissza.

{{ text.net }} Nettó text.gross A bruttó címke feliratát adja vissza.

{{ text.gross }} Bruttó text.total_amount Az összesen címke feliratát adja vissza.

{{ text.total_amount }} Összesen text.used_language A használt nyelv címke feliratát adja vissza.

{{ text.used_language }} Használt nyelv text.button_cart_restore_from_order A kosár feltöltése a megrendelésben szereplő termékekkel gomb feliratát adja vissza.

{{ text.button_cart_restore_from_order }} A kosár feltöltése a fenti termékekkel text.printable_version A megrendelés nyomtatása gomb feliratát adja vissza.

{{ text.printable_version }} Nyomtatható verzió text.button_order_return A megrendelés visszaküldése gomb feliratát adja vissza.

{{ text.button_order_return }} Megrendelés visszaküldése text.other_payment_method A fizetési mód módosítása gomb feliratát adja vissza.

{{ text.other_payment_method }} Más fizetési mód text.order_data A megrendelés adatok szekció feliratát adja vissza.

{{ text.order_data }} Megrendelés adatok text.payment_status A fizetés állapota címke feliratát adja vissza.

{{ text.payment_status}} Fizetés állapota text.not_paid A nincs kiegyenlítve feliratot adja vissza.

{{ text.not_paid }} Nincs kiegyenlítve! text.oneclick_password A kártyatitok mező feliratát adja vissza.

{{ text.oneclick_password }} Kártyához tartozó jelszó (kártyatitok) text.oneclick_store_card_data A kártyatárolást vezérlő jelölőnégyzet szövegét adja vissza, oneclick típusú fizetési mód esetén.

{{ text.oneclick_store_card_data }} Eltárolom a kártyaadataimat.

text.error_required A kötelező felirat szövegét adja vissza.

{{ text.error_required }} Kötelező!

---

*Original source: [https://unas.hu/tudastar/design/megrendeles-reszletek-oldaltartalom](https://unas.hu/tudastar/design/megrendeles-reszletek-oldaltartalom)*
