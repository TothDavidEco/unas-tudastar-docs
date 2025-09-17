# Megrendelés elküldése oldaltartalom

> **Source:** https://unas.hu/tudastar/design/megrendeles-elkuldese-oldaltartalom  
> **Crawled:** 2025-09-17T08:12:55.467Z

---

Megrendelés elküldése oldaltartalom A megrendelés elküldése oldal a megrendelési folyamat utolsó vagy utolsó előtti lépése.

A lépés maga kihagyható online fizetési megoldás esetén, ha a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Fizetés, szállítás, ellenőrzés szekciójában a A vásárlási folyamatban melyik lépést szeretnéd kihagyni beállítás Online fizetés esetén ne jelenjen meg a visszaigazoló oldal, egyből a fizetési oldalra jusson a vásárló opcióját bekapcsolod.

Ezen az oldalon van lehetőség utólagos regisztrációra is, amennyiben úgy állítod be az áruházat illetve itt jelenik meg a vásárló számára a beállított utóajánlat is.

A sablonhoz tartozó fájl: content_order_send_1.html custom_content_top_disp Csak akkor igaz a feltétel, ha a megrendelés elküldése oldal feletti szerkeszthető tartalom nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Tartalom legördülő menünél a Megrendelés elküldése oldal teteje opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_top_disp %} .....

{% endif %} custom_content_top A megrendelés elküldése oldal feletti szerkeszthető tartalmat adja vissza.

{{ custom_content_top }} custom_content_bottom_disp Csak akkor igaz a feltétel, ha a megrendelés elküldése oldal alatti szerkeszthető tartalom nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Tartalom legördülő menünél a Megrendelés elküldése oldal alja opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_bottom_disp %} .....

{% endif %} custom_content_bottom A megrendelés elküldése oldal alatti szerkeszthető tartalmat adja vissza.

{{ custom_content_bottom }} shipping_method_id A kiválasztott szállítási mód azonosítóját adja vissza.

{{ shipping_method_id }} payment_method_id A kiválasztott fizetési mód azonosítóját adja vissza.

{{ payment_method_id }} orderflow A megrendelési folyamat részt adja vissza egyben.

A folyamatjelző a Beágyazott elemek > Megrendelés lépései sablon szerint jelenik meg.

{{ orderflow }} start_script A megrendelés elküldése oldal működéséhez szükséges szkriptet adja vissza.

{{ start_script }} order_send_text_disp Csak akkor igaz a feltétel, ha szükség van még interakcióra a megrendelés elküldéséhez.

{% if order_send_text_disp %} .....

{% endif %} order_send_text A megrendelés folytatásához kapcsolódó szöveget adja vissza.

{{ order_send_text }} need_customer_confirm_disp Csak akkor igaz a feltétel, ha a megrendelés jóváhagyásához szükség van a vásárló megerősítésére.

{% if need_customer_confirm_disp %} .....

{% endif %} need_customer_confirm_text A vásárlói megerősítésre figyelmeztető szöveget adja vissza.

{{ need_customer_confirm_text }} order_key A megrendelés azonosítóját adja vissza.

{{ order_key }} payment_spec_disp Csak akkor igaz a feltétel, ha speciális fizetési mód lett kiválasztva a megrendelés leadásakor.

{% if payment_spec_disp %} .....

{% endif %} payment_spec_img_disp Csak akkor igaz a feltétel, ha a kiválasztott speciális fizetési módnak van logója.

{% if payment_spec_img_disp %} .....

{% endif %} payment_spec_img_url A kiválasztott speciális fizetési mód logó forrás URL-t adja vissza.

{{ payment_spec_img_url }} payment_spec_img_alt A kiválasztott speciális fizetési mód logó alt attribútum értékét adja vissza.

{{ payment_spec_img_alt }} payment_spec_img_title A kiválasztott speciális fizetési mód logójának title attribútum értékét adja vissza.

{{ payment_spec_img_title }} payment_spec_type A kiválasztott speciális fizetési mód típusát adja vissza.

{{ payment_spec_type }} cib | simplepay_hu | sponsorem_hu payment_type A fizetési mód típusát adja vissza.

{{ payment_type }} popup | credit checkout_change Csak akkor igaz a feltétel, ha van lehetőség a fizetési mód változtatására.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Fizetés, szállítás, ellenőrzés szekciójában lévő Speciális fizetési hiba esetén a vásárló választhasson a többi fizetési lehetőség közül kapcsolóval van lehetőséged beállítani.

{% if checkout_change %} .....

{% endif %} checkout_change_url A fizetési mód váltásához szükséges link URL-t adja vissza.

{{ checkout_change_url }} payment_spec_redir Csak akkor igaz a feltétel, ha online fizetési mód esetén be van állítva az automatikus átirányítás a fizetési felületre.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Fizetés, szállítás, ellenőrzés szekciójában lévőOnline fizetés esetén hány másodperc múlva irányítsuk át a vásárlót automatikusan a fizetés oldalra beállítás segítségével lehet módosítani.

{% if payment_spec_redir %} .....

{% endif %} payment_spec_redir_text Az automatikus átirányítás során megjelenő szöveget adja vissza.

{{ payment_spec_redir_text }} payment_spec_redir_sec Az átirányításig történő várakozás idejét adja vissza másodpercben.

{{ payment_spec_redir_sec }} payment_spec_cib_text A CIB Bank speciális fizetési módhoz tartozó plusz szöveget adja vissza.

{{ payment_spec_cib_text }} payment_spec_sponsorem_input_value A korábban megadott Sponsorem speciális fizetési módhoz tartozó Sponsorem Kártya azonosító értékét adja vissza.

{{ payment_spec_sponsorem_input_value }} button_pay_disabled Csak akkor igaz a feltétel, ha a fizetés gomb le van tiltva.

{% if button_pay_disabled %} .....

{% endif %} button_pay_text A fizetés indítása gomb feliratát adja vissza.

{{ button_pay_text }} Fizetés | Hiteligénylő űrlap kitöltése start_url A fizetés megkezdéséhez szükséges URL-t adja vissza {{ start_url }} point_credit_disp Csak akkor igaz a feltétel, ha járt pont a gyűjtőszámlára a megrendelés után.

{% if point_credit_disp %} .....

{% endif %} point_credit_value A megrendelés után járó pontok számát adja vissza.

{{ point_credit_value }} loveallhelpall_disp Csak akkor igaz a feltétel, ha be van állítva a Love all Help all funkció.

Ezt a Beállítások / Külső kapcsolatok / Árösszehasonlító export, Feed menüpont alatt a Love all Help all opciónál lehet az adatok megadásával aktiválni.

{% if loveallhelpall_disp %} .....

{% endif %} loveallhelpall_content A Love all Help all funkció tartalmát adja vissza.

{{ loveallhelpall_content }} money_hu_disp Csak akkor igaz a feltétel, ha a Beállítások / Fizetés, Szállítás, Logisztika / Bankkártyás, Speciális fizetési módok menüpont alatt a Money.hu résznél a Megrendelési folyamatban (köszönő oldal) jelölőnégyzetet bejelölöd.

{% if money_hu_disp %} .....

{% endif %} shop_id Az áruház egyedi azonosítóját adja vissza.

{{ shop_id }} trustedshops_disp Csak akkor igaz a feltétel, ha be van állítva a Trustedshops funkció.

Ezt a Beállítások / Külső kapcsolatok / Minősítő rendszerek menüpont alatt a Trustedshops hozzáadásával lehet aktiválni.

{% if trustedshops_disp %} .....

{% endif %} trustedshops_rate_section_disp Csak akkor igaz a feltétel, ha lehet megrendelést értékelni a Trustedshops-szal.

{% if trustedshops_rate_section_disp %} .....

{% endif %} trustedshops_rate_later_url A megrendelés későbbi értékeléséhez tartozó URL-t adja vissza.

{{ trustedshops_rate_later_url }} trustedshops_rate_now_url A megrendelés azonnali értékeléséhez tartozó URL-t adja vissza.

{{ trustedshops_rate_now_url }} trustedshops_content A Trustedshops funkció működéséhez szükséges további tartalmat adja vissza.

{{ trustedshops_content }} plus_contents A további tartalmak tömbjét adja vissza.

{% for plus_content in plus_contents %} .....

{% endfor %} plus_content.content Az adott további tartalmat adja vissza.

{{ plus_content.content }} retargeting_div_order_send_disp Csak akkor igaz a feltétel, ha a Retargeting külső marketing rendszer be van kapcsolva az áruházban és a beállításainál a Válaszd ki mely oldalakat szeretnéd egyedivé tenni résznél a Megrendelés köszönő oldal be van jelölve.

A funkciót a Marketing / Külső marketing rendszerek menüpont alatt a Retargeting opciónál megjelenő Hozzáad gombra kattintva majd a működéséhez szükséges adatokat megadva lehet kezelni.

{% if retargeting_div_order_send_disp %} .....

{% endif %} retargeting_div_order_send A Retargeting működéséhez szükséges div tag-et adja vissza.

{{ retargeting_div_order_send }} ref_disp Csak akkor igaz a feltétel, ha az áruházban be van kapcsolva a főoldali termékajánló és legalább egy termék van is benne, ami megjelenhet.

Ezt a funkciót a Beállítások / Kinézet, Arculat / Ajánlók, TOP termékek menüpont alatt a Főoldali termék ajánló lapfülön a Főoldalon legyen termék ajánló beállítással lehet ki- és bekapcsolni.

{% if ref_disp %} .....

{% endif %} ref_product_list A főoldali termékajánlóban szereplő termékek listáját adja vissza egyben.

A termék lista a Beágyazott elemek > Termék lista ajánló sablon alapján jelenik meg.

{{ ref_product_list }} postsale_script_disp Csak akkor igaz a feltétel, ha be van kapcsolva az utóajánlat funkció és adottak a feltételek, hogy felugorjon az utóajánlat ablak.

Ezt a Marketing / Utóajánlat menüpont alatt a Utóajánlat használata kapcsolóval lehet aktiválni.

{% if postsale_script_disp %} .....

{% endif %} postsale_delay Az utóajánlatnál beállított késleltetés mértékét adja vissza másodpercben.

Ezt a Marketing / Utóajánlat menüpont alatt a Hány másodperc után jelenjen meg beviteli mezőjében lehet megadni.

{{ postsale_delay }} order_key_without_shop_id A tényleges megrendelésszámot adja vissza, az áruház azonosító nélkül.

{{ order_key_without_shop_id }} postreg_disp Csak akkor igaz a feltétel, ha a regisztráció nélküli vásárlás során leadott megrendelés után lehessen az adatokkal regisztrálni csupán egy jelszó megadásával.

Ezt a funkciót a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Adatok megadása szekciójában lévő Regisztráció nélküli vásárlás esetén legyen utólagos regisztrációs lehetőség kapcsolóval van lehetőség aktiválni.

{% if postreg_disp %} .....

{% endif %} form_disp Csak akkor igaz a feltétel, ha még nincs regisztrálva az adott email címmel senki és utólagos regisztrációban sem adta meg jelenleg még a jelszót.

{% if form_disp %} .....

{% endif %} postreg_form_start Az utólagos regisztráció működéséhez szükséges form elem nyitó tag-et adja vissza.

{{ form_start }} postreg_form_end Az utólagos regisztráció működéséhez szükséges form elem lezáró tag-et adja vissza.

{{ form_end }} password_error_disp Csak akkor igaz a feltétel, ha probléma volt a megadott jelszavakkal.

{% if password_error_disp %} .....

{% endif %} password_error_text A megadott jelszó hibáját jelző szöveget adja vissza.

{{ password_error_text }} password A korábban beírt jelszót adja vissza.

{{ password }} password_again A korábban beírt ismételt jelszót adja vissza.

{{ password_again }} button_pay_onclick A fizetés gomb onclick attribútumának értékét adja vissza.

{{ button_pay_onclick }} popup_pay Csak akkor igaz a feltétel, ha a speciális fizetési mód felugró ablakos, azaz felugró ablakban történik maga a fizetési folyamat.

{% if popup_pay %} .....

{% endif %} text.registration A regisztráció gomb feliratát adja vissza.

{{ text.registration }} Regisztráció text.thanks_for_registration A regisztrációt megköszönő szöveget adja vissza.

{{ text.thanks_for_registration }} Köszönjük regisztrációját text.register_to_webshop Az utólagos regisztrációra felhívó szöveget adja vissza.

{{ text.register_to_webshop }} Regisztráljon webáruházunkba! text.password A jelszó mező feliratát adja vissza.

{{ text.password }} Jelszó text.password_again Az ismételt jelszó mező feliratát adja vissza.

{{ text.password_again }} Írja be ismét a jelszót text.thanks_for_order A köszönetnyilvánító feliratot adja vissza.

{{ text.thanks_for_order }} Köszönjük rendelését! text.your_order_key A megrendelés száma feliratot adja vissza.

{{ text.your_order_key }} A megrendelés száma: text.other_payment_method A másik fizetési módot választó gomb feliratát adja vissza.

{{ text.other_payment_method }} Más fizetési mód text.rate_order A megrendelés értékelése rész szövegét adja vissza.

{{ text.rate_order }} Kérjük értékelje a rendelését, a rendelési folyamatot.

Ha később szeretné értékelni, kérem klikkeljen a Később értékelem gombra, a Trusted Shops egy hét múlva küld Önnek egy emlékeztető e-mailt az értékelésről.

text.button_rate_later A későbbi értékelés gomb feliratát adja vissza.

{{ text.button_rate_later }} Később értékelem text.button_rate_now Az azonnali értékelés gomb feliratát adja vissza.

{{ text.button_rate_now }} Értékelem a rendelést text.sponsorem_card_number A Sponsorem kártya azonosító mező feliratát adja vissza.

{{ text.sponsorem_card_number }} Sponsorem Kártya azonosító text.registration_success A sikeres regisztráció szövegét adja vissza.

{{ text.registration_success }} A regisztráció sikeresen megtörtént.

text.redirect_in_progress A folyamatban lévő átirányítás szövegét adja vissza.

{{ text.redirect_in_progress }} Átirányítás folyamatban...

---

*Original source: [https://unas.hu/tudastar/design/megrendeles-elkuldese-oldaltartalom](https://unas.hu/tudastar/design/megrendeles-elkuldese-oldaltartalom)*
