# Regisztráció oldaltartalom

> **Source:** https://unas.hu/tudastar/design/regisztracio-oldaltartalom  
> **Crawled:** 2025-09-17T08:13:20.668Z

---

Regisztráció oldaltartalom A regisztráció oldal egy összetett sablon, amely több feladatot lát el.

Elsődleges feladata az új vásárlók regisztrálása, de ugyanezen az oldalon történik a meglévő vásárló adatainak a módosítása illetve a regisztráció nélküli vásárlás során az adatmegadáshoz is ez az oldal használatos.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Adatok megadása megadása szekciójában lévő Vásárlás típusa beállítással lehet módosítani.

A sablonhoz tartozó fájl: content_reg_1.html Fontos! A regisztráció oldal némely lapfüle csak látszólag tartozik az oldalhoz, azonban egy teljesen másik oldalra mutat, csak a lapfüles elrendezés felhasználásra került a működéshez.

Ilyen a Kedvencek,Mentett szűrések, Kedvezmények vagy a Megrendelések.

no_reg Csak akkor igaz a feltétel, ha regisztráció nélküli vásárlás folyamatban van.

{% if no_reg %} .....

{% endif %} reg Csak akkor igaz a feltétel, ha regisztráció van folyamatban.

{% if reg %} .....

{% endif %} mod Csak akkor igaz a feltétel, ha adatmódosítás van folyamatban.

{% if mod %} .....

{% endif %} tabs_disp Csak akkor igaz a feltétel, ha profil oldalról jutott a regisztrációs oldalra, kvázi adatmódosítás történik valamint ha legalább egy lapfül van, ami megjelenik az oldalon.

{% if tabs_disp %} .....

{% endif %} tab_orders_disp Csak akkor igaz a feltétel, ha belépett a vásárló.

{% if tab_orders_disp %} .....

{% endif %} tab_modify_disp Csak akkor igaz a feltétel, ha belépett a vásárló.

{% if tab_modify_disp %} .....

{% endif %} tab_discount_disp Csak akkor igaz a feltétel, ha a belépett vásárlónak valamilyen kedvezménye van.

Ezeket a Marketing / Kedvezmények / Végösszeg kedvezmény illetve a Marketing / Pontgyűjtés menüpontok alatt van lehetőséged beállítani és megadni.

{% if tab_discount_disp %} .....

{% endif %} tab_saved_cards_disp Csak akkor igaz a feltétel, ha legalább egy olyan fizetési mód van az áruházban, aminél be van állítva a oneclick fizetési lehetőség.

Ezt a Beállítások / Fizetés, Szállítás, Logisztika / Fizetési módok menüpont alatt az adott speciális fizetési mód adatlapján a Kártyatárolási lehetőségek beállításnál tudod módosítani.

{% if tab_saved_cards_disp %} .....

{% endif %} tab_favourites_disp Csak akkor igaz a feltétel, ha az áruházban be van kapcsolva a kedvencek funkció.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Termék megjelenések szekciójában lévő Termék funkciók használata beállításhoz tartozó Kedvencekhez adom jelölőnégyzettel van lehetőséged beállítani.

{% if tab_favourites_disp %} .....

{% endif %} tab_saved_filters_disp Csak akkor igaz a feltétel, ha be van kapcsolva a menthető szűrés funkció.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Működés lapfül Szűrés szekciójában van lehetőséged módosítani az A vásárló elmentheti a szűrést beállítással.

{% if tab_saved_filters_disp %} .....

{% endif %} tab_customer_addresses_disp Csak akkor igaz a feltétel, ha a engedélyezve van, hogy a vásárló több címet is felvihessen a profiljában.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Regisztráció szekció alatt lévő Több szállítási és számlázási cím kezelése beállítással van lehetőséged kapcsolni.

{% if tab_customer_addresses_disp %} .....

{% endif %} tab_subscriptions_disp Csak akkor igaz a feltétel, ha a Termék előfizetés VIP+ funkcióra előfizettél és be van kapcsolva az előfizetés funkció.

{% if tab_subscriptions_disp %} .....

{% endif %} tab_saved_delivery_points_disp Csak akkor igaz a feltétel, ha a csomagpontok tárolásához tartozó funkció aktív.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Fizetés, szállítás, ellenőrzés szekciójában találod Választott csomagpont mentése visszatérő vásárláshoz néven.

{% if tab_saved_delivery_points_disp %} .....

{% endif %} tab_saved_delivery_points_url Az csomagpontokra mutató link URL-jét adja vissza.

{{ tab_saved_delivery_points_url }} tab_subscriptions_url Az előfizetések listájára mutató link URL-jét adja vissza.

{{ tab_subscriptions_url }} tab_customer_addresses_url A címek lapfülhöz tartozó link URL-t adja vissza.

{{ tab_customer_addresses_url }} tab_saved_cards_url A tárolt kártyák lapfülhöz tartozó link URL-t adja vissza.

{{ tab_saved_cards_url }} tab_favourites_url A kedvencek lapfülhöz tartozó link URL-t adja vissza.

{{ tab_favourites_url }} tab_saved_filters_url A mentett szűrések lapfülhöz tartozó link URL-t adja vissza.

{{ tab_saved_filters_url }} tab_logout_url A kilépés lapfülhöz tartozó link URL-t adja vissza.

{{ tab_logout_url }} tab_discount_url A kedvezmények lapfülhöz tartozó link URL-t adja vissza.

{{ tab_discount_url }} tab_orders_url A megrendelések lapfülhöz tartozó link URL-t adja vissza.

{{ tab_orders_url }} tab_modify_url Az adatmódosítás lapfülhöz tartozó link URL-t adja vissza.

{{ tab_modify_url }} orderflow_disp Csak akkor igaz a feltétel, ha megrendelés folyamatról van szó (tehát nem belépett vásárló adatmódosításáról).

{% if orderflow_disp %} .....

{% endif %} orderflow A megrendelési folyamat részt adja vissza egyben.

A folyamatjelző a Megrendelés lépései sablon szerint jelenik meg.

{{ orderflow }} form_start A regisztráció oldal működéséhez szükséges form elem nyitó tag-et adja vissza.

{{ form_start }} form_end A regisztráció oldal működéséhez szükséges form elem lezáró tag-et adja vissza.

{{ form_end }} Fontos! A regisztráció oldal esetében a szerkeszthető tartalmak eltérőek lehetnek, ez függ attól, hogy milyen típusú az oldal, így külön tartalom van a Regisztráció, Regisztráció nélküli vásárlás és az Adatmódosítás esetén is.

Az adott szerkeszthető tartalmat az adott elnevezést követő szerkeszthető tartalomban van lehetőséged módosítani.

custom_content_top_disp Csak akkor igaz a feltétel, ha az adott típusú oldal feletti szerkeszthető tartalom nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Tartalom legördülő menünél a Regisztráció oldal teteje / Adatmódosítás oldal teteje / Regisztráció nélküli vásárlás esetén adatmegadás oldal teteje opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_top_disp %} .....

{% endif %} custom_content_top Az adott típusú oldal feletti szerkeszthető tartalmat adja vissza.

{{ custom_content_top }} custom_content_bottom_disp Csak akkor igaz a feltétel, ha az adott típusú oldal alatti szerkeszthető tartalom nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Tartalom legördülő menünél a Regisztráció oldal alja / Adatmódosítás oldal alja / Regisztráció nélküli vásárlás esetén adatmegadás oldal alja opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_bottom_disp %} .....

{% endif %} custom_content_bottom Az adott típusú oldal alatti szerkeszthető tartalmat adja vissza.

{{ custom_content_bottom }} main_script A regisztrációs oldalak működéséhez szükséges szkriptet adja vissza.

{{ main_script }} reg_disp Csak akkor igaz a feltétel, ha ténylegesen regisztrációs folyamat zajlik.

{% if reg_disp %} .....

{% endif %} Fontos! A továbbiakban több olyan mező is előfordul, amely már korábban megadásra került vagy már rögzített értéket ad vissza.

Ezeknél olyan adatokat kap vissza, amelyeket a látogató beküldött a regisztráció során POST metódussal, azonban hibás volt a form és visszakerült a regisztráció oldalra valamilyen hibaüzenettel.

Ilyenkor az előtte megadott értéket kapja vissza valamint adatmódosítás esetén a már sikeresen rögzített adatot.

company_disp Csak akkor igaz a feltétel, ha az áruházban be van kapcsolva a vásárló típus választási lehetőség.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Regisztráció szekciójában a Vásárló típus választási lehetőség beállítással van lehetőséged ki- és bekapcsolni.

Ezen felül külön állítható, hogy milyen típusok közül választhat a vásárló.

{% if company_disp %} .....

{% endif %} company_checked Csak akkor igaz a feltétel, ha a cég van kiválasztva a vásárló típus előválasztóban.

{% if company_checked %} .....

{% endif %} choose_company_error_text A vásárló típus előválasztóval kapcsolatos hiba szövegét adja vissza.

{{ choose_company_error_text }} choose_company_error_disp Csak akkor igaz a feltétel, ha a vásárló típus előválasztó kitöltésénél probléma volt.

{% if choose_company_error_disp %} .....

{% endif %} choose_company_disable_check Csak akkor igaz a feltétel, ha be van állítva, hogy alapértelmezetten ne legyen kijelölve opció a vásárló típus előválasztóban.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Regisztráció szekciójában lévő A vásárló típus választásnál ne legyen kijelölve semmi beállítás kapcsolójával lehet vezérelni.

{% if choose_company_disable_check %} .....

{% endif %} other_customers_without_vat_number_disp Csak akkor igaz a feltétel, ha az Egyéb, adószámmal nem rendelkező vásárló is kiválasztható a vásárlói típusoknál a regisztráció során.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Regisztráció szekciójában a Vásárló típus választási lehetőség beállításnál tudod módosítani.

{% if other_customers_without_vat_number_disp %} .....

{% endif %} other_customers_without_vat_number_checked Csak akkor igaz a feltétel, ha a vásárló a Egyéb, adószámmal nem rendelkező vásárló opciót kiválasztotta.

{% if other_customers_without_vat_number_checked %} .....

{% endif %} username_disp Csak akkor igaz a feltétel, ha be van állítva a felhasználónév alapú azonosítás az áruházban.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Belépés szekciójában a Vásárló azonosítás beállítással van lehetőséged módosítani.

{% if username_disp %} .....

{% endif %} username_error_disp Csak akkor igaz a feltétel, ha probléma volt a megadott felhasználónévvel az űrlap beküldésekor.

{% if username_error_disp %} .....

{% endif %} username_error_text A felhasználónévvel kapcsolatos hibaüzenetet adja vissza.

{{ username_error_text }} username A korábban beküldött vagy már rögzített felhasználónevet adja vissza.

{{ username }} username_readonly Csak akkor igaz a feltétel, ha a felhasználónév értéke regisztráció után már nem módosítható.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Profil szekciójában a Vásárló mely adatait ne módosíthassa beállítással van lehetőséged módosítani.

{% if username_readonly %} .....

{% endif %} email_disp Csak akkor igaz a feltétel, ha nem regisztráció nélküli vásárlásról van szó.

{% if email_disp %} .....

{% endif %} email_error_disp Csak akkor igaz a feltétel, ha probléma volt a megadott email címmel.

{% if email_error_disp %} .....

{% endif %} email_error_text A email címmel kapcsolatos hibaüzenetet adja vissza.

{{ email_error_text }} email A korábban beküldött vagy már rögzített email címet adja vissza.

{{ email }} email_readonly Csak akkor igaz a feltétel, ha az email cím mező regisztráció után nem módosítható.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Profil szekciójában a Vásárló mely adatait ne módosíthassa beállítással van lehetőséged módosítani.

{% if email_readonly %} .....

{% endif %} password_disp Csak akkor igaz a feltétel, ha regisztrációhoz kötött vásárlási folyamat zajlik.

{% if password_disp %} .....

{% endif %} password_error_disp Csak akkor igaz a feltétel, ha probléma volt a megadott jelszavakkal.

{% if password_error_disp %} .....

{% endif %} password_error_text A jelszavakkal kapcsolatos hibaüzenetet adja vissza.

{{ password_error_text }} password A korábban beküldött vagy már rögzített jelszót adja vissza.

{{ password }} password_again A korábban beküldött vagy már rögzített jelszó ismétlést adja vissza.

{{ password_again }} customer_groups_disp Csak akkor igaz a feltétel, ha be van állítva, hogy a vásárló kiválaszthatja melyik vásárlói csoportba kerüljön a regisztráció során.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Regisztráció szekciójában a Regisztrációkor a vásárló választhasson vásárló csoportot beállítással van lehetőséged módosítani.

{% if customer_groups_disp %} .....

{% endif %} Fontos! A vásárló csak akkor tud választani a vásárlói csoportok közül a regisztráció során, ha a funkció aktív és a vásárlói csoportok közül legalább egy esetében be van állítva, hogy Vásárló felületen választható! customer_groups_selected Csak akkor igaz a feltétel, ha még nem választott a vásárló vásárlói csoportot a regisztráció során.

{% if customer_groups_selected %} .....

{% endif %} customer_groups A vásárló által kiválasztható vásárlói csoportok tömbjét adja vissza.

{% for customer_group in customer_groups %} .....

{% endfor %} customer_group.id Az adott vásárlói csoport azonosítóját adja vissza.

{{ customer_group.id }} customer_group.name Az adott vásárlói csoport nevét adja vissza.

{{ customer_group.name }} customer_group.selected Csak akkor igaz a feltétel, ha az adott vásárlói csoport van kiválasztva.

{% if customer_group.selected %} .....

{% endif %} contact_disp Csak akkor igaz a feltétel, ha regisztráció nélküli vásárlási folyamat zajlik.

{% if contact_disp %} .....

{% endif %} contact_email_disp Csak akkor igaz a feltétel, ha regisztráció nélküli vásárlási folyamatban kéri be az email címet.

{% if contact_email_disp %} .....

{% endif %} contact_email_error_disp Csak akkor igaz a feltétel, ha regisztráció nélküli vásárlási folyamatban probléma volt a megadott email címmel.

{% if contact_email_error_disp %} .....

{% endif %} contact_email_error_text A kapcsolattartó email címmel kapcsolatos hiba üzenetét adja vissza.

{{ contact_email_error_text }} contact_name_disp Csak akkor igaz a feltétel, ha be van állítva, hogy bekérje a vásárlótól a kapcsolattartó nevet.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Regisztráció szekciójában a Vásárló regisztrációnál mely adatokat kérjük be beállítással van lehetőséged módosítani.

{% if contact_name_disp %} .....

{% endif %} contact_name_error_disp Csak akkor igaz a feltétel, ha probléma volt a megadott kapcsolattartó névvel.

{% if contact_name_error_disp %} .....

{% endif %} contact_name A korábban beküldött vagy már rögzített kapcsolattartó nevet adja vissza.

{{ contact_name }} contact_phone_disp Csak akkor igaz a feltétel, ha beállításra került a vásárlói telefonszám bekérése.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Regisztráció szekciójában a Vásárló regisztrációnál mely adatokat kérjük be beállítással van lehetőséged módosítani.

{% if contact_phone_disp %} .....

{% endif %} contact_phone_error_disp Csak akkor igaz a feltétel, ha probléma volt a megadott kapcsolattartó telefonszámmal.

{% if contact_phone_error_disp %} .....

{% endif %} contact_phone_error_text A telefonszámmal kapcsolatos hiba üzenetét adja vissza.

{{ contact_phone_error_text }} contact_phone_country A korábban beküldött vagy már rögzített kapcsolattartói telefonszám előhívóját adja vissza.

{{ contact_phone_country }} contact_phone_sub A korábban beküldött vagy már rögzített kapcsolattartói telefonszámot adja vissza, előhívó nélkül.

{{ contact_phone_sub }} contact_mobile_disp Csak akkor igaz a feltétel, ha beállításra került a vásárlói mobiltelefonszám bekérés.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Regisztráció szekciójában a Vásárló regisztrációnál mely adatokat kérjük be beállítással van lehetőséged módosítani.

{% if contact_mobile_disp %} .....

{% endif %} contact_mobile_error_disp Csak akkor igaz a feltétel, ha probléma volt a megadott kapcsolattartó mobiltelefonszámmal.

{% if contact_mobile_error_disp %} .....

{% endif %} contact_mobile_error_text A mobiltelefonszámmal kapcsolatos hiba üzenetét adja vissza.

{{ contact_mobile_error_text }} contact_mobile_country A korábban beküldött vagy már rögzített kapcsolattartói mobiltelefonszám előhívóját adja vissza.

{{ contact_mobile_country }} contact_mobile_sub A korábban beküldött vagy már rögzített kapcsolattartói mobiltelefonszámot adja vissza, előhívó nélkül.

{{ contact_mobile_sub }} Fontos! A következő részben két fő egység elemeit találja, amelyek teljes mértékig egységesen viselkednek, ezek a Számlázási adatok és a Szállítási adatok.

A mezők elnevezései egységesek, azonban vannak olyan mezők, amelyek csak az adott típusnál értelmezettek.

Ezek megjelenésének sorrendjét a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Adatok megadása szekciójában a Vásárló adatok megadásakor a számlázási vagy a szállítási adatokat kell először megadni beállítással van lehetőséged módosítani.

Ennek értelmében van lehetőség beállítani az elsődleges primary és másodlagos secondary adatok megjelenését.

[primary|secondary]_disp Csak akkor igaz a feltétel, ha van elsődleges/másodlagos adatmegadási lehetőség, mely alatt a szállítási és számlázási adatok értendőek.

{% if primary_disp %} .....

{% endif %} [primary|secondary] Az elsődleges/másodlagos szállítási/számlázási mód azonosítóját adja vissza.

{{ primary }} [primary|secondary]_title Az elsődleges/másodlagos szállítási/számlázási mód címét adja vissza.

{{ primary_title }} select_address_disp Csak akkor igaz a feltétel, ha be van állítva, hogy a vásárló több szállítási/számlázási címet adhat meg.

Ezt a funkciót a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Regisztráció szekciójában a Több szállítási és számlázási cím kezelése beállítással van lehetőséged ki- és bekapcsolni.

{% if select_address_disp %} .....

{% endif %} [primary|secondary]_addresses_hide_select Csak akkor igaz a feltétel, ha nincs egyetlen elsődleges/másodlagos szállítási/számlázási cím megadva.

{% if primary_addresses_hide_select %} .....

{% endif %} [primary|secondary]_hidden_value Az elsődleges/másodlagos cím választó működéséhez szükséges értéket adja vissza {{ primary_hidden_value }} [primary|secondary]_addresses Az elsődleges/másodlagos szállítási/számlázási címek tömbjét adja vissza.

{% for option in primary_addresses %} .....

{% endfor %} option.value Az adott szállítási/számlázási cím opcióhoz tartozó értéket adja vissza.

{{ option.value }} option.selected Csak akkor igaz a feltétel, ha az adott szállítási/számlázási cím opció a kiválasztott.

{% if option.selected %} .....

{% endif %} option.name Az adott szállítási/számlázási cím opcióhoz tartozó nevet adja vissza.

{{ option.name }} [primary|secondary]_name_disp Csak akkor igaz a feltétel, ha bekéri az elsődleges/másodlagos szállítási/számlázási nevet.

{% if primary_name_disp %} .....

{% endif %} [primary|secondary]_name_error_disp Csak akkor igaz a feltétel, ha probléma van az elsődleges/másodlagos szállítási/számlázási névvel.

{% if primary_name_error_disp %} .....

{% endif %} [primary|secondary]_name A korábban beküldött vagy már rögzített elsődleges/másodlagos szállítási/számlázási nevet adja vissza.

{{ primary_name }} [primary|secondary]_readonly Az elsődleges/másodlagos szállítási/számlázási cím regisztráció utáni módosíthatóságát befolyásolja, a readonly attribútumot adja vissza.

{{ primary_readonly }} readonly=”yes” [primary|secondary]_country_disp Csak akkor igaz a feltétel, ha beállításra került a vásárlói elsődleges/másodlagos szállítási/számlázási címhez tartozó ország bekérés.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Regisztráció szekciójában a Vásárló regisztrációnál mely adatokat kérjük be beállítással van lehetőséged módosítani.

{% if primary_country_disp %} .....

{% endif %} [primary|secondary]_country_error_disp Csak akkor igaz a feltétel, ha probléma van az elsődleges/másodlagos szállítási/számlázási címhez tartozó országgal.

{% if primary_country_error_disp %} .....

{% endif %} [primary|secondary]_country_options Az elsődleges/másodlagos szállítási/számlázási címhez tartozó országválasztó választható opcióinak tömbjét adja vissza.

{% for option in primary_country_options %} .....

{% endfor %} option.selected Csak akkor igaz a feltétel, ha az adott ország van jelenleg kiválasztva.

{% if option.selected %} .....

{% endif %} option.value Az adott országhoz tartozó értéket adja vissza.

{{ option.value }} option.disabled Csak akkor igaz a feltétel, ha az adott ország nem választható.

{% if option.disabled %} .....

{% endif %} option.rel Az adott országhoz tartozó rel attribútum értékét adja vissza.

{{ option.rel }} option.name Az adott ország nevét adja vissza.

{{ option.name }} [primary|secondary]_zip_disp Csak akkor igaz a feltétel, ha beállításra került a vásárlói elsődleges/másodlagos szállítási/számlázási címhez tartozó irányítószám bekérés.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Regisztráció szekciójában a Vásárló regisztrációnál mely adatokat kérjük be beállítással van lehetőséged módosítani.

{% if primary_zip_disp %} .....

{% endif %} [primary|secondary]_zip_error_disp Csak akkor igaz a feltétel, ha probléma van a megadott elsődleges/másodlagos szállítási/számlázási irányítószámmal.

{% if primary_zip_error_disp %} .....

{% endif %} [primary|secondary]_zip_error_text Az elsődleges/másodlagos szállítási/számlázási irányítószámhoz kapcsolódó hiba üzenetét adja vissza.

{{ primary_zip_error_text }} check_zip Csak akkor igaz a feltétel, ha a megadott irányítószámokat ellenőrizni kell automatikusan.

Ez magyarországi cím esetén megfelelő irányítószám megadásánál a Megye és a Város értékek automatikus kitöltését vonja maga után.

{% if check_zip %} .....

{% endif %} [primary|secondary]_zip A korábban beküldött vagy már rögzített elsődleges/másodlagos szállítási/számlázási irányítószámot adja vissza.

{{ primary_zip }} [primary|secondary]_county_disp Csak akkor igaz a feltétel, ha beállításra került a vásárlói elsődleges/másodlagos szállítási/számlázási címhez tartozó megye/állam/tartomány bekérése.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Regisztráció szekciójában a Vásárló regisztrációnál mely adatokat kérjük be beállítással van lehetőséged módosítani.

{% if primary_county_disp %} .....

{% endif %} [primary|secondary]_county_error_disp Csak akkor igaz a feltétel, ha probléma van a megadott elsődleges/másodlagos szállítási/számlázási megyével/állammal/tartománnyal.

{% if primary_county_error_disp %} .....

{% endif %} [primary|secondary]_county_title Az elsődleges/másodlagos szállítási/számlázási megye/állam/tartomány címkéjét adja vissza.

{{ primary_county_title }} [primary|secondary]_county A korábban beküldött vagy már rögzített elsődleges/másodlagos szállítási/számlázási megyét/államot/tartományt adja vissza.

{{ primary_county }} [primary|secondary]_city_disp Csak akkor igaz a feltétel, ha bekéri az elsődleges/másodlagos szállítási/számlázási várost.

{% if primary_city_disp %} .....

{% endif %} [primary|secondary]_city_error_disp Csak akkor igaz a feltétel, ha probléma van a megadott elsődleges/másodlagos szállítási/számlázási várossal.

{% if primary_city_error_disp %} .....

{% endif %} [primary|secondary]_city A korábban beküldött vagy már rögzített elsődleges/másodlagos szállítási/számlázási várost adja vissza.

{{ primary_city }} [primary|secondary]_street_disp Csak akkor igaz a feltétel, ha az elsődleges/másodlagos szállítási/számlázási utcát bekéri.

{% if primary_street_disp %} .....

{% endif %} [primary|secondary]_street_error_disp Csak akkor igaz a feltétel, ha probléma van a megadott elsődleges/másodlagos szállítási/számlázási utcával.

{% if primary_street_error_disp %} .....

{% endif %} [primary|secondary]_street A korábban beküldött vagy már rögzített elsődleges/másodlagos szállítási/számlázási utcát adja vissza.

{{ primary_street }} [primary|secondary]_vat_disp Csak akkor igaz a feltétel, ha aktív a vásárló típus előválasztó vagy bekérésre kerül a vásárlótól az adószám és az elsődleges/másodlagos cím a számlázási cím.

Az adószám bekérését a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Regisztráció szekciójában a Vásárló regisztrációnál mely adatokat kérjük be beállítással van lehetőséged módosítani.

A vásárló típus előválasztót a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Regisztráció szekciójában a Vásárló típus választási lehetőség beállítással van lehetőséged ki- és bekapcsolni.

{% if primary_vat_disp %} .....

{% endif %} [primary|secondary]_vat_error_disp Csak akkor igaz a feltétel, ha probléma volt az elsődleges/másodlagos számlázási címnél megadott adószámmal.

{% if primary_vat_error_disp %} .....

{% endif %} [primary|secondary]_vat_error_text Az elsődleges/másodlagos szállítási/számlázási adószámhoz kapcsolódó hiba üzenetét adja vissza.

{{ primary_vat_error_text }} [primary|secondary]_vat A korábban beküldött vagy már rögzített elsődleges/másodlagos adószámot adja vissza.

{{ primary_vat }} [primary|secondary]_eu_vat_disp Csak akkor igaz a feltétel, ha aktív a vásárló típus előválasztó vagy bekérésre kerül a vásárlótól a közösségi (EU) adószám és az elsődleges/másodlagos cím a számlázási cím.

Az adószám bekérését a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Regisztráció szekciójában a Vásárló regisztrációnál mely adatokat kérjük be beállítással van lehetőséged módosítani.

A cég előválasztót a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Regisztráció szekciójában a Vásárló típus választási lehetőség beállítással van lehetőséged ki- és bekapcsolni.

{% if primary_eu_vat_disp %} .....

{% endif %} [primary|secondary]_eu_vat_error_disp Csak akkor igaz a feltétel, ha probléma volt az elsődleges/másodlagos számlázási címnél megadott közösségi (EU) adószámmal.

{% if primary_eu_vat_error_disp %} .....

{% endif %} [primary|secondary]_eu_vat_error_text Az elsődleges/másodlagos szállítási/számlázási címhez tartozó közösségi (EU) adószámhoz kapcsolódó hiba üzenetét adja vissza.

{{ primary_eu_vat_error_text }} [primary|secondary]_eu_vat A korábban beküldött vagy már rögzített elsődleges/másodlagos címhez tartozó közösségi (EU) adószámot adja vissza.

{{ primary_eu_vat }} same_address_disp Csak akkor igaz a feltétel, ha különböző szállítási és számlázási címet lehet megadni.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Adatok megadása szekciójában a A vásárló csak egyféle címet adhat meg (csak szállítási vagy számlázási adatok) beállítással van lehetőséged módosítani.

{% if same_address_disp %} .....

{% endif %} same_address_checked Csak akkor igaz a feltétel, ha a szállítási és számlázási cím megegyezőségét szabályozó jelölőnégyzet aktív vagy be van állítva, hogy alapesetben be legyen jelölve új regisztrációnál.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Adatok megadása szekciójában a "A szállítási adatok megegyeznek a számlázási adatokkal" lehetőség alap esetben be legyen jelölve beállítással van lehetőséged módosítani.

{% if same_address_checked %} .....

{% endif %} customer_params_disp Csak akkor igaz a feltétel, ha van megadva vásárlói paraméter az áruházban.

{% if customer_params_disp %} .....

{% endif %} customer_params A vásárlói paraméterek tömbjét adja vissza.

{% for param in customer_params %} .....

{% endfor %} param.id Az adott vásárlói paraméter azonosítóját adja vissza.

{{ param.id }} param.error_disp Csak akkor igaz a feltétel, ha az adott vásárlói paraméterrel probléma volt.

{% if param.error_disp %} .....

{% endif %} param.title Az adott vásárlói paraméter címét adja vissza.

{{ param.title }} param.value Az adott vásárlói paraméter értékét adja vissza.

{{ param.value }} param.radio_disp Csak akkor igaz a feltétel, ha az adott vásárlói paraméter rádiógomb típusú.

{% if param.radio_disp %} .....

{% endif %} param.radio_options Az adott vásárlói paraméter választási lehetőségeinek a tömbjét adja vissza.

{% for option in param.radio_options %} .....

{% endfor %} option.value Az adott vásárlói paraméter adott választási lehetőségének értékét adja vissza.

{{ option.value }} option.checked Csak akkor igaz a feltétel, ha az adott vásárlói paraméter adott választási lehetősége került kiválasztásra.

{% if option.checked %} .....

{% endif %} option.text Az adott vásárlói paraméter adott választási lehetőségének feliratát adja vissza.

{{ option.text }} checkbox_disp Csak akkor igaz a feltétel, ha legalább egy működéssel kapcsolatos jelölőnégyzet megjelenik a regisztrációs űrlapon a lentebb leírtak közül.

{% if checkbox_disp %} .....

{% endif %} newsletter_disp Csak akkor igaz a feltétel, ha regisztrációkor elfogadhatja a vásárló a hírlevélre feliratkozást.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Regisztráció szekciójának Vásárló a regisztrációnál igényelhet hírlevelet beállításával van lehetőséged módosítani.

{% if newsletter_disp %} .....

{% endif %} newsletter_error_disp Csak akkor igaz a feltétel, ha probléma van a hírlevélre iratkozás elfogadásával.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Regisztráció szekciójának Email cím létezésének ellenőrzése hírlevél feliratkozáskor beállítás befolyásolhatja.

{% if newsletter_error_disp %} .....

{% endif %} newsletter_checked Csak akkor igaz a feltétel, ha be van jelölve a hírlevélre iratkozás jelölőnégyzet.

Ennek alapértékét a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Regisztráció szekciójának Vásárló regisztrációnál hírlevél igénylés alapállapota beállításával van lehetőséged módosítani.

{% if newsletter_checked %} .....

{% endif %} profile_disp Csak akkor igaz a feltétel, ha be van kapcsolva a profilalkotás funkció.

Ezt a Beállítások / Vásárlási feltételek / Adatkezelési beállítások menüpont alatt a Profilalkotás lapfül Engedélyeznie kell-e a vásárlónak a profilalkotást regisztrációkor beállítással van lehetőséged ki- és bekapcsolni.

{% if profile_disp %} .....

{% endif %} profile_error_disp Csak akkor igaz a feltétel, ha probléma van a profilalkotás elfogadásával.

{% if profile_error_disp %} .....

{% endif %} profile_checked Csak akkor igaz a feltétel, ha be van jelölve a profilalkotás jelölőnégyzet.

{% if profile_checked %} .....

{% endif %} terms_disp Csak akkor igaz a feltétel, ha aktív az adatvédelmi tájékoztató elfogadásához kapcsolódó funkció megjelenítése.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Adatok megadása szekciójában a Vásárló adatainak megadásánál az áruház szabályzatának elfogadása beállítás segítségével lehet módosítani.

{% if terms_disp %} .....

{% endif %} terms_error_disp Csak akkor igaz a feltétel, ha probléma volt az adatvédelmi tájékoztató elfogadásával.

{% if terms_error_disp %} .....

{% endif %} terms_checkbox_disp Csak akkor igaz a feltétel, ha az adatvédelmi tájékoztató elfogadásához jelölőnégyzetet kell bejelölni.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Adatok megadása szekciójának Vásárló adatainak megadásánál az áruház szabályzatának elfogadása beállítás Egy jelölő négyzetet külön be kell X-elnie a vásárlónak az elfogadáshoz opciójának a segítségével lehet aktiválni.

{% if terms_checkbox_disp %} .....

{% endif %} terms_checked Csak akkor igaz a feltétel, ha az adatvédelmi tájékoztatót elfogadó jelölőnégyzet aktív.

{% if terms_checked %} .....

{% endif %} reg_type A regisztrációs oldal típusát adja vissza.

{{ reg_type }} reg | mod | no_reg google_disp Csak akkor igaz a feltétel, ha engedélyezett a Google regisztráció az áruházban.

{% if google_disp %} .....

{% endif %} google_url A Google regisztrációhoz tartozó gomb URL-t adja vissza.

{{ google_button_url }} delete_customer Csak akkor igaz a feltétel, ha bejelentkezett a felhasználó (adatmódosítás oldal) és regisztrációhoz kötött megrendelési folyamat zajlik.

{% if delete_customer %} .....

{% endif %} text.orders A megrendelések lapfül feliratát adja vissza.

{{ text.orders }} Megrendelések text.discounts A kedvezmények lapfül feliratát adja vissza.

{{ text.discounts }} Kedvezmények text.favourites A kedvencek lapfül feliratát adja vissza.

{{ text.favourites }} Kedvencek text.data_modify Az adatmódosítás lapfül feliratát adja vissza.

{{ text.data_modify }} Adatmódosítás text.saved_filters A mentett szűrések lapfül feliratát adja vissza.

{{ text.saved_filters }} Mentett szűrések text.logout A kilépés lapfül feliratát adja vissza.

{{ text.logout }} Kilép text.registration_data Az új regisztrációs rész szövegét adja vissza.

{{ text.registration_data }} Regisztrációs adatok text.company A cég opció feliratát adja vissza.

{{ text.company }} Cég text.company_choose A vásárló típus előválasztó feliratát adja vissza.

{{ text.company_choose }} Vásárló típus text.private_person A magánszemély opció feliratát adja vissza.

{{ text.private_person }} Magánszemély text.error_required A hiányzó adat szövegét adja vissza.

{{ text.error_required }} Kötelező kitölteni! text.username A felhasználónév mező feliratát adja vissza.

{{ text.username }} Felhasználó név text.email Az email cím mező feliratát adja vissza.

{{ text.email }} E-mail text.password A jelszó mező feliratát adja vissza.

{{ text.password }} Jelszó text.password_again Az ismételt jelszó mező feliratát adja vissza.

{{ text.password_again }} Írja be ismét a jelszót text.contact_data A kapcsolattartói adatok szekció feliratát adja vissza.

{{ text.contact_data }} Kapcsolattartó adatai text.name A név mező feliratát adja vissza.

{{ text.name }} Név text.phone_number A telefonszám mező feliratát adja vissza.

{{ text.phone_number }} Telefonszám text.mobile_phone_number A mobilszám mező feliratát adja vissza.

{{ text.mobile_phone_number }} Mobilszám text.addresses A címek mező feliratát adja vissza.

{{ text.addresses }} Címek text.add_new_address Az új szállítási/számlázási cím szövegét adja vissza.

{{ text.add_new_address }} Új cím felvétele text.delete A törlés gomb feliratát adja vissza.

{{ text.delete }} Töröl text.country Az ország mező feliratát adja vissza.

{{ text.country }} Ország text.zip_code Az irányítószám mező feliratát adja vissza.

{{ text.zip_code }} Irányítószám text.city A város mező feliratát adja vissza.

{{ text.city }} Település text.street_address Az utca mező feliratát adja vissza.

{{ text.street_address }} Utca, házszám text.company_vat_number Az adószám mező feliratát adja vissza.

{{ text.company_vat_number }} Cég esetén adószám text.eu_vat_number A közösségi (EU) adószám mező feliratát adja vissza.

{{ text.eu_vat_number }} EU adószám text.shipping_and_payment_addresses_same Az egyező szállítási és számlázási módokhoz tartozó jelölőnégyzet feliratát adja vissza.

{{ text.shipping_and_payment_addresses_same }} A szállítási adatok megegyeznek a számlázási adatokkal.

text.other_customer_data Az egyéb adatok szekció feliratát adja vissza.

{{ text.other_customer_data }} Egyéb adatok text.subscribe_shop_newsletter A hírlevélre feliratkozás jelölőnégyzet melletti feliratot adja vissza.

{{ text.subscribe_shop_newsletter }} Feliratkozom a webáruház hírlevelére.

text.allow_profiling A profilalkotás jelölőnégyzet melletti feliratot adja vissza.

{{ text.allow_profiling }} Engedélyezem a profilalkotást, személyre szabott ajánlatokat, kedvezményeket szeretnék kapni.

text.button_modify A módosítás gomb feliratát adja vissza.

{{ text.button_modify }} Módosítás text.registration A regisztráció gomb feliratát adja vissza.

{{ text.registration }} Regisztráció text.accept_terms_and_privacy_policy Az ÁSZF és adatvédelmi tájékoztató elfogadásához tartozó szöveget adja vissza.

{{ text.accept_terms_and_privacy_policy }} Elfogadom az Általános szerződési feltételeket és az Adatkezelési tájékoztatót.

text.button_next A tovább gomb feliratát adja vissza.

{{ text.button_next }} Tovább text.button_delete_profile A profil törlése gomb feliratát adja vissza.

{{ text.button_delete_profile }} Profil törlése text.new_customer_registration A regisztrációs oldal címét adja vissza.

{{ text.new_customer_registration }} Új vásárló regisztrálása text.modify_cusomer_data Az adatmódosítás oldal címét adja vissza.

{{ text.modify_cusomer_data }} Vásárló adatainak módosítása text.phone_country Az előhívó mező címkéjének feliratát adja vissza.

{{ text.phone_country }} Előhívó text.no_group A csoporton kívüli vásárló opció szövegét adja vissza.

{{ text.no_group }} Csoporton kívüli vásárló text.customer_group A vásárlói csoport címke feliratát vissza.

{{ text.customer_group }} Vásárló csoport text.other_customers_without_tax_number Az egyéb, adószámmal nem rendelkező vásárló típus feliratát vissza.

{{ text.other_customers_without_tax_number }} Egyéb, adószámmal nem rendelkező vásárló text.customer_addresses A címek lapfül feliratát adja vissza.

{{ text.customer_addresses }} Címek text.saved_cards A tárolt kártyák lapfül feliratát adja vissza.

{{ text.saved_cards }} Tárolt kártyák text.subscriptions Az előfizetések oldal címét adja vissza.

{{ text.subscriptions }} Előfizetések

---

*Original source: [https://unas.hu/tudastar/design/regisztracio-oldaltartalom](https://unas.hu/tudastar/design/regisztracio-oldaltartalom)*
