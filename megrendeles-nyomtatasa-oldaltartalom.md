# Megrendelés nyomtatása oldaltartalom

> **Source:** https://unas.hu/tudastar/design/megrendeles-nyomtatasa-oldaltartalom  
> **Crawled:** 2025-09-17T08:13:00.213Z

---

Megrendelés nyomtatása oldaltartalom A megrendelés nyomtatása oldal nem csupán a leadott megrendelés részleteinek nyomtatásakor kerül felhasználásra, hanem kosár oldalon az árajánlat nyomtatásakor illetve az adminisztrációs felületen a megrendelés nyomtatása és szállítólevél nyomtatása során is.

A sablonhoz tartozó fájl: content_order_print_1.html head_disp Csak akkor igaz a feltétel, ha nincs letiltva a HTML fejléc.

{% if head_disp %} .....

{% endif %} service_name A szolgáltatás nevét adja vissza.

{{ service_name }} row_separator_disp Csak akkor igaz a feltétel, ha van elválasztó a tételek sorai között (alsó szegély).

{% if row_separator_disp %} .....

{% endif %} document_type A nyomtatott dokumentum típusát adja vissza {{ document_type }} cust_order | cust_cart | admin_order | admin_ship company_name Az áruházbérlő nevét adja vissza.

{{ company_name }} company_address Az áruházbérlő címét adja vissza.

{{ company_address }} company_vat Az áruházbérlő adószámát adja vissza.

{{ company_vat }} company_iban_disp Csak akkor igaz a feltétel, ha az áruházban megadásra került IBAN szám.

{% if company_iban_disp %} .....

{% endif %} company_iban Az áruház IBAN számát adja vissza.

{{ company_iban }} company_phone Az áruházbérlő telefonszámát adja vissza.

{{ company_phone }} company_email Az áruházbérlő email címét adja vissza.

{{ company_email }} shop_name Az áruház nevét adja vissza.

{{ shop_name }} domain_name Az áruház webcímét adja vissza.

{{ domain_name }} company_bankaccountnum_disp Csak akkor igaz a feltétel, ha van megadva az áruháznak bankszámlaszáma.

{% if company_bankaccountnum_disp %} .....

{% endif %} company_bankaccountnum Az áruház bankszámlaszámát adja vissza.

{{ company_bankaccountnum }} page_title A dokumentum címét adja vissza.

{{ page_title }} Megrendelés | Árajánlat | Szállítólevél customer_username_title A vásárló felhasználónév mező címke feliratát adja vissza.

Ez a szöveg a bejelentkezési mód beállításától függ, amit a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Belépés szekciójában található Belépés típusa beállítással lehet módosítani.

{{ customer_username_title }} F.név | E-mail price_disp Csak akkor igaz a feltétel, ha az árak megjeleníthetőek.

{% if price_disp %} .....

{% endif %} price_net_disp Csak akkor igaz a feltétel, ha engedélyezve van a nettó ár megjelenítése kosár oldalon.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Marketing lapfül További beállítások szekciójában lévő A vásárlási folyamatban a NETTÓ árak is megjelenjenek kapcsolóval lehet ki- és bekapcsolni.

{% if price_net_disp %} .....

{% endif %} page_count A nyomtatásban szereplő oldalak számát adja vissza.

{{ page_count }} refer_title A "Referer" címke feliratát adja vissza.

{{ refer_title }} provider_title A szolgáltató címke feliratát adja vissza.

{{ provider_title }} provider A szolgáltató nevét adja vissza.

{{ provider }} pages A nyomtatásban szereplő oldalak tömbjét adja vissza.

{% for page in pages %} .....

{% endfor %} Fontos! Egyes adatok azért vannak oldalhoz kötötten, mivel az adminisztrációs felületen a Megrendelések követése oldalon egyszerre több megrendelést vagy a hozzá tartozó szállítóleveleket nyomtathatsz, így oldalanként eltérőek lehetne ezen adatok.

page.order_key Az adott oldalon szereplő megrendelésszámot adja vissza.

{{ page.order_key }} page.payment_status_disp Csak akkor igaz a feltétel, ha az adott oldalon a megrendeléshez tartozóan megjelenik a fizetési státusz.

Ez csak adminisztrációs felületről nyomtatott megrendelés vagy szállítólevél esetén lehetséges, illetve ha az ehhez kapcsolódó design beállítás aktív.

{% if payment_status_disp %} .....

{% endif %} page.payment_status Az adott oldalon szereplő megrendelés fizetési státuszát adja vissza.

{{ payment_status }} page.type Az adott oldal típusát adja vissza.

{{ page.type }} first | full | last page.first Csak akkor igaz a feltétel, ha az adott oldal az első oldal.

{% if page.first %} .....

{% endif %} page.last Csak akkor igaz a feltétel, ha az adott oldal az utolsó oldal.

{% if page.last %} .....

{% endif %} page.no_customer Csak akkor igaz a feltétel, ha az adott oldalon szereplő megrendeléshez nincs felhasználó kapcsolva.

Előfordulhat például, ha egy vásárló a kosár oldalon árajánlatot nyomtat bejelentkezés vagy regisztráció nélkül.

{% if page.no_customer %} .....

{% endif %} page.contact_disp Csak akkor igaz a feltétel, ha az adott oldalon szereplő megrendelésnél vannak megjelenítendő kapcsolattartó adatok.

{% if page.contact_disp %} .....

{% endif %} page.contact_name_disp Csak akkor igaz a feltétel, ha az adott oldalon szereplő megrendelésnél van megjelenítendő kapcsolattartó név.

{% if page.contact_name_disp %} .....

{% endif %} page.contact_name Az adott oldalon szereplő megrendeléshez tartozó kapcsolattartó nevet adja vissza.

{{ page.contact_name }} page.contact_username_disp Csak akkor igaz a feltétel, ha az adott oldalon szereplő megrendelésnél van megjelenítendő felhasználónév.

Ez lehet tényleges felhasználónév vagy email cím a megfelelő beállítás függvényében.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Belépés szekciójában található Belépés típusa beállítással lehet módosítani.

{% if page.contact_email_disp %} .....

{% endif %} page.contact_username Az adott oldalon szereplő megrendeléshez tartozó felhasználónevet adja vissza.

{{ page.contact_username }} page.contact_phone_disp Csak akkor igaz a feltétel, ha az adott oldalon szereplő megrendeléshez tartozik telefonszám.

{% if page.contact_phone_disp %} .....

{% endif %} page.contact_phone Az adott oldalon szereplő megrendeléshez tartozó telefonszámot adja vissza.

{{ page.contact_phone }} page.contact_mobile_disp Csak akkor igaz a feltétel, ha az adott oldalon szereplő megrendeléshez tartozik mobilszám.

{% if page.contact_mobile_disp %} .....

{% endif %} page.contact_mobile Az adott oldalon szereplő megrendeléshez tartozó mobilszámot adja vissza.

{{ page.contact_mobile }} page.billing_name Az adott oldalon szereplő megrendeléshez tartozó számlázási nevet adja vissza.

{{ page.billing_name }} page.billing_address Az adott oldalon szereplő megrendeléshez tartozó számlázási címet adja vissza.

{{ page.billing_address }} page.billing_vat_number Az adott oldalon szereplő megrendeléshez tartozó számlázási adószámot adja vissza.

{{ page.billing_vat_number }} page.shipping_name Az adott oldalon szereplő megrendeléshez tartozó számlázási nevet adja vissza.

{{ page.shipping_name }} page.shipping_address Az adott oldalon szereplő megrendeléshez tartozó számlázási címet adja vissza.

{{ page.shipping_address }} page.payment_method_name Az adott oldalon szereplő megrendeléshez tartozó fizetési mód nevét adja vissza.

{{ page.payment_method_name }} page.shipping_method_name Az adott oldalon szereplő megrendeléshez tartozó szállítási mód nevét adja vissza.

{{ page.shipping_method_name }} page.order_date Az adott oldalon szereplő megrendeléshez tartozó dátumot adja vissza.

{{ page.order_date }} page.num Az adott oldal sorszámát adja vissza.

{{ page.num }} page.product_disp Csak akkor igaz a feltétel, ha az adott oldalon szereplő megrendeléshez tartoznak termékek.

{% if page.product_disp %} .....

{% endif %} page.products Az adott oldalon szereplő megrendelés termékek tömbjét adja vissza.

{% for product in page.products %} .....

{% endfor %} product.img_url Az adott termék kép forrás URL-t adja vissza.

{{ product.img_url }} product.package_offer_name Az adott termékhez tartozó csomagajánlat nevét adja vissza.

{{ product.package_offer_name }} product.name Az adott termék nevét adja vissza.

{{ product.name }} product.variant_[1|2|3]_disp Csak akkor igaz a feltétel, ha az adott terméknél az [1|2|3].

változat értéknél van adat.

{% if product.variant_1_disp %} .....

{% endif %} product.variant_[1|2|3]_title Az adott termék [1|2|3].

változat nevét adja vissza.

{{ product.variant_1_title }} product.variant_[1|2|3]_value Az adott termék [1|2|3].

változat értékét adja vissza.

{{ product.variant_1_value }} product.params_disp Csak akkor igaz a feltétel, ha az adott terméknek vannak olyan paraméterei, amelyek a megrendelési folyamatban engedélyezve vannak.

Ezt a Beállítások / Termék beállítások / Termék paraméterek menüpont alatt az adott paraméter Módosít gombjára kattintva a Itt is megjelenjen beállításnál a Vásárló számára (vásárló profil, megrendelési folyamat) érték bejelölésével lehet módosítani.

{% if product.params_disp %} .....

{% endif %} product.params Az adott termék kosár oldalon megjelenő paraméterek tömbjét adja vissza.

{% for param in product.params %} .....

{% endfor %} param.title Az adott paraméter nevét adja vissza.

{{ param.title }} param.value Az adott paraméter értékét adja vissza.

{{ param.value }} product.item_statuses_disp Csak akkor igaz a feltétel, ha van legalább egy tétel státusza az adott terméknek, ami megjelenhet.

{% if product.item_statuses_disp %} .....

{% endif %} product.item_statuses Az adott termék tétel státuszainak a tömbjét adja vissza.

{% for item_status in product.item_statuses %} .....

{% endfor %} item_status.title Az adott tétel státusz nevét adja vissza.

{{ item_status.title }} item_status.value Az adott tétel státusz értékét adja vissza.

{{ item_status.value }} item_status.additional Csak akkor igaz a feltétel, ha az adott tétel státusz egy további tétel státusz.

{% if item_status.additional %} .....

{% endif %} product.price_net Az adott termék nettó árát adja vissza.

{{ product.price_net }} product.price_gross Az adott termék bruttó árát adja vissza.

{{ product.price_gross }} product.qty Az adott termék darabszámát adja vissza.

{{ product.qty }} product.total_price_net Az adott termék teljes nettó árát adja vissza.

{{ product.total_price_net }} product.total_price_gross Az adott termék teljes bruttó árát adja vissza.

{{ product.total_price_gross }} product.stock_disp Csak akkor igaz a feltétel, ha a funkcióhoz szükséges design beállítás aktív, illetve az adott termék esetén használva van a raktárkezelés.

{% if product.stock_disp %} .....

{% endif %} product.stock_qty Az adott termék raktárkészletét adja vissza.

{{ product.stock_qty }} product.unit A adott termék mennyiségi egységét adja vissza.

{{ product.unit }} page.total_price_net Az adott oldalon megjelenő megrendeléshez tartozó teljes nettó összeget adja vissza.

{{ page.total_price_net }} page.total_price_gross Az adott oldalon megjelenő megrendeléshez tartozó teljes bruttó összeget adja vissza.

{{ page.total_price_gross }} page.total_discount_percent_disp Csak akkor igaz a feltétel, ha az adott oldalon szereplő megrendeléshez tartozik százalékos kedvezmény.

{% if page.total_discount_percent_disp %} .....

{% endif %} page.total_discount_percent_value Az adott oldalon szereplő megrendeléshez tartozó százalékos kedvezmény mértékét adja vissza.

{{ page.total_discount_percent_value }} page.total_discount_percent_price Az adott oldalon szereplő megrendeléshez tartozó százalékos kedvezmény összegét adja vissza.

{{ page.total_discount_percent_price }} page.shipping_cost_disp Csak akkor igaz a feltétel, ha az adott oldalon szereplő megrendeléshez tartozik szállítási költség.

{% if page.shipping_cost_disp %} .....

{% endif %} page.shipping_cost Az adott oldalon szereplő megrendeléshez tartozó szállítási költséget adja vissza.

{{ page.shipping_cost }} page.handling_price_disp Csak akkor igaz a feltétel, ha az adott oldalon szereplő megrendeléshez tartozik kezelési költség.

{% if page.handling_price_disp %} .....

{% endif %} page.handling_price Az adott oldalon szereplő megrendeléshez tartozó kezelési költséget adja vissza.

{{ page.handling_price }} page.total_price Az adott oldalon szereplő megrendeléshez tartozó végösszeget adja vissza.

{{ page.total_price }} page.email_error_disp Csak akkor igaz a feltétel, ha az adott oldalon szereplő megrendelésnél megadott email címmel probléma volt.

Az ellenőrzést a order_print_email_check webáruház kapcsoló beállítással van lehetőség kezelni.

{% if page.email_error_disp %} .....

{% endif %} page.email_error_text Az oldalon szereplő megrendeléshez tartozó email címmel kapcsolatos hiba szövegét adja vissza.

{{ page.email_error_text }} page.plus_data_disp Csak akkor igaz a feltétel, ha az adott oldalon szereplő megrendeléshez tartozik bármilyen további adat.

Ilyenek a megrendelés paraméterek, vásárlói paraméterek, megjegyzés, szállítói megjegyzés, kuponkód, megrendelés összsúlya stb.

{% if page.plus_data_disp %} .....

{% endif %} page.recipient_name_disp Csak akkor igaz a feltétel, ha az adott oldalon szereplő megrendeléshez tartozik átvevő név.

Ez abban az esetben igaz, ha csomagpontos szállítási módról van szó és adminisztrátori felületen be van kapcsolva ennek a megjelenése.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Regisztráció szekciójában lévő Átvételi pont választása esetén mely regisztrációnál megadott adat legyen az átvevő neveként rögzítve beállítással lehet módosítani.

{% if page.recipient_name_disp %} .....

{% endif %} page.recipient_name Az adott oldalon szereplő megrendeléshez tartozó átvevő nevet adja vissza.

{{ page.recipient_name }} page.order_params_disp Csak akkor igaz a feltétel, ha az adott oldalon szereplő megrendeléshez tartozik megrendelés paraméter.

{% if page.order_params_disp %} .....

{% endif %} page.order_params Az adott oldalon szereplő megrendeléshez tartozó megrendelés paraméterek tömbjét adja vissza.

{% for param in page.order_params %} .....

{% endfor %} param.title Az adott megrendelés paraméter nevét adja vissza.

{{ param.title }} param.value Az adott megrendelés paraméter értékét adja vissza.

{{ param.value }} page.customer_params_disp Csak akkor igaz a feltétel, ha az adott oldalon szereplő megrendeléshez tartozik vásárló paraméter.

{% if page.customer_params_disp %} .....

{% endif %} page.customer_params Az adott oldalon szereplő megrendeléshez tartozó vásárló paraméterek tömbjét adja vissza.

{% for param in page.customer_params %} .....

{% endfor %} param.title Az adott vásárló paraméter nevét adja vissza.

{{ param.title }} param.value Az adott vásárló paraméter értékét adja vissza.

{{ param.value }} page.coupon_disp Csak akkor igaz a feltétel, ha az adott oldalon szereplő megrendeléshez megadásra került kuponkód.

{% if page.coupon_disp %} .....

{% endif %} page.coupon_id Az adott oldalon szereplő megrendeléshez tartozó kuponkódot adja vissza.

{{ page.coupon_id }} page.weight_disp Csak akkor igaz a feltétel, ha be van kapcsolva a súly kijelzése a nyomtatás oldalon és az adott oldalon szereplő megrendeléshez tartozik összsúly érték.

Ezt a order_print_weight webáruház kapcsoló beállítással van lehetőség kezelni.

{% if page.weight_disp %} .....

{% endif %} page.weight Az adott oldalon szereplő megrendeléshez tartozó összsúlyt adja vissza.

{{ page.weight }} page.refer_disp Csak akkor igaz a feltétel, ha az adott oldalon szereplő megrendelő valamilyen linkről érkezett.

{% if page.refer_disp %} .....

{% endif %} page.refer Az adott oldalon szereplő megrendelő forrását adja vissza, ahonnan a megrendelés érkezett.

{{ page.refer }} page.comment_disp Csak akkor igaz a feltétel, ha az adott oldalon szereplő megrendeléshez volt megadva megjegyzés vagy az adminisztrátori felületen beállítható alapértelmezett megjegyzések nem üresek.

Ezeket a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Egyéb adatok szekciójában lévő Megjegyzés a kinyomtatott rendelésen és Megjegyzés a Szállítólevélen mezőkben lehet megadni.

{% if page.comment_disp %} .....

{% endif %} page.comment Az adott oldalon szereplő megrendeléshez tartozó megjegyzést adja vissza.

{{ page.comment }} shipping_comment_disp Csak akkor igaz a feltétel, ha a szállítói megjegyzés funkció be van kapcsolva az áruházban és a megrendelésnél lett megadva szállítói megjegyzés.

Ezt a funkciót a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Adatok megadása szekciójában lévő A vásárló a szállító számára külön megjegyzést adhat meg kapcsolóval lehet aktiválni.

{% if shipping_comment_disp %} .....

{% endif %} page.shipping_comment Az adott oldalon szereplő megrendeléshez tartozó szállítói megjegyzést adja vissza.

{{ page.shipping_comment }} page.print_comment_disp Csak akkor igaz a feltétel, ha a nyomtatási megjegyzés be van kapcsolva.

Ezt a order_print_comment_common_[document_type] webáruház kapcsoló beállítással van lehetőség kezelni, ahol a document_type az adott nyomtatási típus.

{% if page.print_comment_disp %} .....

{% endif %} page.print_comment A nyomtatási megjegyzés tartalmát adja vissza.

{{ page.print_comment }} page.provider_disp Csak akkor igaz a feltétel, ha megjelenhet a szolgáltató/üzemeltető.

{% if page.provider_disp %} .....

{% endif %} page.break Csak akkor igaz a feltétel, ha az adott oldal még nem az utolsó.

{% if page.break %} .....

{% endif %} company_data_section_title Az áruház adatai szekció feliratát adja vissza.

{{ company_data_section_title }} name_title A név címke feliratát adja vissza.

{{ name_title }} address_title A cím címke feliratát adja vissza.

{{ address_title }} vat_title Az adószám címke feliratát adja vissza.

{{ vat_title }} company_iban_title Az áruház IBAN szám címke feliratát adja vissza.

{{ company_iban_title }} company_phone_title Az áruház telefonszám címke feliratát adja vissza.

{{ company_phone_title }} company_email_title Az áruház email címke feliratát adja vissza.

{{ company_email_title }} shop_domain_title Az áruház webcíméhez tartozó címke feliratát adja vissza.

{{ shop_domain_title }} shop_name_title Az áruház nevéhez tartozó címke feliratát adja vissza.

{{ shop_name_title }} company_bankaccount_title Az áruház bankszámlaszámához tartozó címke feliratát adja vissza.

{{ company_bankaccount_title }} customer_data_section_title A vásárlói adatok szekció feliratát adja vissza.

{{ customer_data_section_title }} customer_name_title A vásárló nevéhez tartozó címke feliratát adja vissza.

{{ customer_name_title }} customer_username_title A vásárló felhasználónevéhez tartozó címke feliratát adja vissza.

{{ customer_username_title }} customer_phone_title A vásárló telefonszámához tartozó címke feliratát adja vissza.

{{ customer_phone_title }} customer_mobile_title A vásárló mobilszámához tartozó címke feliratát adja vissza.

{{ customer_mobile_title }} payment_section_title A fizetési adatok szekció címke feliratát adja vissza.

{{ payment_section_title }} shipping_section_title A szállítási adatok szekció címke feliratát adja vissza.

{{ shipping_section_title }} payment_method_title A fizetési mód címke feliratát adja vissza.

{{ payment_method_title }} order_date_title A megrendelés dátuma címke feliratát adja vissza.

{{ order_date_title }} shipping_method_title A szállítási mód címke feliratát adja vissza.

{{ shipping_method_title }} page_counter_title Az oldalszám címke feliratát adja vissza.

{{ page_counter_title }} product_name_title A terméknév címke feliratát adja vissza.

{{ product_name_title }} price_net_title A nettó ár címke feliratát adja vissza.

{{ price_net_title }} price_gross_title A bruttó ár címke feliratát adja vissza.

{{ price_gross_title }} qty_title A mennyiség címke feliratát adja vissza.

{{ qty_title }} total_price_net_title A nettó összesen címke feliratát adja vissza.

{{ total_price_net_title }} total_price_gross_title A bruttó összesen címke feliratát adja vissza.

{{ total_price_gross_title }} sum_title Az összesen címke feliratát adja vissza.

{{ sum_title }} total_discount_percent_title A kedvezmény címke feliratát adja vissza.

{{ total_discount_percent_title }} shipping_cost_title A szállítási költség címke feliratát adja vissza.

{{ shipping_cost_title }} total_discount_amount_title Az összegszerű kedvezmény címke feliratát adja vissza.

{{ total_discount_amount_title }} handling_price_title A kezelési költség címke feliratát adja vissza.

{{ handling_price_title }} total_price_title A végösszeg címke feliratát adja vissza.

{{ total_price_title }} other_data_section_title Az egyéb adatok szekció feliratát adja vissza.

{{ other_data_section_title }} recipient_name_title Az átvevő neve címke feliratát adja vissza.

{{ recipient_name_title }} coupon_title A kuponkód címke feliratát adja vissza.

{{ coupon_title }} weight_title A tömeg címke feliratát adja vissza.

{{ weight_title }} comment_title A megjegyzés címke feliratát adja vissza.

{{ comment_title }} shipping_comment_title A szállítói megjegyzés címke feliratát adja vissza.

{{ shipping_comment_title }}

---

*Original source: [https://unas.hu/tudastar/design/megrendeles-nyomtatasa-oldaltartalom](https://unas.hu/tudastar/design/megrendeles-nyomtatasa-oldaltartalom)*
