# Megrendelés: fizetés és szállítás oldaltartalom

> **Source:** https://unas.hu/tudastar/design/megrendeles-fizetes-es-szallitas-oldaltartalom  
> **Crawled:** 2025-09-17T08:13:07.833Z

---

Megrendelés: fizetés és szállítás oldaltartalom A fizetés és szállítás oldalon tud a vásárló a megrendelési folyamat során fizetési és szállítási módot választani.

A sablonhoz tartozó fájl: content_order_methods_1.html custom_content_top_disp Csak akkor igaz a feltétel, ha a fizetés és szállítás oldal feletti szerkeszthető tartalom nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Tartalom legördülő menünél a Szállítási és fizetési módok kiválasztás teteje opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_top_disp %} .....

{% endif %} custom_content_top A fizetés és szállítás oldal feletti szerkeszthető tartalmat adja vissza.

{{ custom_content_top }} custom_content_bottom_disp Csak akkor igaz a feltétel, ha a fizetés és szállítás oldal alatti szerkeszthető tartalom nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Tartalom legördülő menünél a Szállítási és fizetési módok kiválasztás alja opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_bottom_disp %} .....

{% endif %} custom_content_bottom A fizetés és szállítás oldal alatti szerkeszthető tartalmat adja vissza.

{{ custom_content_bottom }} form_start A fizetés és szállítás oldal működéséhez szükséges form nyitó tag-et adja vissza.

{{ form_start }} form_end A fizetés és szállítás oldal működéséhez szükséges form lezáró tag-et adja vissza.

{{ form_end }} money_type Az áruházban aktuálisan beállított pénznemet adja vissza.

{{ money_type }} orderflow A megrendelésfolyamat részt adja vissza egyben.

A folyamatjelző a Beágyazott elemek > Megrendelés lépései sablon szerint jelenik meg.

{{ orderflow }} payment_spec Az alapértelmezett (első helyen szereplő) vagy korábban kiválasztott speciális fizetési mód azonosítóját adja vissza.

Ez a mező csak speciális fizetési mód esetén van értelmezve.

{{ payment_spec }} shipping_spec Az alapértelmezett (első helyen szereplő) vagy korábban kiválasztott speciális szállítási mód azonosítóját adja vissza.

Ez a mező csak speciális szállítási mód esetén van értelmezve.

{{ shipping_spec }} [primary|secondary]_disp Csak akkor igaz a feltétel, ha van elsődleges/másodlagos szállítási/fizetési mód a rendszerben megadva.

{% if primary_disp %} .....

{% endif %} [primary|secondary]_title Az elsődleges/másodlagos szállítási/fizetési mód címét adja vissza.

{{ primary_title }} [primary|secondary]_type Az elsődleges/másodlagos szállítási/fizetési mód típusát adja vissza.

{{ primary_type }} billing | shipping [primary|secondary]_methods Az elsődleges/másodlagos szállítási/fizetési módok tömbjét adja vissza.

{% for method in primary_methods %} .....

{% endfor %} method.outer_id Az adott szállítási/fizetési mód külső azonosítóját adja meg, ami a működéshez szükséges.

{{ method.outer_id }} method.radio_id Az adott szállítási/fizetési módhoz tartozó rádiógomb azonosítóját adja vissza.

{{ method.radio_id }} method.radio_value Az adott szállítási/fizetési módhoz tartozó rádiógomb értékét adja vissza.

{{ method.radio_value }} method.radio_rel_spec Az adott szállítási/fizetési módhoz tartozó rádiógomb rel_spec attribútum értékét adja vissza.

{{ method.radio_rel_spec }} method.radio_rel_connect Az adott szállítási/fizetési módhoz tartozó rádiógomb rel_connect attribútum értékét adja vissza.

{{ method.radio_rel_connect }} method.radio_checked Csak akkor igaz a feltétel, ha az adott szállítási/fizetési módhoz tartozó rádiógomb van kiválasztva.

{% if method.radio_checked %} .....

{% endif %} method.radio_onclick_value Az adott szállítási/fizetési módhoz tartozó rádiógomb onclick attribútum értékét adja vissza.

{{ method.radio_onclick_value }} method.radio_rel_type Az adott fizetési módhoz tartozó rádiógomb rel_type attribútum értékét adja vissza.

Ez csak a fizetési módoknál van értelmezve.

{{ method.radio_rel_type }} method.radio_rel_online Az adott fizetési módhoz tartozó rádiógomb rel_online attribútum értékét adja vissza.

Ez csak a fizetési módoknál van értelmezve.

{{ method.radio_rel_online }} method.radio_rel_checkout_direct Az adott fizetési módhoz tartozó rádiógomb rel_checkout_direct attribútum értékét adja vissza.

Ez csak a fizetési módoknál van értelmezve.

{{ method.radio_rel_checkout_direct }} method.name Az adott szállítási/fizetési mód nevét adja vissza.

{{ method.name }} method.details_disp Csak akkor igaz a feltétel, ha az adott szállítási/fizetési módnak vannak részletei.

{% if method.details_disp %} .....

{% endif %} method.details Az adott szállítási/fizetési mód részleteit adja vissza.

{{ method.details }} method.link_disp Csak akkor igaz a feltétel, ha az adott szállítási/fizetési módhoz tartozik link.

{% if method.link_disp %} .....

{% endif %} method.link_url Az adott szállítási/fizetési módhoz tartozó link URL-t adja vissza.

{{ method.link_url }} method.link_alt Az adott szállítási/fizetési módhoz tartozó link alt attribútum értékét adja vissza.

{{ method.link_alt }} method.link_target Az adott szállítási/fizetési módhoz tartozó link target attribútum értékét adja vissza.

{{ method.link_target }} method.link_text Az adott szállítási/fizetési módhoz tartozó link szövegét adja vissza.

{{ method.link_text }} method.logo_disp Csak akkor igaz a feltétel, ha az adott szállítási/fizetési módhoz tartozik logó.

{% if method.logo_disp %} .....

{% endif %} method.logo_link_disp Csak akkor igaz a feltétel, ha az adott szállítási/fizetési módhoz tartozó logónak van linkje.

{% if method.logo_link_disp %} .....

{% endif %} method.logo_link_url Az adott szállítási/fizetési módhoz tartozó logó link URL-t adja vissza.

{{ method.logo_link_url }} method.logo_alt Az adott szállítási/fizetési módhoz tartozó logó alt attribútum értékét adja vissza.

{{ method.logo_alt }} method.logo_link_target Az adott szállítási/fizetési módhoz tartozó logó link target attribútum értékét adja vissza.

{{ method.logo_link_target }} method.logo_img_url Az adott szállítási/fizetési módhoz tartozó logó forrás URL-t adja vissza.

{{ method.logo_img_url }} method.delivery_point_disp Csak akkor igaz a feltétel, ha az adott szállítási módhoz tartozik átvételi pont.

Ez csak a szállítási módoknál van értelmezve.

{% if method.delivery_point_disp %} .....

{% endif %} method.delivery_point_script Az adott szállítási módhoz tartozó átvételi pont szkriptet adja vissza.

Ez csak a szállítási módoknál van értelmezve.

{{ method.delivery_point_script }} method.delivery_point_map_disp Csak akkor igaz a feltétel, ha az adott szállítási módnál be van kapcsolva a térkép widget megjelenítése.

Ez csak olyan szállítási módoknál van értelmezve, ahol átvételi pont van meghatározva.

A funkciót a Beállítások / Fizetés, Szállítás, Logisztika / Szállítási módok menüpont alatt az adott átvételi pontokkal rendelkező szállítási mód szerkesztésénél a Térképes átvételi pont választási lehetőség kapcsolóval van lehetőséged ki- és bekapcsolni.

{% if method.delivery_point_map_disp %} .....

{% endif %} method.delivery_point_map_widget_onclick_value Az adott szállítási módhoz tartozó térkép widget onclick attribútum értékét adja vissza.

Ez csak a szállítási módoknál van értelmezve.

{{ method.delivery_point_map_widget_onclick_value }} method.delivery_point_type_multi Csak akkor igaz a feltétel, ha az adott szállítási módhoz több legördülő menü tartozik, amellyel ki lehet választani az országot, megyét, várost, stb.

Ez csak a szállítási módoknál van értelmezve.

{% if method.delivery_point_type_multi %} .....

{% endif %} method.delivery_point_select_[1|2|3|4|5]_disp Csak akkor igaz a feltétel, ha az adott szállítási módhoz tartozó [1.|2.|3.|4.|5.] szintű legördülő menüje látható.

Ez csak a szállítási módoknál van értelmezve.

{% if method.delivery_point_select_1_disp %} .....

{% endif %} method.delivery_point_select_[1|2|3|4|5] Az adott szállítási módhoz tartozó [1.|2.|3.|4.|5.] szintű legördülő menüjét adja vissza.

Ez csak a szállítási módoknál van értelmezve.

{{ method.delivery_point_select_1 }} method.delivery_options Az adott szállítási mód átvételi pontjainak a tömbjét adja vissza.

Ez csak az olyan szállítási módoknál van értelmezve, ahol egy szintű legördülő menüből lehet választani.

{% for option in method.delivery_options %} .....

{% endfor %} option.value Az adott átvételi pont értékét adja vissza.

{{ option.value }} option.selected Csak akkor igaz a feltétel, ha az adott átvételi pont van kiválasztva.

{% if option.selected %} .....

{% endif %} option.name Az adott átvételi pont nevét adja vissza.

{{ option.name }} method.delivery_point_single_onchange_value Az adott szállítási módhoz tartozó egy szintű legördülő menü onchange attribútumának értékét adja vissza.

Ez csak a szállítási módoknál van értelmezve.

{{ method.delivery_point_single_onchange_value }} method.delivery_point_single_only_one_option Csak akkor igaz a feltétel, ha az adott szállítási módhoz csak egy átvételi pont tartozik, így a legördülőben csak ez az egy érték fog szerepelni.

{% if method.delivery_point_single_only_one_option %} .....

{% endif %} method.delivery_point_info_disp Csak akkor igaz a feltétel, ha az adott szállítási mód átvételi pontjához tartozik információ.

Ez csak a szállítási módoknál van értelmezve.

{% if method.delivery_point_info_disp %} .....

{% endif %} method.delivery_point_info Az adott szállítási/fizetési mód átvételi pontjához tartozó információt adja vissza.

Ez csak a szállítási módoknál van értelmezve.

{{ method.delivery_point_info }} method.shipping_cost Az adott szállítási módhoz tartozó költséget adja vissza.

Ez csak a szállítási módoknál van értelmezve.

{{ method.shipping_cost }} method.shipping_cost_raw Az adott szállítási módhoz tartozó költséget adja vissza, csak a számértéket, hogy azzal szkript tudjon dolgozni.

Ez csak a szállítási módoknál van értelmezve.

{{ method.shipping_cost_raw }} method.use_recurring_checkbox Csak akkor igaz a feltétel, ha az adott fizetési mód recurring típusú.

{% if method.use_recurring_checkbox %} .....

{% endif %} method.use_recurring_checked Csak akkor igaz a feltétel, ha az adott fizetési mód recurring használatát vezérlő jelölőnégyzete be van jelölve.

{% if method.use_recurring_checked %} .....

{% endif %} method.use_oneclick_checkbox Csak akkor igaz a feltétel, ha az adott fizetési mód oneclick típusú és tartozik hozzá a használatát vezérlő jelölőnégyzet.

{% if method.use_oneclick_checkbox %} .....

{% endif %} method.use_oneclick_checked Csak akkor igaz a feltétel, ha az adott fizetési mód oneclick típusú és a hozzá tartozó jelölőnégyzet be van jelölve.

{% if method.use_oneclick_checked %} .....

{% endif %} method.use_oneclick_pass Csak akkor igaz a feltétel, ha az adott fizetési mód oneclick típusú és tartozik hozzá egy jelszó beviteli mező.

{% if method.use_oneclick_pass %} .....

{% endif %} method.oneclick_pass_required Csak akkor igaz a feltétel, ha az adott fizetési mód oneclick típusú és a hozzá tartozó jelszó megadása kötelező a mezőben.

{% if method.oneclick_pass_required %} .....

{% endif %} method.oneclick_pass_value Az adott fizetési módhoz megadott jelszó értékét adja vissza, ha a beküldéskor valamiért hibára futott az oldal.

{{ method.oneclick_pass_value }} custom_content_no_[primary|secondary]_method_disp Csak akkor igaz a feltétel, ha az adott típusú oldal szerkeszthető tartalma nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Tartalom legördülő menünél a Megrendelés oldal, ha nincs választható fizetési mód / Megrendelés oldal, ha nincs választható szállítási mód opciót kiválasztva van lehetősége szerkeszteni.

{% if custom_content_no_primary_method_disp %} .....

{% endif %} custom_content_no_[primary|secondary]_method Az adott típusú oldal szerkeszthető tartalmát adja vissza.

{{ custom_content_no_primary_method }} mod_script A szállítási/fizetési mód választó működéséhez szükséges szkriptet adja vissza.

{{ mod_script }} point_account_disp Csak akkor igaz a feltétel, ha lehetséges pontok felhasználása a vásárlás során.

{% if point_account_disp %} .....

{% endif %} point_use_checked Csak akkor igaz a feltétel, ha be van jelölve a pontok felhasználásához kapcsolódó jelölőnégyzet.

Ennek alapértékét a Marketing / Pontgyűjtés menüpont alatt a Pontok felhasználására mi az alapbeállítás beállítással lehet módosítani.

{% if point_use_checked %} .....

{% endif %} point_account_value A vásárló számláján lévő pontok számát adja vissza.

{{ point_account_value }} total_price_net A teljes nettó összeget adja vissza, mely nem tartalmazza még a kedvezményeket és a szállítási költséget.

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

{{ total_discount_percent_price_without_sign }} total_save_disp Csak akkor igaz a feltétel, ha a megrendelés kapcsán van bármilyen nemű megtakarítás.

{% if total_save_disp %} .....

{% endif %} total_save_gross A megrendeléshez tartozó megtakarítások bruttó összegét adja vissza.

{{ total_save_gross }} total_save_net A megrendeléshez tartozó megtakarítások nettó összegét adja vissza.

{{ total_save_net }} shipping_cost_disp Csak akkor igaz a feltétel, ha be van kapcsolva a kosár oldalon a szállítási költség kijelzése.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Kosár oldal szekciójában lévő Szállítási költség megjelenjen a kosárban beállítással lehet módosítani.

{% if shipping_cost_disp %} .....

{% endif %} shipping_cost Az alapértelmezett vagy korábban kiválasztott szállítási módhoz tartozó szállítási költséget adja vissza.

{{ shipping_cost }} other_cost_disp Csak akkor igaz a feltétel, ha legalább egy megrendelés paraméter rögzítve van az áruházban.

{% if other_cost_disp %} .....

{% endif %} other_cost A kiválasztott, költségvonzattal rendelkező megrendelés paraméterek összköltségét adja vissza.

{{ other_cost }} total_price A megrendelés végösszegét adja vissza.

{{ total_price }} total_price_raw A megrendelés végösszegét adja vissza valuta megjelölés nélkül, a szállítási költség kalkulációhoz szükséges.

{{ total_price_raw }} coupon_disp Csak akkor igaz a feltétel, ha be van kapcsolva a kuponkedvezmény rendszer az áruházban.

Ez a Marketing / Kuponok, ajándékkártyák menüpont alatt a Kupon használata kapcsolóval módosítható.

{% if coupon_disp %} .....

{% endif %} coupon_error_disp Csak akkor igaz a feltétel, ha probléma volt a megadott kuponnal.

{% if coupon_error_disp %} .....

{% endif %} coupon_id_disp Csak akkor igaz a feltétel, ha korábban volt már kuponkód megadva.

{% if coupon_id_disp %} .....

{% endif %} coupon_id A korábban megadott kuponkódot adja vissza.

{{ coupon_id }} plus_mods Az egyéb módok tömbjét adja vissza.

Ilyen módokat a Marketing / Külső marketing rendszerek menüpont alatt lehet hozzáadni az áruházhoz (pl.

Online Pénztárca).

{% for plus_mod in plus_mods %} .....

{% endfor %} plus_mod.table_disp Csak akkor igaz a feltétel, ha az adott egyéb mód táblázatos elrendezésű.

{% if plus_mod.table_disp %} .....

{% endif %} plus_mod.error_disp Csak akkor igaz a feltétel, ha az adott egyéb móddal kapcsolatosan hiba van.

{% if plus_mod.error_disp %} .....

{% endif %} plus_mods.id Az adott egyéb mód azonosítóját adja vissza.

{{ plus_mods.id }} plus_mod.title_disp Csak akkor igaz a feltétel, ha az adott egyéb módnak van címe.

{% if plus_mod.title_disp %} .....

{% endif %} plus_mod.title Az adott egyéb mód címét adja vissza.

{{ plus_mod.title }} plus_mod.text_disp Csak akkor igaz a feltétel, ha az adott egyéb módhoz tartozik szöveg.

{% if plus_mod.text_disp %} .....

{% endif %} plus_mod.text Az adott egyéb módhoz tartozó szöveget adja vissza.

{{ plus_mod.text }} plus_mod.input_disp Csak akkor igaz a feltétel, ha az adott egyéb módhoz tartozik input elem.

{% if plus_mod.input_disp %} .....

{% endif %} plus_mod.input Az adott egyéb módhoz tartozó input elemet adja vissza.

{{ plus_mod.input }} plus_mod.content_disp Csak akkor igaz a feltétel, ha az adott egyéb módhoz tartozik tartalom.

{% if plus_mod.content_disp %} .....

{% endif %} plus_mod.content Az adott egyéb módhoz tartozó tartalmat adja vissza.

{{ plus_mod.content }} order_params A megrendelés paraméterek tömbjét adja vissza.

Ilyen paramétert a Beállítások / Vásárlási folyamat / Megrendelés paraméterek menüpont alatt lehet létrehozni.

{% for param in order_params %} .....

{% endfor %} param.enabled_shipping_methods Az engedélyezett szállítási módok azonosítójának a listáját adja vissza, amelynél az adott megrendelés paraméter engedélyezve van.

Ezt a Beállítások / Vásárlási folyamat / Megrendelés paraméterek menüpont alatt az adott megrendelés paraméter módosításakor a Milyen szállítási módnál használható résznél lehett testreszabni.

{{ param.enabled_shipping_methods }} param.enabled_payment_methods Az engedélyezett fizetési módok azonosítójának a listáját adja vissza, amelynél az adott megrendelés paraméter engedélyezve van.

Ezt a Beállítások / Vásárlási folyamat / Megrendelés paraméterek menüpont alatt az adott megrendelés paraméter módosításakor a Milyen fizetési módnál használható résznél lehett testreszabni.

{{ param.enabled_payment_methods }} param.is_radio_plus_service Csak akkor igaz a feltétel, ha az adott megrendelés paraméter plusz szolgátatás típusú.

{% if param.is_radio_plus_service %} .....

{% endif %} param.error_disp Csak akkor igaz a feltétel, ha az adott megrendelés paraméterrel probléma volt.

{% if param.error_disp %} .....

{% endif %} param.weekend_disabled Csak akkor igaz a feltétel, ha az adott dátum vagy dátum és idő típusú megrendelés paraméternél a hétvégék tiltva vannak.

Ezt a Beállítások / Vásárlási folyamat / Megrendelés paraméterek menüpont alatt az adott megrendelés paraméter módosításakor a Hétvégék tiltása kapcsolóval lehet állítani.

{% if param.weekend_disabled %} .....

{% endif %} param.holidays_disabled Csak akkor igaz a feltétel, ha az adott dátum vagy dátum és idő típusú megrendelés paraméternél a munkaszüneti napok tiltva vannak.

Ezt a Beállítások / Vásárlási folyamat / Megrendelés paraméterek menüpont alatt az adott megrendelés paraméter módosításakor a Munkaszüneti napok tiltása kapcsolóval lehet állítani.

{% if param.holidays_disabled %} .....

{% endif %} param.id Az adott megrendelés paraméter azonosítóját adja vissza.

{{ param.id }} param.min_disp Csak akkor igaz a feltétel, ha az adott dátum vagy dátum és idő típusú megrendelés paraméternél be van állítva megadható időintervallum legkorábbi dátum.

Ezt a Beállítások / Vásárlási folyamat / Megrendelés paraméterek menüpont alatt az adott megrendelés paraméter módosításakor a Megadható időintervallum legkorábbi dátuma mezőjénél lehet megadni.

{% if param.min_disp %} .....

{% endif %} param.min Az adott megrendelés paraméterhez megadható időintervallum legkorábbi dátumát adja vissza.

{{ param.min }} param.max_disp Csak akkor igaz a feltétel, ha az adott dátum vagy dátum és idő típusú megrendelés paraméternél be van állítva megadható időintervallum legkésőbbi dátuma.

Ezt a Beállítások / Vásárlási folyamat / Megrendelés paraméterek menüpont alatt az adott megrendelés paraméter módosításakor a Megadható időintervallum legkésőbbi dátuma mezőjénél lehet megadni.

{% if param.max_disp %} .....

{% endif %} param.max Az adott megrendelés paraméterhez megadható időintervallum legkésőbbi dátumát adja vissza.

{{ param.max }} param.title Az adott megrendelés paraméter címét adja vissza.

{{ param.title }} param.type Az adott megrendelés paraméter típusát adja vissza.

{{ param.type }} radio | input | file | date | date_time | radio_plus_service param.radio_options Az adott rádió típusú megrendelés paraméter opcióinak a tömbjét adja vissza.

{% for option in param.radio_options %} .....

{% endfor %} option.name Az adott opció nevét adja vissza.

{{ option.name }} option.value Az adott opció értékét adja vissza.

{{ option.value }} option.checked Csak akkor igaz a feltétel, ha az adott opció van kiválasztva.

{% if option.checked %} .....

{% endif %} option.plus_service_has_price Csak akkor igaz a feltétel, ha az adott opcióhoz tartozik plusz költség.

{% if option.plus_service_has_price %} .....

{% endif %} option.price Az adott opcióhoz tartozó költséget adja vissza.

{{ option.price }} option.text Az adott opció szövegét adja vissza.

{{ option.text }} param.input_name Az adott megrendelés paraméter input elemének a nevét adja vissza.

Ez csak az dátum, dátum és idő, input és file típusnál van értelmezve.

{{ param.input_name }} param.input_value Az adott megrendelés paraméter input elemének az értékét adja vissza.

Ez csak az dátum, dátum és idő, input típusnál van értelmezve.

{{ param.input_value }} price_net_disp Csak akkor igaz a feltétel, ha engedélyezve van a nettó ár megjelenítése megrendelés folyamat során.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Marketing lapfül További beállítások szekciójában lévő A vásárlási folyamatban a NETTÓ árak is megjelenjenek kapcsolóval lehet ki- és bekapcsolni.

{% if price_net_disp %} .....

{% endif %} weekend_disabled Csak akkor igaz a feltétel, ha legalább egy dátum vagy dátum és idő típusú megrendelés paraméter esetében tiltva vannak a hétvégék.

{% if weekend_disabled %} .....

{% endif %} holidays_disabled Csak akkor igaz a feltétel, ha legalább egy dátum vagy dátum és idő típusú megrendelés paraméter esetében tiltva vannak a munkaszüneti napok.

{% if holidays_disabled %} .....

{% endif %} control_step_disabled Csak akkor igaz a feltétel, ha a megrendelési folyamatban az ellenőrzés lépés ki van hagyva.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Fizetés, szállítás, ellenőrzés szekciójában lévő A vásárlási folyamatban melyik lépést szeretnéd kihagyni beállítás Ne legyen végső ellenőrzés, ahol a vásárló az összes megadott adatot és a kosár tartalmát is láthatja jelölőnégyzetével lehet beállítani.

{% if control_step_disabled %} .....

{% endif %} terms_disp Csak akkor igaz a feltétel, ha nincs a megrendelési folyamatban ellenőrzés lépés és el kell fogadni az adatvédelmi tájékoztatót.

Az adatvédelmi tájékoztató elfogadására vonatkozó beállítást a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Fizetés, szállítás, ellenőrzés szekciójában lévő Megrendelés során az áruház szabályzatának elfogadása beállítás vonatkozik.

{% if terms_disp %} .....

{% endif %} terms_checkbox_disp Csak akkor igaz a feltétel, ha jelölőnégyzettel kell elfogadni az adatvédelmi tájékoztatót.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Fizetés, szállítás, ellenőrzés szekciójában lévő Megrendelés során az áruház szabályzatának elfogadása beállítás Egy jelölő négyzetet külön be kell X-elnie a vásárlónak az elfogadáshoz jelölőnégyzetével lehet befolyásolni.

{% if terms_checkbox_disp %} .....

{% endif %} terms_checked Csak akkor igaz a feltétel, ha az adatvédelmi tájékoztatóhoz tartozó jelölőnégyzet be van jelölve.

{% if terms_checked %} .....

{% endif %} money_hu_disp Csak akkor igaz a feltétel, ha a Beállítások / Fizetés, Szállítás, Logisztika / Bankkártyás, Speciális fizetési módok menüpont alatt a Money.hu opciónál a Megrendelési folyamatban (fizetési és szállítási módok oldal) jelölőnégyzetet bejelölésre kerül.

{% if money_hu_disp %} .....

{% endif %} holidays Az áruházban beállított munkaszüneti napok tömbjét adja vissza.

{{ holidays }} shop_id Az áruház egyedi azonosítóját adja vissza.

{{ shop_id }} button_next_text A megrendelés folytatása gomb feliratát adja vissza.

{{ button_next_text }} text.shipping_cost A szállítási költség feliratát adja vissza.

{{ text.shipping_cost }} Szállítási költség text.other_cost Az egyéb költség feliratát adja vissza.

{{ text.other_cost }} Egyéb költség text.select_on_map A térképes átvételi pontok kiválasztásának a feliratát adja vissza.

{{ text.select_on_map }} Válassza ki térképen text.other_order_data Az egyéb megrendelés adatok feliratát adja vissza.

{{ text.other_order_data }} Egyéb megrendelés adatok text.select_file A fájl kiválasztása mező szövegét adja vissza.

{{ text.select_file }} fájl kiválasztása text.order_summary Az összegzés szekció feliratát adja vissza.

{{ text.order_summary }} Megrendelés összegzés text.total_net A nettó összegzés címke feliratát adja vissza.

{{ text.total_net }} Összesen (nettó) text.total_gross A bruttó összegzés címke feliratát adja vissza.

{{ text.total_gross }} Összesen (bruttó) text.saving A megtakarítás címke feliratát adja vissza.

{{ text.saving }} Megtakarítás text.discount A kedvezmény címke feliratát adja vissza.

{{ text.discount }} Kedvezmény text.discount_amount Az összegszerű kedvezmény címke feliratát adja vissza.

{{ text.discount_amount }} Kedvezmény (összeg szerű) text.total_price A végösszeg címke feliratát adja vissza.

{{ text.total_price }} Végösszeg text.delete A törlés gomb feliratát adja vissza.

{{ text.delete }} Törlés text.select_delivery_point Az átvételi pont kiválasztásának feliratát adja vissza.

{{ text.select_delivery_point }} Válassza ki a megfelelő átvételi pontot: text.please_select A legördülő menü alapértékét adja vissza.

{{ text.please_select }} Kérem válasszon! text.your_points_on_your_account A felhasználható pontokhoz tartozó feliratot adja vissza.

{{ text.your_points_on_your_account }} Önnek van felhasználható egyenlege a pontgyűjtő számláján: text.use_points_on_buy A pontok felhasználásához kapcsolódó jelölőnégyzet feliratát adja vissza.

{{ text.use_points_on_buy }} Felhasználom a pontokat a vásárláshoz text.coupon_code A kuponkód mező feliratát adja vissza.

{{ text.coupon_code }} Kuponkód text.error_required A hiányzó adat esetén megjelenő szöveget adja vissza.

{{ text.error_required }} Kötelező kitölteni! text.accept_terms Az ÁSZF és adatvédelmi tájékoztató elfogadásához kapcsolódó szöveget adja vissza.

{{ text.accept_terms }} Elfogadom az Általános szerződési feltételeket és az Adatkezelési tájékoztatót.

text.accept_have_to_pay A költségek tudomásul vételének feliratát adja vissza.

{{ text.accept_have_to_pay }} Tudomásul veszem, hogy a megrendelés elküldése fizetési kötelezettséggel jár.

text.button_back A vissza gomb feliratát adja vissza.

{{ text.button_back }} Vissza text.payment_status A fizetés állapota címke feliratát adja vissza.

{{ text.payment_status }} Fizetés állapota text.oneclick_password A kártyatitok mező feliratát adja vissza.

{{ text.oneclick_password }} Kártyához tartozó jelszó (kártyatitok) text.oneclick_store_card_data A kártyatárolást vezérlő jelölőnégyzet szövegét adja vissza, oneclick típusú fizetési mód esetén.

{{ text.oneclick_store_card_data }} Eltárolom a kártyaadataimat.

text.recurring_store_card_data A kártyatárolást vezérlő jelölőnégyzet szövegét adja vissza, recurring típusú fizetési mód esetén.

{{ text.recurring_store_card_data }} Eltárolom a kártyaadataimat.

---

*Original source: [https://unas.hu/tudastar/design/megrendeles-fizetes-es-szallitas-oldaltartalom](https://unas.hu/tudastar/design/megrendeles-fizetes-es-szallitas-oldaltartalom)*
