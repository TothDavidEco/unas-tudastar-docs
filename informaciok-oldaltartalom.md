# Információk oldaltartalom

> **Source:** https://unas.hu/tudastar/design/informaciok-oldaltartalom  
> **Crawled:** 2025-09-17T08:12:43.755Z

---

Információk oldaltartalom Az információk oldalon jelennek meg az áruház alapvető adatai, a fizetési és szállítási módok tulajdonságai, a kedvezményekkel kapcsolatos leírások illetve itt van lehetőség felvenni a kapcsolatot közvetlenül az áruház üzemeltetőjével egy űrlap segítségével.

A sablonhoz tartozó fájl: content_info_1.html shipping_disp Csak akkor igaz a feltétel, ha nincs letiltva globálisan a szállítási módok megjelenítése az információk oldalon illetve legalább egy olyan szállítási mód van, amelynél be van állítva, hogy megjelenjen az információk oldalon vagy az Információk oldalon a Szállítási módok alatt a szerkeszthető tartalom nem üres.

A globális letiltást a Beállítások / Alapbeállítások menüpont alatt a Marketing lapfül További beállítások szekciójában lévő Szállítási módok elrejtése az információk oldalon kapcsolóval tudod vezérelni.

Az adott szállítási módra vonatkozóan a Beállítások / Fizetés, Szállítás, Logisztika / Szállítási módok menüpont alatt az adott szállítási mód Módosít gombjára kattintva az adatlapon beállítható Megjelenjen az Információk oldalon opcióval van lehetőséged állítani a megjelenést.

{% if shipping_disp %} .....

{% endif %} payment_disp Csak akkor igaz a feltétel, ha legalább egy éles üzemű fizetési mód van az áruházban, amelynél be van állítva, hogy megjelenjen az információk oldalon vagy az Információk oldalon a Fizetési módok alatt a szerkeszthető tartalom nem üres.

Az adott fizetési módra vonatkozóan a Beállítások / Fizetés, Szállítás, Logisztika / Fizetési módok menüpont alatt az adott fizetési mód Módosít gombjára kattintva az adatlapon beállítható Megjelenjen az Információk oldalon opcióval van lehetőséged állítani a megjelenést.

{% if payment_disp %} .....

{% endif %} discount_disp Csak akkor igaz a feltétel, ha van beállítva globális kedvezmény az áruházban vagy az Információk oldalon a Kedvezmények alatt a szerkeszthető tartalom nem üres.

Ilyen kedvezményeket a Marketing / Kedvezmények / Végösszeg kedvezmény menüpont alatt a Kedvezmény az aktuális rendelés végösszege alapján és a Kedvezmény az összes eddigi rendelés összege alapján lapfülek alatt van lehetőséged megadni.

{% if discount_disp %} .....

{% endif %} mail_disp Csak akkor igaz a feltétel, ha be van kapcsolva a közvetlen email küldés funkció az áruházban vagy az Információk oldalon az email küldő űrlap alatt a szerkeszthető tartalom nem üres.

A közvetlen levélküldés funkciót a Beállítások / Alapbeállítások menüpont alatt a Működés lapfül További beállítások szekciójában lévő Vásárló közvetlenül küldhet levelet az áruház adminisztrátorának kapcsolóval tudod vezérelni.

{% if mail_disp %} .....

{% endif %} custom_content_contact_top_disp Csak akkor igaz a feltétel, ha az információk oldal elérhetőségek feletti szerkeszthető tartalma nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Tartalom legördülő menünél az Információk oldalon az Elérhetőségek felett opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_contact_top_disp %} .....

{% endif %} custom_content_contact_top Az információk oldal elérhetőségek feletti szerkeszthető tartalmat adja vissza.

{{ custom_content_contact_top }} Fontos! Többnyelvű áruház esetén az alapadatok mezőinek értéke mindig a vásárlói felületen aktuálisan beállított nyelvhez kapcsolódó értéket adja vissza abban az esetben, ha az megadásra került.

Hiányzó adatok esetén az áruház alapértelmezett nyelvén megadott tartalmak jelennek meg, ezért fontos az adatok maradéktalan kitöltése! Ezeket a Beállítások / Webáruház adatai / Kereskedő adatai menüpont alatt tudod megadni nyelvekre vonatkozóan szekciókra bontva.

company_name_disp Csak akkor igaz a feltétel, ha van megadva cégnév.

{% if company_name_disp %} .....

{% endif %} company_name A cégnevet adja vissza.

{{ company_name }} address_disp Csak akkor igaz a feltétel, ha van megadva cím az áruházhoz.

{% if address_disp %} .....

{% endif %} address Az áruház címét adja vissza.

{{ address }} shop_address_disp Csak akkor igaz a feltétel, ha van megadva személyes átvételi hely.

{% if shop_address_disp %} .....

{% endif %} shop_address A személyes átvétel helyének címét adja vissza.

{{ shop_address }} opening_hours_disp Csak akkor igaz a feltétel, ha be van kapcsolva a nyitvatartási idő megjelenítése az információk oldalon.

Ezt a Beállítások / Webáruház adatai / Nyitvatartás menüpont alatt a Nyitvatartási idő megjelenítése az információk oldalon kapcsolóval van lehetőséged vezérelni.

{% if opening_hours_disp %} .....

{% endif %} open_days A hét napjainak tömbjét adja vissza.

{% for day in open_days %} .....

{% endfor %} day.name Az adott nap nevét adja vissza.

{{ day.name }} day.closed Csak akkor igaz a feltétel, ha az adott napon zárva van az áruház.

{% if day.closed %} .....

{% endif %} day.holiday Csak akkor igaz a feltétel, ha az adott nap ünnepnap.

{% if day.holiday %} .....

{% endif %} day.holiday_date Az adott ünnepnap dátumát adja vissza, ami az aktuális héten esedékes.

{{ day.holiday_date }} day.holiday_title Az adott ünnepnap leírását adja vissza, ami az aktuális héten esedékes.

{{ day.holiday_title }} day.workday Csak akkor igaz a feltétel, ha az adott nap munkanap.

{% if day.workday %} .....

{% endif %} day.open_hour Az adott nap nyitási időpontját adja vissza.

Ezt a Beállítások / Webáruház adatai / Nyitvatartás menüpont alatt a Nyitvatartási idő rész megfelelő napjához tartozó első beviteli mezőben van lehetőséged megadni.

{{ day.open_hour }} day.close_hour Az adott nap zárási időpontját adja vissza.

Ezt a Beállítások / Webáruház adatai / Nyitvatartás menüpont alatt a Nyitvatartási idő rész megfelelő napjához tartozó második beviteli mezőben van lehetőséged megadni.

{{ day.close_hour }} order_only_open Csak akkor igaz a feltétel, ha nyitvatartási időben lehet csak leadni rendelést.

Ezt a Beállítások / Webáruház adatai / Nyitvatartás menüpont alatt a Csak nyitvatartási időben lehessen leadni megrendelést kapcsolóval van lehetőséged vezérelni.

{% if order_only_open %} .....

{% endif %} order_before_open Csak akkor igaz a feltétel, ha nyitvatartási idő előtt lehet leadni rendelést.

Ezt a Beállítások / Webáruház adatai / Nyitvatartás menüpont alatt a Nyitás előtt hány perccel tudjon már leadni rendelést a vásárló rész melletti legördülő menüben tudod kiválasztani és a Nem adhat le kivételével minden esetben igaz lesz a feltétel.

{% if order_before_open %} .....

{% endif %} order_time_before_open A nyitás előtt adott idővel lehet megrendelést leadni szöveget adja vissza.

{{ order_time_before_open }} order_before_close Csak akkor igaz a feltétel, ha megadásra került a zárás előtti időintervallum a megrendelés leadásához.

Ezt a Beállítások / Webáruház adatai / Nyitvatartás menüpont alatt a Zárás előtt hány perccel tudjon még leadni rendelést a vásárló rész melletti legördülő menüben tudod kiválasztani és a Nem számít kivételével minden esetben igaz lesz a feltétel.

{% if order_before_close %} .....

{% endif %} order_time_before_close A zárás előtt adott idővel lehet megrendelést leadni szöveget adja vissza.

{{ order_time_before_close }} phone_disp Csak akkor igaz a feltétel, ha megadásra került telefonszám az áruházhoz.

{% if phone_disp %} .....

{% endif %} phone_number Az áruház telefonszámát adja vissza.

{{ phone_number }} fax_disp Csak akkor igaz a feltétel, ha van rögzítve fax szám az áruházhoz.

{% if fax_disp %} .....

{% endif %} fax Az áruház fax számát adja vissza.

{{ fax }} email_disp Csak akkor igaz a feltétel, ha van megadva email cím az áruházban.

{% if email_disp %} .....

{% endif %} email_address Az áruház email címét adja vissza.

{{ email_address }} email_replaced Az áruház email címét adja vissza, amelyben a @ karakter lecserélésre kerül [kukac] szövegre.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Információk oldal szekciójában az Email cím megjelenítés formátuma beállítással van lehetőséged módosítani.

{{ email_replaced }} website_disp Csak akkor igaz a feltétel, ha van beállítva webcím az áruházhoz.

{% if website_disp %} .....

{% endif %} website Az áruházhoz beállított weboldal URL-t adja vissza.

{{ website }} shopname_disp Csak akkor igaz a feltétel, ha van beállítva név az áruházhoz.

{% if shopname_disp %} .....

{% endif %} shopname_title Az áruház lehet webáruház vagy bemutatóterem, így az adott típusnak megfelelő szöveget adja vissza.

{{ shopname_title }} shopname Az áruház beállított nevét adja vissza.

{{ shopname }} vatnum_disp Csak akkor igaz a feltétel, ha van megadva adószám az áruházban.

{% if vatnum_disp %} .....

{% endif %} vatnum Az áruházban beállított adószámot adja vissza.

{{ vatnum }} eu_vatnum_disp Csak akkor igaz a feltétel, ha van megadva EU adószám az áruházban.

{% if eu_vatnum_disp %} .....

{% endif %} eu_vatnum Az áruházban megadott EU adószámot adja vissza.

{{ eu_vatnum }} registry_disp Csak akkor igaz a feltétel, ha van megadva cégjegyzék szám.

{% if registry_disp %} .....

{% endif %} registry Az áruházban megadott cégjegyzékszámot adja vissza.

{{ registry }} court_disp Csak akkor igaz a feltétel, ha megadásra került a cégjegyzéket vezető bíróság.

{% if court_disp %} .....

{% endif %} court Az áruházban megadott cégjegyzéket vezető bíróságot adja vissza.

{{ court }} regnum_ie_disp Csak akkor igaz a feltétel, ha megadásra került a nyilvántartási szám.

{% if regnum_ie_disp %} .....

{% endif %} regnum_ie Az áruházban megadott nyilvántartási számot adja vissza.

{{ regnum_ie }} license_disp Csak akkor igaz a feltétel, ha van megadva működési engedélyszám.

{% if license_disp %} .....

{% endif %} license Az áruházban megadott működési engedély számát adja vissza.

{{ license }} regdate_disp Csak akkor igaz a feltétel, ha van megadva nyilvántartásba vételi dátum.

{% if regdate_disp %} .....

{% endif %} regdate Az áruházban megadott nyilvántartásba vételi dátumot adja vissza.

{{ regdate }} notary_disp Csak akkor igaz a feltétel, ha van megadva nyilvántartásba vevő jegyző név.

{% if notary_disp %} .....

{% endif %} notary Az áruházban megadott nyilvántartásba vevő jegyző nevét adja vissza.

{{ notary }} bankaccountnum_disp Csak akkor igaz a feltétel, ha van megadva bankszámlaszám.

{% if bankaccountnum_disp %} .....

{% endif %} bankaccountnum Az áruházban megadott bankszámlaszámot adja vissza.

{{ bankaccountnum }} company_iban_disp Csak akkor igaz a feltétel, ha az áruháznak van megadva IBAN száma.

{% if company_iban_disp %} .....

{% endif %} company_iban Az áruházban megadott IBAN számot adja vissza.

{{ company_iban }} contact_name_disp Csak akkor igaz a feltétel, ha van megadva kapcsolattartó név.

{% if contact_name_disp %} .....

{% endif %} contact_name Az áruházban megadott kapcsolattartó nevét adja vissza.

{{ contact_name }} contact_phone_disp Csak akkor igaz a feltétel, ha van megadva kapcsolattartó telefonszám.

{% if contact_phone_disp %} .....

{% endif %} contact_phone_number Az áruházban megadott kapcsolattartó telefonszámát adja vissza.

{{ contact_phone_number }} contact_email_disp Csak akkor igaz a feltétel, ha van megadva kapcsolattartó email cím.

{% if contact_email_disp %} .....

{% endif %} contact_email_address Az áruházban megadott kapcsolattartó email címét adja vissza.

{{ contact_email_address }} contact_email_replaced Az áruházban megadott kapcsolattartó email címét adja vissza, amelyben a @ karakter lecserélésre kerül [kukac] szövegre.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Információk oldal szekciójában az Email cím megjelenítés formátuma beállítással van lehetőséged módosítani.

{{ contact_email_address }} hosting_disp Csak akkor igaz a feltétel, ha a tárhely szolgáltató adatainak megjelenése be van kapcsolva.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Információk oldal szekcióban lévő A tárhely szolgáltató adatainak megjelenítése az információk oldalon kapcsolóval van lehetőséged beállítani.

{% if hosting_disp %} .....

{% endif %} hosting_name A hosting szolgáltató nevét adja vissza.

{{ hosting_name }} hosting_address A hosting szolgáltató címét adja vissza.

{{ hosting_address }} plus_data Az áruházban beállított plusz adatok tömbjét adja vissza.

{% for data in plus_data %} .....

{% endfor %} data.title Az adott áruház adat címét adja vissza.

{{ data.title }} data.value Az adott áruház adat értékét adja vissza.

{{ data.value }} order_min_disp Csak akkor igaz a feltétel, ha van beállítva minimális rendelési összeg.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Marketing lapfül További beállítások szekciójában lévő Minimum rendelési összeg beállítással lehet módosítani.

{% if order_min_disp %} .....

{% endif %} order_min_price_title A minimális rendelési összeg ár előtagját adja vissza.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Marketing lapfül További beállítások szekciójában lévő A minimum rendelési összeg mihez kapcsolódjon beállítással lehet módosítani.

{{ order_min_price_title }} order_min Az áruházban beállított minimális rendelési összeget adja vissza.

{{ order_min }} custom_content_contact_bottom_disp Csak akkor igaz a feltétel, ha az információk oldal elérhetőségek alatti szerkeszthető tartalom nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Tartalom legördülő menünél a Információk oldalon az Elérhetőségek alatt opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_contact_bottom_disp %} .....

{% endif %} custom_content_contact_bottom Az információk oldal elérhetőségek alatti szerkeszthető tartalmat adja vissza.

{{ custom_content_contact_bottom }} shipping_main_disp Csak akkor igaz a feltétel, ha nincs letiltva globálisan a szállítási módok megjelenítése az információk oldalon.

A globális letiltást a Beállítások / Alapbeállítások menüpont alatt a Marketing lapfül További beállítások szekciójában lévő Szállítási módok elrejtése az információk oldalon kapcsolóval lehet vezérelni.

{% if shipping_main_disp %} .....

{% endif %} payment_main_disp Csak akkor igaz a feltétel, ha legalább egy éles üzemű fizetési mód van az áruházban, amelynél be van állítva, hogy megjelenjen az információk oldalon.

{% if payment_main_disp %} .....

{% endif %} [shipping|payment]_methods Azon beállított szállítási és fizetési módok tömbjét adja vissza, melyek megjelenhetnek az információk oldalon.

{% for method in shipping_methods %} .....

{% endfor %} Fontos! A következő method előtagú mezők mind a szállítási, mind a fizetési módok esetén is értelmezve vannak.

method.id Az adott szállítási/fizetési mód azonosítóját adja vissza.

{{ method.id }} method.name Az adott szállítási/fizetési mód nevét adja vissza.

{{ method.name }} method.text_disp Csak akkor igaz a feltétel, ha az adott szállítási/fizetési módnak van megadva leírása.

{% if method.text_disp %} .....

{% endif %} method.text Az adott szállítási/fizetési mód leírását adja vissza.

{{ method.text }} method.img_disp Csak akkor igaz a feltétel, ha az adott szállítási/fizetési módhoz tartozik kép.

{% if method.img_disp %} .....

{% endif %} method.img_url Az adott szállítási/fizetési módhoz tartozó kép forrás URL-t adja vissza.

{{ method.img_url }} method.link_disp Csak akkor igaz a feltétel, ha az adott szállítási/fizetési módhoz tartozik link.

{% if method.link_disp %} .....

{% endif %} method.url Az adott szállítási/fizetési módhoz tartozó URL-t adja vissza.

{{ method.url }} method.alt Az adott szállítási/fizetési mód képéhez tartozó alt attribútum értékét adja vissza.

{{ method.alt }} method.target Az adott szállítási/fizetési mód link target attribútum értékét adja vissza.

{{ method.target }} Fontos! A módok költségeihez kapcsolódó mezők csak a szállítási módok esetén vannak értelmezve, így a további method és row előtagú mezők csak szállítási módok esetén használhatóak.

method.price_disp Csak akkor igaz a feltétel, ha az adott szállítási módnál van beállítva szállítási költség.

Ezeket a Beállítások / Fizetés, Szállítás, Logisztika / Szállítási költségek menüpont alatt a Szállítási mód legördülő menüben a megfelelő módot kiválasztva lehet módosítani a kívánt módon.

{% if method.price_disp %} .....

{% endif %} method.price_text Csak akkor igaz a feltétel, ha az adott szállítási módhoz fix szöveges szállítási költség tartozik.

{% if method.price_text %} .....

{% endif %} method.fix_text Az adott szállítási módhoz tartozó fix szállítási költség szövegét adja vissza.

{{ method.fix_text }} method.price_fix Csak akkor igaz a feltétel, ha az adott szállítási módhoz fix összegű szállítási költség tartozik.

{% if method.price_fix %} .....

{% endif %} method.price Az adott szállítási módhoz tartozó fix összegű szállítási költséget adja vissza.

{{ method.price }} method.money_type Az adott szállítási mód szállítási költségében meghatározott értékhez tartozó pénznemet adja vissza.

{{ method.money_type }} method.price_range Csak akkor igaz a feltétel, ha az adott szállítási mód sávos költségekkel rendelkezik.

{% if method.price_range %} .....

{% endif %} method.sum_price Csak akkor igaz a feltétel, ha az adott szállítási mód végösszegtől függő költségsávokkal rendelkezik.

{% if method.sum_price %} .....

{% endif %} method.sum_weight Csak akkor igaz a feltétel, ha az adott szállítási mód összsúlytól függő költségsávokkal rendelkezik.

{% if method.sum_weight %} .....

{% endif %} method.sum_qty Csak akkor igaz a feltétel, ha az adott szállítási mód termék darabszámtól függő költségsávokkal rendelkezik.

{% if method.sum_qty %} .....

{% endif %} method.price_rows Az adott szállítási mód költségsávjainak a tömbjét adja vissza.

{% for row in method.price_rows %} .....

{% endfor %} row.from Az adott költségsáv "tól" értékét adja vissza.

{{ row.from }} row.to Az adott költségsáv "ig" értékét adja vissza.

{{ row.to }} row.unit Az adott költségsávhoz tartozó mértékegységet adja vissza.

{{ row.unit }} row.price_disp Csak akkor igaz a feltétel, ha tartozik költség az adott költségsávhoz.

{% if row.price_disp %} .....

{% endif %} row.price Az adott költségsávhoz tartozó költséget adja vissza.

{{ row.price }} custom_content_shipping_disp Csak akkor igaz a feltétel, ha az információk oldal szállítási módok alatti szerkeszthető tartalom nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Tartalom legördülő menünél az Információk oldalon a Szállítási módok alatt opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_shipping_disp %} .....

{% endif %} custom_content_shipping Az információk oldal szállítási módok alatti szerkeszthető tartalmat adja vissza.

{{ custom_content_shipping }} custom_content_payment_disp Csak akkor igaz a feltétel, ha az információk oldal fizetési módok alatti szerkeszthető tartalom nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Tartalom legördülő menünél az Információk oldalon a Fizetési módok alatt opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_payment_disp %} .....

{% endif %} custom_content_payment Az információk oldal fizetési módok alatti szerkeszthető tartalmat adja vissza.

{{ custom_content_payment }} discount_main_disp Csak akkor igaz a feltétel, ha van beállítva globális kedvezmény az áruházban.

Ilyen kedvezményeket a Marketing / Kedvezmények / Végösszeg kedvezmény menüpont alatt a Kedvezmény az aktuális rendelés végösszege alapján és a Kedvezmény az összes eddigi rendelés összege alapján lapfülek alatt van lehetőséged megadni.

{% if discount_main_disp %} .....

{% endif %} discounts Az áruházban definiált kedvezmények tömbjét adja vissza.

{% for discount in discounts %} .....

{% endfor %} discount.for_actual_order Csak akkor igaz a feltétel, ha az adott kedvezmény Kedvezmény az aktuális rendelés végösszege alapján típusú.

{% if discount.for_actual_order %} .....

{% endif %} discount.for_all_order Csak akkor igaz a feltétel, ha az adott kedvezmény Kedvezmény az összes eddigi rendelés összege alapján típusú.

{% if discount.for_all_order %} .....

{% endif %} discount.discount_rows Az adott kedvezmény sorainak a tömbjét adja vissza.

{% for row in discount.discount_rows %} .....

{% endfor %} row.from Az adott kedvezmény sorhoz tartozó „tól” értéket adja vissza.

{{ row.from }} row.money_type Az adott kedvezmény sor összegeihez tartozó pénznemet adja vissza.

{{ row.money_type }} row.to Az adott kedvezmény sorhoz tartozó „ig” értéket adja vissza.

{{ row.to }} row.percent_disp Csak akkor igaz a feltétel, ha az adott kedvezmény sorhoz tartozik kedvezmény százalék.

{% if row.percent_disp %} .....

{% endif %} row.percent Az adott kedvezmény sorhoz tartozó kedvezmény százalékos értékét adja vissza.

{{ row.percent }} custom_content_discount_disp Csak akkor igaz a feltétel, ha az információk oldal kedvezmények alatti szerkeszthető tartalom nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Tartalom legördülő menünél az Információk oldalon a Kedvezmények alatt opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_discount_disp %} .....

{% endif %} custom_content_discount Az információk oldal kedvezmények alatti szerkeszthető tartalmat adja vissza.

{{ custom_content_discount }} mail_main_disp Csak akkor igaz a feltétel, ha be van kapcsolva a közvetlen email küldés funkció az áruházban.

A funkciót a Beállítások / Alapbeállítások menüpont alatt a Működés lapfül További beállítások szekciójában lévő Vásárló közvetlenül küldhet levelet az áruház adminisztrátorának kapcsolóval lehet vezérelni.

{% if mail_main_disp %} .....

{% endif %} mail_script A közvetlen levélküldés működéséhez szükséges szkriptet adja vissza.

{{ mail_script }} mail_form_start A közvetlen levélküldés működéséhez szükséges form elem nyitó tag-et adja vissza.

{{ mail_form_start }} mail_form_end A közvetlen levélküldés működéséhez szükséges form elem lezáró tag-et adja vissza.

{{ mail_form_end }} logged_name A bejelentkezett felhasználó nevét adja vissza.

{{ logged_name }} logged_email A bejelentkezett felhasználó email címét adja vissza.

{{ logged_email }} logged_phone A bejelentkezett felhasználó telefonszámát adja vissza.

{{ logged_phone }} recaptcha_content A reCaptcha működéséhez szükséges tartalmat adja vissza.

{{ recaptcha_content }} custom_content_mail_disp Csak akkor igaz a feltétel, ha az információk oldal email küldő űrlap alatti szerkeszthető tartalom nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Tartalom legördülő menünél az Információk oldalon az email küldő űrlap alatt opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_mail_disp %} .....

{% endif %} custom_content_mail Az információk oldal email küldő űrlap alatti szerkeszthető tartalmat adja vissza.

{{ custom_content_mail }} tab_default_disp Csak akkor igaz a feltétel, ha GET paraméterben kap lapfül azonosítót az oldal, például tab=payment.

{% if tab_default_disp %} .....

{% endif %} tab_default A GET paraméterben megkapott lapfül azonosítót adja vissza.

{{ tab_default }} custom_content_bottom_disp Csak akkor igaz a feltétel, ha az információk oldal alatti szerkeszthető tartalom nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Tartalom legördülő menünél az Információk oldal alja opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_bottom_disp %} .....

{% endif %} custom_content_bottom Az információk oldal alatti szerkeszthető tartalmat adja vissza.

{{ custom_content_bottom }} text.shipping A szállítási módok szekció címét adja vissza.

{{ text.shipping }} Szállítás text.contact Az elérhetőségek szekció címét adja vissza.

{{ text.contact }} Elérhetőség text.payment A fizetési módok szekció címét adja vissza.

{{ text.payment }} Fizetés text.discount A kedvezmények szekció címét adja vissza.

{{ text.discount }} Kedvezmény text.contact_us A kapcsolatfelvétel szekció címét adja vissza.

{{ text.contact_us }} Kapcsolatfelvétel text.company_name A cégnév címke feliratát adja vissza.

{{ text.company_name }} Cégnév / Név text.address A cím címke feliratát adja vissza.

{{ text.address }} Cím text.personal_delivery A személyes átvétel címke feliratát adja vissza.

{{ text.personal_delivery }} Személyes átvétel itt text.opening_hours A nyitvatartási idő címke feliratát adja vissza.

{{ text.opening_hours }} NYitvatartási idő text.closed A zárva címke feliratát adja vissza.

{{ text.closed }} Zárva text.phone A telefon címke feliratát adja vissza.

{{ text.phone }} Telefon text.fax A fax címke feliratát adja vissza.

{{ text.fax }} Fax text.email Az email címke feliratát adja vissza.

{{ text.email }} E-mail text.website A weboldal címke feliratát adja vissza.

{{ text.website }} Weboldal text.vat_number Az adószám címke feliratát adja vissza.

{{ text.vat_number }} Adószám text.eu_vat_number Az EU adószám címke feliratát adja vissza.

{{ text.eu_vat_number }} EU adószám text.company_registration_number A cégjegyzék száma címke feliratát adja vissza.

{{ text.company_registration_number }} Cégjegyzék szám text.company_registry_court A cégjegyzéket vezető bíróság címke feliratát adja vissza.

{{ text.company_registry_court }} Cégjegyzéket vezető bíróság text.registration_number A nyilvántartási szám címke feliratát adja vissza.

{{ text.registration_number }} Nyilvántartási szám text.operating_licence_number A működési engedély száma címke feliratát adja vissza.

{{ text.operating_licence_number }} Működési engedély száma text.registration_date A nyilvántartásba vétel dátuma címke feliratát adja vissza.

{{ text.registration_date }} Nyilvántartásba vétel dátuma text.registrar A nyilvántartásba vevő jegyző címke feliratát adja vissza.

{{ text.registrar }} Nyilvántartásba vevő jegyző text.bank_account_num A bankszámlaszám címke feliratát adja vissza.

{{ text.bank_account_num }} Bankszámlaszám text.iban Az IBAN szám címke feliratát adja vissza.

{{ text.iban }} IBAN text.contact_name A kapcsolattartó név címke feliratát adja vissza.

{{ text.contact_name }} Kapcsolattartó neve text.contact_phone A kapcsolattartó telefonszáma címke feliratát adja vissza.

{{ text.contact_phone }} Kapcsolattartó telefonszáma text.contact_email A kapcsolattartó email cím címke feliratát adja vissza.

{{ text.contact_email }} Kapcsolattartó e-mail címe text.shosting_service A webhosting szolgáltató címke feliratát adja vissza.

{{ text.hosting_service }} Webhosting szolgáltató text.minimum_order_price A minimális rendelésösszeg címke feliratát adja vissza.

{{ text.minimum_order_price }} A minimum rendelés összege text.shipping_cost A szállítási költség feliratát adja vissza.

{{ text.shipping_cost }} Szállítási költség text.order_total_price A megrendelés végösszeg feliratát adja vissza.

{{ text.order_total_price }} Megrendelés végösszeg text.free Az ingyenes feliratot adja vissza.

{{ text.free }} Ingyenes! text.customer_informations_link A vásárlói tájékoztató link szövegét adja vissza.

{{ text.customer_informations_link }} Vásárló tájékoztatóhoz KLIKK IDE text.discount A kedvezmény feliratát adja vissza.

{{ text.discount }} Kedvezmény text.name A név mező feliratát adja vissza.

{{ text.name }} Név text.email Az email cím mező feliratát adja vissza.

{{ text.email }} E-mail text.phone_number A telefonszám mező feliratát adja vissza.

{{ text.phone_number }} Telefonszám text.subject A tárgy mező feliratát adja vissza.

{{ text.subject }} Tárgy text.message Az üzenet mező feliratát adja vissza.

{{ text.message }} Üzenet text.accept_privacy_policy Az adatvédelmi nyilatkozat elfogadó jelölőnégyzet feliratát adja vissza.

{{ text.accept_privacy_policy }} Hozzájárulok az adataim kezeléséhez és elfogadom az Adatkezelési tájékoztatót.

text.button_send A küldés gomb feliratát adja vissza.

{{ text.button_send }} Küldés text.order_only_in_opening_hours A nyitvatartási időben való rendelésre felhívó szöveget adja vissza.

{{ text.order_only_in_opening_hours }} Rendelni csak nyitvatartási időben lehet!

---

*Original source: [https://unas.hu/tudastar/design/informaciok-oldaltartalom](https://unas.hu/tudastar/design/informaciok-oldaltartalom)*
