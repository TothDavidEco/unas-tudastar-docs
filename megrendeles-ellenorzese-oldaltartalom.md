# Megrendelés ellenőrzése oldaltartalom

> **Source:** https://unas.hu/tudastar/design/megrendeles-ellenorzes-oldaltartalom  
> **Crawled:** 2025-09-17T08:12:57.882Z

---

Megrendelés ellenőrzése oldaltartalom A megrendelés folyamat egyik állomása, ahol utoljára van lehetőség ellenőrizni a megrendeléshez megadott adatokat és a termékek listáját.

Ez a lépés opcionális, a Beállítások / Alapbeállítások menüpont Megrendelés lapfülének Fizetés, szállítás, ellenőrzés szekciójában lévő A vásárlási folyamatban melyik lépést szeretnéd kihagyni beállítás Ne legyen végső ellenőrzés, ahol a vásárló az összes megadott adatot és a kosár tartalmát is láthatja opciójának bejelölésével ki lehet kapcsolni.

Ilyen esetben a Fizetés és szállítás oldalon lehet beküldeni a megrendelést.

A sablonhoz tartozó fájl: content_order_verification_1.html custom_content_top_disp Csak akkor igaz a feltétel, ha a megrendelés ellenőrzése oldal feletti szerkeszthető tartalom nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Tartalom legördülő menünél a Megrendelés ellenőrzés oldal teteje opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_top_disp %} .....

{% endif %} custom_content_top A megrendelés ellenőrzése oldal feletti szerkeszthető tartalmat adja vissza.

{{ custom_content_top }} custom_content_bottom_disp Csak akkor igaz a feltétel, ha a megrendelés ellenőrzése oldal alatti szerkeszthető tartalom nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Tartalom legördülő menünél a Megrendelés ellenőrzés oldal alja opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_bottom_disp %} .....

{% endif %} custom_content_bottom A megrendelés ellenőrzése oldal alatti szerkeszthető tartalmat adja vissza.

{{ custom_content_bottom }} shipping_method_id A kiválasztott szállítási mód azonosítóját adja vissza.

{{ shipping_method_id }} payment_method_id A kiválasztott fizetési mód azonosítóját adja vissza.

{{ payment_method_id }} orderflow A megrendelési folyamat részt adja vissza egyben.

A folyamatjelző a Beágyazott elemek > Megrendelés lépései sablon szerint jelenik meg.

{{ orderflow }} script Az ellenőrzés oldal működéséhez szükséges szkriptet adja vissza.

{{ script }} form Az ellenőrzés oldal működéséhez szükséges form elemet adja vissza.

{{ form }} stock_alert_disp Csak akkor igaz a feltétel, ha be van kapcsolva a hosszabb szállítási időre figyelmeztetés funkció.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Működés lapfül Kosár szekciójában lévő Figyelmeztetés hosszabb szállítási időre a kosár oldalon, ha valamely termék nincs raktáron kapcsolóval lehet ki- és bekapcsolni.

{% if stock_alert_disp %} .....

{% endif %} reg_url A regisztráció/adatmódosítás oldalra mutató link URL-t adja vissza.

{{ reg_url }} cart_url A kosár oldalra mutató link URL-t adja vissza.

{{ cart_url }} order_methods_url A fizetés és szállítás oldalra mutató link URL-t adja vissza.

{{ order_methods_url }} contact_username_title A kapcsolattartó felhasználónév mező címkéjét adja vissza.

Ez a szöveg a bejelentkezési mód beállításától függ, amit a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Belépés szekciójában található Belépés típusa beállítással lehet módosítani.

{{ contact_username_title }} E-mail | F.név contact_name A kapcsolattartó nevét adja vissza.

{{ contact_name }} contact_username A kapcsolattartó felhasználónevét adja vissza.

Ez egy tényleges felhasználónév vagy email cím lehet a beállítástól függően, amit a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Belépés szekciójában található Belépés típusa beállítással lehet módosítani.

{{ contact_username }} contact_phone_disp Csak akkor igaz a feltétel, ha van megadva kapcsolattartói telefonszám.

{% if contact_phone_disp %} .....

{% endif %} contact_phone A megadott kapcsolattartói telefonszámot adja vissza.

{{ contact_phone }} contact_mobile_disp Csak akkor igaz a feltétel, ha van megadva kapcsolattartói mobiltelefonszám.

{% if contact_mobile_disp %} .....

{% endif %} contact_mobile A megadott kapcsolattartói mobiltelefonszámot adja vissza.

{{ contact_mobile }} [billing|shipping]_name A számlázási/szállítási nevet adja vissza.

{{ billing_name }} [billing|shipping]_country_disp Csak akkor igaz a feltétel, ha a számlázásnál/szállításnál van megadott ország.

{% if billing_country_disp %} .....

{% endif %} [billing|shipping]_country A megrendeléshez tartozó számlázási/szállítási országot adja vissza.

{{ billing_country }} [billing|shipping]_zip_disp Csak akkor igaz a feltétel, ha a számlázásnál/szállításnál megadásra került az irányítószám.

{% if billing_zip_disp %} .....

{% endif %} [billing|shipping]_zip A megrendeléshez tartozó számlázási/szállítási irányítószámot adja vissza.

{{ billing_zip }} [billing|shipping]_county_disp Csak akkor igaz a feltétel, ha a számlázásnál/szállításnál megadásra került a régió/megye.

{% if billing_county_disp %} .....

{% endif %} [billing|shipping]_county_title A számlázási/szállítási régió/megye címke feliratát adja vissza.

{{ billing_county_title }} [billing|shipping]_county A megrendeléshez tartozó számlázási/szállítási régiót/megyét adja vissza.

{{ billing_county }} [billing|shipping]_city A megrendeléshez tartozó számlázási/szállítási várost adja vissza.

{{ billing_city }} [billing|shipping]_street A megrendeléshez tartozó számlázási/szállítási utcát adja vissza.

{{ billing_street }} recipient_name_disp Csak akkor igaz a feltétel, ha a megrendelésnél megjelenik átvevői név.

Ez abban az esetben igaz, ha csomagpontos szállítási módról van szó és adminisztrátori felületen be van kapcsolva ennek a megjelenése.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Regisztráció szekciójában lévő Átvételi pont választása esetén mely regisztrációnál megadott adat legyen az átvevő neveként rögzítve beállítással lehet módosítani.

{% if recipient_name_disp %} .....

{% endif %} recipient_name A megrendeléshez tartozó átvevő nevet adja vissza.

{{ recipient_name }} vat_disp Csak akkor igaz a feltétel, ha megadásra került adószám.

{% if vat_disp %} .....

{% endif %} vat_number A megrendeléshez tartozó adószámot adja vissza.

{{ vat_number }} eu_vat_disp Csak akkor igaz a feltétel, ha megadásra került közösségi (EU) adószám.

{% if eu_vat_disp %} .....

{% endif %} eu_vat_number A megrendeléshez tartozó közösségi (EU) adószámot adja vissza.

{{ eu_vat_number }} customer_params_disp Csak akkor igaz a feltétel, ha vannak vásárlói paraméterek megadva.

{% if customer_params_disp %} .....

{% endif %} customer_params A vásárlói paraméterek tömbjét adja vissza.

{% for param in customer_params %} .....

{% endfor %} param.id Az adott vásárlói paraméter azonosítóját adja vissza.

{{ param.id}} param.title Az adott vásárlói paraméter nevét adja vissza.

{{ param.title }} param.value Az adott vásárlói paraméter értékét adja vissza.

{{ param.value }} price_net_disp Csak akkor igaz a feltétel, ha engedélyezve van a nettó ár megjelenítése kosár oldalon.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Marketing lapfül További beállítások szekciójában lévő A vásárlási folyamatban a NETTÓ árak is megjelenjenek kapcsolóval lehet ki- és bekapcsolni.

{% if price_net_disp %} .....

{% endif %} products A megrendelésben szereplő termékek tömbjét adja vissza.

Itt nem csak tényleges termékekre kell gondolni, termékként szerepelnek az ajándékok, kedvezmények, plusz szolgáltatások is.

Így előfordulhatnak olyan mezők, amelyek csak a valós termékeknél vannak értelmezve, azaz nem jelennek meg minden elemnél.

{% for product in products %} .....

{% endfor %} product.img_exists Csak akkor igaz a feltétel, ha van feltöltve kép a termékhez és a képek generálásához szükséges értékeket megadja.

Ezek a img_maxwidth és img_maxheight back-end változók, amelyek nélkül a termékkép nem generálódik le és nem lesz látható.

{{ backvar(img_maxwidth,150) }} {{ backvar(img_maxheight,150) }} .....

{% if product.img_exists %} .....

{% endif %} product.url Az adott termék részletek oldalára mutató link URL-t adja vissza.

Itt a kép mérete a változókban megadott maximális méretek szerint alakul.

{{ product.url }} product.type Az adott termék típusát adja vissza.

Ez abban az esetben lényeges, ha nem valós termékről van szó, ennek segítségével lehet közöttük különbséget tenni.

{{ product.type }} product.sku Az adott termék cikkszámát adja vissza.

{{ product.sku }} product.name Az adott termék nevét adja vissza.

{{ product.name }} product.img_url Az adott termék képének forrás URL-t adja vissza.

Alapértelmezetten nem ad vissza értéket, szükséges megadni a maximális szélességet és maximális magasságot a img_maxwidth és img_maxheight back-end változók segítségével.

{{ backvar(img_maxwidth,140) }} {{ backvar(img_maxheight,140) }} ...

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

Ezt a Beállítások / Termék beállítások / Termék paraméterek menüpont alatt az adott paraméter Módosít gombjára kattintva a Itt is megjelenjen beállításnál a Vásárló számára (vásárló profil, megrendelési folyamat) érték bejelölésével lehet módosítani.

{% if product.params_disp %} .....

{% endif %} product.params Az adott termék kosár oldalon megjelenő paramétereinek a tömbjét adja vissza.

{% for param in product.params %} .....

{% endfor %} param.id Az adott paraméter azonosítóját adja vissza.

{{ param.id }} param.title Az adott paraméter nevét adja vissza.

{{ param.title }} param.value Az adott paraméter értékét adja vissza.

{{ param.value }} product.price_net Az adott termék nettó árát adja vissza.

{{ product.price_net }} product.price_gross Az adott termék bruttó árát adja vissza.

{{ product.price_gross }} product.qty Az adott termék mennyiségét adja vissza.

{{ product.qty }} product.unit Az adott termékhez tartozó mennyiségi egységet adja vissza.

{{ product.unit }} product.total_price Az adott termékhez tartozó teljes árat adja vissza, mely beállítástól függően nettó vagy bruttó érték is lehet.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Működés lapfül Kosár szekciójában az A kosárban az összesítésnél melyik ár jelenjen meg beállítással lehet módosítani.

{{ product.total_price }} product.total_price_net Az adott termékhez tartozó teljes nettó árat adja vissza.

{{ product.total_price_net }} product.total_price_gross Az adott termékhez tartozó teljes bruttó árat adja vissza.

{{ product.total_price_gross }} product.point_disp Csak akkor igaz a feltétel, ha az adott termék vásárlása után jár pont a pontgyűjtő számlára.

{% if product.point_disp %} .....

{% endif %} product.point_amount Az adott termék vásárlása után járó pontokat adja vissza.

{{ product.point_amount }} product.point_value Az adott termék vásárlása után járó pontok mennyiségét adja vissza.

{{ product.point_value }} product.point_unit Az adott termék vásárlása után járó pontok mértékegységét adja vissza.

{{ product.point_unit }} total_price_net A teljes nettó összeget adja vissza, mely nem tartalmazza még a kedvezményeket és a szállítási költséget.

{{ total_price_net }} total_price_gross A teljes bruttó összeget adja vissza, mely nem tartalmazza még a kedvezményeket és a szállítási költséget.

{{ total_price_gross }} total_discount_amount_disp Csak akkor igaz a feltétel, ha van összegszerű kedvezmény a kosáron.

{% if total_discount_amount_disp %} .....

{% endif %} total_discount_amount Az összegszerű kedvezmény összegét adja vissza.

{{ total_discount_amount }} total_discount_amount_without_sign Az összegszerű kedvezmény összegét adja vissza előjel nélkül.

{{ total_discount_amount_without_sign }} total_discount_percent_disp Csak akkor igaz a feltétel, ha van százalékos kedvezmény a kosáron.

{% if total_discount_percent_disp %} .....

{% endif %} total_discount_percent_value A százalékos kedvezmény mértékét adja vissza.

{{ total_discount_percent_value }} total_discount_percent_price A százalékos kedvezmény összegét adja vissza.

{{ total_discount_percent_price }} total_discount_percent_price_without_sign A százalékos kedvezmény összegét adja vissza előjel nélkül.

{{ total_discount_percent_price_without_sign }} coupon_disp Csak akkor igaz a feltétel, ha a megrendelésnél lett megadva kuponkód.

{% if coupon_disp %} .....

{% endif %} coupon_id A megrendeléshez tartozó kuponkódot adja vissza.

{{ coupon_id }} total_save_disp Csak akkor igaz a feltétel, ha a megrendelés kapcsán van bármilyen nemű megtakarítás.

{% if total_save_disp %} .....

{% endif %} total_save_net A megrendeléshez tartozó megtakarítások nettó összegét adja vissza.

{{ total_save_net }} total_save_gross A megrendeléshez tartozó megtakarítások bruttó összegét adja vissza.

{{ total_save_gross }} shipping_cost_disp Csak akkor igaz a feltétel, ha be van kapcsolva a kosár oldalon a szállítási költség kijelzése.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Kosár oldal szekciójában lévő Szállítási költség megjelenjen a kosárban beállítással lehet módosítani.

{% if shipping_cost_disp %} .....

{% endif %} shipping_cost Az alapértelmezett vagy korábban kiválasztott szállítási módhoz tartozó szállítási költséget adja vissza.

{{ shipping_cost }} other_cost_disp Csak akkor igaz a feltétel, ha legalább egy költségvonzattal rendelkező megrendelés paraméter ki lett választva.

{% if other_cost_disp %} .....

{% endif %} other_cost A kiválasztott, költségvonzattal rendelkező megrendelés paraméterek összköltségét adja vissza.

{{ other_cost }} total_price A megrendelés végösszegét adja vissza.

{{ total_price }} used_points_disp Csak akkor igaz a feltétel, ha a megrendelés során felhasználásra kerül pont a pontgyűjtő számláról.

{% if used_points_disp %} .....

{% endif %} used_points_value A felhasznált pontok mennyiségét adja vissza.

{{ used_points_value }} handling_price_disp Csak akkor igaz a feltétel, ha a megrendeléshez tartozik kezelési költség.

{% if handling_price_disp %} .....

{% endif %} handling_price A megrendeléshez tartozó kezelési költséget adja vissza.

{{ handling_price }} total_points_disp Csak akkor igaz a feltétel, ha jár pont a gyűjtőszámlára a megrendelés után.

{% if total_points_disp %} .....

{% endif %} total_points A megrendelés után járó pontok számát adja vissza.

{{ total_points }} [payment|shipping]_method_name A kiválasztott fizetési/szállítási mód nevét adja vissza.

{{ payment_method_name }} [payment|shipping]_method_logo_disp Csak akkor igaz a feltétel, ha a kiválasztott fizetési/szállítási módhoz tartozik logó.

{% if payment_method_logo_disp %} .....

{% endif %} [payment|shipping]_method_logo_img_url A kiválasztott fizetési/szállítási mód logójának forrás URL-t adja vissza.

{{ payment_method_logo_img_url }} payment_method_logo_alt A kiválasztott fizetési mód logójának alt attribútum értékét adja vissza.

{{ payment_method_logo_alt }} payment_method_logo_link_target A kiválasztott fizetési mód logóján lévő link target attribútum értékét adja vissza.

{{ payment_method_logo_link_target }} payment_method_logo_link_disp Csak akkor igaz a feltétel, ha a kiválasztott fizetési módhoz tartozó logónak van linkje.

{% if payment_method_logo_link_disp %} .....

{% endif %} payment_method_logo_link_url A kiválasztott fizetési mód logójához tartozó link URL-t adja vissza.

{{ payment_method_logo_link_url }} order_params_disp Csak akkor igaz a feltétel, ha vannak megadva megrendelés paraméterek.

{% if order_params_disp %} .....

{% endif %} order_params A megrendelés paraméterek tömbjét adja vissza.

{% for param in order_params %} .....

{% endfor %} param.id Az adott megrendelés paraméter azonosítóját adja vissza.

{{ param.id}} param.title Az adott megrendelés paraméter nevét adja vissza.

{{ param.title }} param.value Az adott megrendelés paraméter értékét adja vissza.

{{ param.value }} comment_form_start A megjegyzések megadásához szükséges form elem nyitó tag-et adja vissza.

{{ comment_form_start }} comment_form_end A megjegyzések megadásához szükséges form elem lezáró tag-et adja vissza.

{{ comment_form_end }} comment_fixed_length_disp Csak akkor igaz a feltétel, ha a megjegyzésnek fix karakterhossz van megadva.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Fizetés, szállítás, ellenőrzés szekciójában a Vásárló által megadható megjegyzés maximális hossza beállításhoz tartozó beviteli mezőben lehet megadni.

{% if comment_fixed_length_disp %} .....

{% endif %} comment_input_max_length A megjegyzés fix karakterhosszának a számát adja vissza.

{{ comment_input_max_length }} shipping_comment_disp Csak akkor igaz a feltétel, ha a szállítói megjegyzés funkció be van kapcsolva az áruházban.

Ezt a funkciót a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Adatok megadása szekciójában lévő A vásárló a szállító számára külön megjegyzést adhat meg kapcsolóval lehet aktiválni.

{% if shipping_comment_disp %} .....

{% endif %} shipping_comment_fixed_length_disp Csak akkor igaz a feltétel, ha a szállítói megjegyzésnek fix karakterhossz van megadva.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Fizetés, szállítás, ellenőrzés szekciójában a Vásárló által megadható szállítói megjegyzés maximális hossza beállításhoz tartozó beviteli mezőben lehet megadni.

{% if shipping_comment_fixed_length_disp %} .....

{% endif %} shipping_comment_input_max_length A szállítói megjegyzés fix karakterhosszának a számát adja vissza.

{{ shipping_comment_input_max_length }} terms_disp Csak akkor igaz a feltétel, ha el kell fogadni az adatvédelmi tájékoztatót.

Az adatvédelmi tájékoztató elfogadására vonatkozó beállítást a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Fizetés, szállítás, ellenőrzés szekciójában lévő Megrendelés során az áruház szabályzatának elfogadása opciónál találod.

{% if terms_disp %} .....

{% endif %} terms_checkbox_disp Csak akkor igaz a feltétel, ha jelölőnégyzettel kell elfogadni az adatvédelmi tájékoztatót.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Fizetés, szállítás, ellenőrzés szekciójában lévő Megrendelés során az áruház szabályzatának elfogadása beállítás Egy jelölő négyzetet külön be kell X-elnie a vásárlónak az elfogadáshoz jelölőnégyzetével lehet befolyásolni.

{% if terms_checkbox_disp %} .....

{% endif %} terms_checked Csak akkor igaz a feltétel, ha az adatvédelmi tájékoztatóhoz tartozó jelölőnégyzet be van jelölve.

{% if terms_checked %} .....

{% endif %} button_next_text A megrendelés folytatása gomb feliratát adja vissza.

{{ button_next_text }} retargeting_div_checkout_disp Csak akkor igaz a feltétel, ha a Retargeting külső marketing rendszer be van kapcsolva az áruházban és a beállításainál a Válaszd ki mely oldalakat szeretnéd egyedivé tenni résznél a Megrendelési folyamat be van jelölve.

A funkciót a Marketing / Külső marketing rendszerek menüpont alatt a Retargeting sorában megjelenő Hozzáad gombra kattintva majd a működéséhez szükséges adatokat megadva lehet kezelni.

{% if retargeting_div_checkout_disp %} .....

{% endif %} retargeting_div_checkout A Retargeting működéséhez szükséges div tag-et adja vissza.

{{ retargeting_div_checkout }} payment_method_use_recurring_with_saved_card Csak akkor igaz a feltétel, ha a kiválasztott fizetési mód recurring típusú és a korábban hozzárendelt tárolt kártyával adta le a rendelést a vásárló.

{% if payment_method_use_recurring_with_saved_card %} .....

{% endif %} payment_method_use_recurring Csak akkor igaz a feltétel, ha a kiválasztott fizetési mód recurring típusú és bejelölte, hogy tárolni szertné a kártyát a megrendelés során.

{% if payment_method_use_recurring %} .....

{% endif %} payment_method_use_oneclick_with_saved_card Csak akkor igaz a feltétel, ha a kiválasztott fizetési mód oneclick típusú és a korábban hozzárendelt tárolt kártyával adta le a rendelést a vásárló.

{% if payment_method_use_oneclick_with_saved_card %} .....

{% endif %} payment_method_use_oneclick Csak akkor igaz a feltétel, ha a kiválasztott fizetési mód oneclick típusú és bejelölte, hogy tárolni szertné a kártyát a megrendelés során.

{% if payment_method_use_oneclick %} .....

{% endif %} payment_method_use_oneclick_checkbox Csak akkor igaz a feltétel, ha a kiválasztott fizetési mód oneclick típusú és tartozik hozzá a használatát vezérlő jelölőnégyzet.

{% if payment_method_use_oneclick_checkbox %} .....

{% endif %} payment_method_use_oneclick_pass Csak akkor igaz a feltétel, ha a kiválasztott fizetési mód oneclick típusú és tartozik hozzá egy jelszó beviteli mező.

{% if payment_method_use_oneclick_pass %} .....

{% endif %} payment_method_oneclick_pass_required Csak akkor igaz a feltétel, ha a kiválasztott fizetési mód oneclick típusú és a hozzá jelszó beviteli mező kitöltése kötelező.

{% if payment_method_oneclick_pass_required %} .....

{% endif %} product.subscription_period_disp Csak akkor igaz a feltétel, ha az adott termék előfizetésként lett kosárba helyezve.

{% if product.subscription_period_disp %} .....

{% endif %} product.subscription_period Az adott előfizetésként szereplő termék ciklusának hosszát adja vissza napokban.

{{ product.subscription_period }} text.daily A naponta címke feliratát adja vissza.

{{ text.daily }} naponta text.chosen_period A választott előfizetési ciklus szövegét adja vissza.

{{ text.chosen_period }} Választott előfizetési ciklus: text.oneclick_password A kártyatitok mező feliratát adja vissza.

{{ text.oneclick_password }} Kártyához tartozó jelszó (kártyatitok) text.oneclick_store_card_data A kártyatárolást vezérlő jelölőnégyzet szövegét adja vissza, oneclick típusú fizetési mód esetén.

{{ text.oneclick_store_card_data }} Eltárolom a kártyaadataimat.

text.oneclick_option_used_with_saved_card A oneclick fizetés esetén megjelenített szöveg, ami jelzi, hogy korábban tárolt bankkártyával történt.

{{ text.oneclick_option_used_with_saved_card }} Bankkártyás fizetés, korábban tárolt kártyával.

text.recurring_option_used_with_saved_card A recurring fizetés esetén megjelenített szöveg, ami jelzi, hogy korábban tárolt bankkártyával történt.

{{ text.recurring_option_used_with_saved_card }} Bankkártyás fizetés, korábban tárolt kártyával.

text.oneclick_option_used_and_card_stored A oneclick fizetés esetén megjelenített szöveg, ami jelzi, hogy bankkártyás a fizetés és a kártya tárolásra kerül.

{{ text.oneclick_option_used_and_card_stored }} Bankkártyás fizetés és a kártya eltárolása.

text.recurring_option_used_and_card_stored A recurring fizetés esetén megjelenített szöveg, ami jelzi, hogy bankkártyás a fizetés és a kártya tárolásra kerül.

{{ text.recurring_option_used_and_card_stored }} Bankkártyás fizetés és a kártya eltárolása.

text.contact_data A kapcsolattartó adatok szekció feliratát adja vissza.

{{ text.contact_data }} Kapcsolattartó adatai text.button_modify A módosítás gomb feliratát adja vissza.

{{ text.button_modify }} Módosít text.name A név címke feliratát adja vissza.

{{ text.name }} Név text.phone_number A telefonszám címke feliratát adja vissza.

{{ text.phone_number }} Telefonszám text.mobile_phone_number A mobiltelefonszám címke feliratát adja vissza.

{{ text.mobile_phone_number }} Mobilszám text.billing_data A számlázási adatok szekció feliratát adja vissza.

{{ text.billing_data }} Számlázási adatok text.name A szállítási/számlázási név címke feliratát adja vissza.

{{ text.name }} Név text.country Az ország címke feliratát adja vissza.

{{ text.country }} Ország text.zip_code Az irányítószám címke feliratát adja vissza.

{{ text.zip_code }} Irányítószám text.city A város címke feliratát adja vissza.

{{ text.city }} Település text.street_address Az utca címke feliratát adja vissza.

{{ text.street_address }} Utca, házszám text.shipping_data A szállítási adatok szekció feliratát adja vissza.

{{ text.shipping_data }} Szállítási adatok text.recipient_name Az átvevő neve címke feliratát adja vissza.

{{ text.recipient_name }} Átvevő neve text.company_vat_number Az adószám címke feliratát adja vissza.

{{ text.company_vat_number }} Cég esetén adószám text.eu_vat_number A közösségi adószám címke feliratát adja vissza.

{{ text.eu_vat_number }} EU adószám text.ordered_products A terméklista szekció feliratát adja vissza.

{{ text.ordered_products }} Megrendelt termékek text.product_name A megnevezés címke feliratát adja vissza.

{{ text.product_name }} Megnevezés text.net A nettó címke feliratát adja vissza.

{{ text.net }} Nettó text.gross A bruttó címke feliratát adja vissza.

{{ text.gross }} Bruttó text.quantity A mennyiség címke feliratát adja vissza.

{{ text.quantity }} Mennyiség text.total_amount Az összesen címke feliratát adja vissza.

{{ text.total_amount }} Összesen text.total_net A nettó összegzés címke feliratát adja vissza.

{{ text.total_net }} Összesen (nettó) text.total_gross A bruttó összegzés címke feliratát adja vissza.

{{ text.shop_cart.total_gross }} Összesen (bruttó) text.discount A kedvezmény címke feliratát adja vissza.

{{ text.discount }} Kedvezmény text.shipping_cost A szállítási költség címke feliratát adja vissza.

{{ text.shipping_cost }} Szállítási költség text.discount_amount Az összegszerű kedvezmény címke feliratát adja vissza.

{{ text.discount_amount }} Kedvezmény (összeg szerű) text.saving A megtakarítás címke feliratát adja vissza.

{{ text.saving }} Megtakarítás text.coupon_code A kuponkód mező feliratát adja vissza.

{{ text.coupon_code }} Kuponkód text.total_price A végösszeg címke feliratát adja vissza.

{{ text.total_price }} Végösszeg text.plus_service A plusz szolgáltatás tétel feliratát adja vissza.

{{ text.plus_service }} Plusz szolgáltatás text.order_summary Az összegző rész feliratát adja vissza.

{{ text.order_summary }} Megrendelés összegzés text.note A megjegyzés mező címkéjének a feliratát adja vissza.

{{ text.note }} Megjegyzés text.note_for_shipping A szállítói megjegyzés mező címkéjének a feliratát adja vissza.

{{ text.note_for_shipping }} Megjegyzés a szállító számára text.handling_price A kezelési költség címke feliratát adja vissza.

{{ text.handling_price }} Fizetéssel kapcsolatos kezelési költség text.points_for_purchase A vásárlás után járó pontok címke feliratát adja vissza.

{{ text.points_for_purchase }} A vásárlás után járó pontok text.payment_method A fizetési mód címke feliratát adja vissza.

{{ text.payment_method }} Fizetési mód text.shipping_method A szállítási mód címke feliratát adja vissza.

{{ text.shipping_method }} Szállítási mód text.other_order_data Az egyéb megrendelés adatok szekció feliratát adja vissza.

{{ text.other_order_data }} Egyéb megrendelés adatok text.accept_terms Az ÁSZF és adatvédelmi tájékoztató elfogadásához kapcsolódó szöveget adja vissza.

{{ text.accept_terms }} Elfogadom az Általános szerződési feltételeket és az Adatkezelési tájékoztatót.

text.accept_have_to_pay A költségek tudomásul vételének feliratát adja vissza.

{{ text.accept_have_to_pay }} Tudomásul veszem, hogy a megrendelés elküldése fizetési kötelezettséggel jár.

text.button_back A vissza gomb feliratát adja vissza.

{{ text.button_back }} Vissza text.other_customer_data Az egyéb vásárlói adatok szekció feliratát adja vissza.

{{ text.other_customer_data }} Egyéb vásárló adatok text.price Az ár címke feliratát adja vissza.

{{ text.price }} Ár text.payment_status A fizetés állapota címke feliratát adja vissza.

{{ text.payment_status }} Fizetés állapota text.error_required A kötelező feliratot adja vissza.

{{ text.error_required }} Kötelező!

---

*Original source: [https://unas.hu/tudastar/design/megrendeles-ellenorzes-oldaltartalom](https://unas.hu/tudastar/design/megrendeles-ellenorzes-oldaltartalom)*
