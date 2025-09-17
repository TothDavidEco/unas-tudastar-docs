# Megrendelés: online fizetés oldaltartalom

> **Source:** https://unas.hu/tudastar/design/megrendeles-online-fizetes-oldaltartalom  
> **Crawled:** 2025-09-17T08:13:10.368Z

---

Megrendelés: online fizetés oldaltartalom Az online fizetés oldal, ahol a bankkártyás és egyéb speciális fizetéssel kapcsolatos információk megjelennek illetve itt kap visszajelzést a fizetés állapotáról is, változtathat sikertelen fizetés esetén az kiválasztott fizetési módon.

A sablonhoz tartozó fájl: content_order_checkout_1.html orderflow A megrendelési folyamat részt adja vissza egyben.

A folyamatjelző a Beágyazott elemek > Megrendelés lépései sablon szerint jelenik meg.

{{ orderflow }} custom_content_bottom_disp Csak akkor igaz a feltétel, ha az adott típusú oldal alatti szerkeszthető tartalom nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Tartalom legördülő menünél az Online fizetés oldal alja - tranzakció függőben / Online fizetés oldal alja - sikeres tranzakció / Online fizetés oldal alja - sikertelen tranzakció opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_bottom_disp %} .....

{% endif %} custom_content_bottom Az adott típusú oldal alatti szerkeszthető tartalmat adja vissza.

{{ custom_content_bottom }} checkout_type A fizetési folyamat típusát/állapotát adja vissza.

{{ checkout_type }} finish | pending | change total_price A megrendelés végösszegét adja vissza.

{{ total_price }} transaction_id A tranzakció azonosítóját adja vissza.

{{ transaction_id }} auth_code_disp Csak akkor igaz a feltétel, ha van a tranzakciónak engedélyszáma.

{% if auth_code_disp %} .....

{% endif %} auth_code A tranzakció engedélyszámát adja vissza.

{{ auth_code }} transaction_time A tranzakció időpontját adja vissza.

{{ transaction_time }} fault_code_disp Csak akkor igaz a feltétel, ha van kapcsolódó hibakód a tranzakció során.

{% if fault_code_disp %} .....

{% endif %} fault_code A tranzakcióhoz kapcsolódó hibakódot adja vissza.

{{ fault_code }} pending_sub_title_disp Csak akkor igaz a feltétel, ha a függőben lévő fizetési folyamatnak van alcíme.

{% if pending_sub_title_disp %} .....

{% endif %} pending_sub_title A függőben lévő fizetési folyamat alcímét adja vissza.

{{ pending_sub_title }} refresh_disp Csak akkor igaz a feltétel, ha az oldal automatikusan frissül időközönként.

{% if refresh_disp %} .....

{% endif %} continue_disp Csak akkor igaz a feltétel, ha folytatni kell a folyamatot, azaz szükség van további interakcióra.

{% if continue_disp %} .....

{% endif %} button_pay_onclick A fizetés gomb onclick attribútum értékét adja vissza.

{{ button_pay_onclick }} button_pay_text A fizetés gomb feliratát adja vissza.

{{ button_pay_text }} payment_type A fizetési mód típusát adja vissza.

{{ payment_type }} popup error_title A fizetéssel kapcsolatos probléma címét adja vissza.

{{ error_title }} error_sub_title_disp Csak akkor igaz a feltétel, ha a fizetéssel kapcsolatos problémának van alcíme is.

{% if error_sub_title_disp %} .....

{% endif %} error_sub_title A fizetéssel kapcsolatos probléma alcímét adja vissza.

{{ error_sub_title }} checkout_change_title A fizetési mód váltásához kapcsolódó címet adja vissza.

{{ checkout_change_title }} payment_method_logo_link_disp Csak akkor igaz a feltétel, ha a kiválasztott fizetési mód logójához tartozik link.

{% if payment_method_logo_link_disp %} .....

{% endif %} payment_spec_type A kiválasztott speciális fizetési mód típusát adja vissza.

Ez olyan speciális fizetési módnál szükséges, amely esetében további egyedi tartalmakat is meg kell jeleníteni.

{{ payment_spec_type }} sponsorem_hu payment_method_logo_link_url A kiválasztott fizetési mód logójához tartozó link URL-t adja vissza.

{{ payment_method_logo_link_url }} payment_method_logo_alt A kiválasztott fizetési mód logó alt attribútum értékét adja vissza.

{{ payment_method_logo_alt }} payment_method_logo_link_target A kiválasztott fizetési mód logó target attribútum értékét adja vissza.

{{ payment_method_logo_link_target }} payment_method_logo_img_url A kiválasztott fizetési mód logó forrás URL-t adja vissza.

{{ payment_method_logo_img_url }} payment_spec_sponsorem_input_value A korábban megadott Sponsorem típusú speciális fizetési módhoz tartozó Sponsorem Kártya azonosító értékét adja vissza.

{{ payment_spec_sponsorem_input_value }} checkout_change Csak akkor igaz a feltétel, ha van lehetőség a fizetési mód változtatására.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Fizetés, szállítás, ellenőrzés szekciójában lévő Speciális fizetési hiba esetén a vásárló választhasson a többi fizetési lehetőség közül kapcsolóval van lehetőség beállítani.

{% if checkout_change %} .....

{% endif %} payment_method_change_form_start A fizetési mód váltásához szükséges form nyitó tag-et adja vissza.

{{ payment_method_change_form_start }} payment_method_change_form_end A fizetési mód váltásához szükséges form lezáró tag-et adja vissza.

{{ payment_method_change_form_end }} payment_methods A választható fizetési módok tömbjét adja vissza.

{% for payment_method in payment_methods %} .....

{% endfor %} method.radio_value Az adott fizetési módhoz tartozó rádió gomb value attribútum értékét adja vissza.

{{ method.radio_value }} method.checked Csak akkor igaz a feltétel, ha az adott fizetési mód van kiválasztva.

{% ifmethod.checked %} .....

{% endif %} method.name Az adott fizetési mód nevét adja vissza.

{{ method.name }} method.details_disp Csak akkor igaz a feltétel, ha az adott fizetési módnak van leírása.

{% if method.details_disp %} .....

{% endif %} method.details Az adott fizetési mód leírását adja vissza.

{{ method.details }} method.link_disp Csak akkor igaz a feltétel, ha az adott fizetési módhoz tartozik link.

{% if method.link_disp %} .....

{% endif %} method.link_url Az adott fizetési módhoz tartozó link URL-t adja vissza.

{{ method.link_url }} method.link_alt Az adott fizetési mód link alt attribútum értékét adja vissza.

{{ method.link_alt }} method.link_target Az adott fizetési mód link target attribútum értékét adja vissza {{ method.link_target }} method.link_text Az adott fizetési mód link szövegét adja vissza.

{{ method.link_text }} method.logo_disp Csak akkor igaz a feltétel, ha az adott fizetési módhoz tartozik logó.

{% if method.logo_disp %} .....

{% endif %} method.logo_link_disp Csak akkor igaz a feltétel, ha az adott fizetési módhoz tartozó logón van link.

{% if method.logo_link_disp %} .....

{% endif %} method.logo_link_url Az adott fizetési módhoz tartozó logón lévő link URL-t adja vissza.

{{ method.logo_link_url }} method.logo_alt Az adott fizetési módhoz tartozó logó alt attribútum értékét adja vissza.

{{ method.logo_alt }} method.logo_link_target Az adott fizetési mód logóján lévő link target attribútum értékét adja vissza.

{{ method.logo_link_target }} method.logo_img_url Az adott fizetési mód logójának forrás URL-t adja vissza.

{{ method.logo_img_url }} loveallhelpall_disp Csak akkor igaz a feltétel, ha be van állítva a Love all Help all funkció.

Ezt a Beállítások / Külső kapcsolatok / Árösszehasonlító export, Feed menüpont alatt a Love all Help all opciónál lehet az adatok megadásával aktiválni.

{% if loveallhelpall_disp %} .....

{% endif %} loveallhelpall_content A Love all Help all funkció tartalmát adja vissza.

{{ loveallhelpall_content }} payment_method_use_oneclick_checkbox Csak akkor igaz a feltétel, ha a kiválasztott fizetési mód oneclick típusú és tartozik hozzá a használatát vezérlő jelölőnégyzet.

{% if payment_method_use_oneclick_checkbox %} .....

{% endif %} payment_method_use_oneclick_pass Csak akkor igaz a feltétel, ha a kiválasztott fizetési mód oneclick típusú és tartozik hozzá egy jelszó beviteli mező.

{% if payment_method_use_oneclick_pass %} .....

{% endif %} payment_method_oneclick_pass_required Csak akkor igaz a feltétel, ha a kiválasztott fizetési mód oneclick típusú és a hozzá tartozó jelszó beviteli mező kitöltése kötelező.

{% if payment_method_oneclick_pass_required %} .....

{% endif %} text.oneclick_password A kártyatitok mező feliratát adja vissza.

{{ text.oneclick_password }} Kártyához tartozó jelszó (kártyatitok) text.oneclick_store_card_data A kártyatárolást vezérlő jelölőnégyzet szövegét adja vissza, oneclick típusú fizetési mód esetén.

{{ text.oneclick_store_card_data }} Eltárolom a kártyaadataimat.

text.sponsorem_card_number A Sponsorem kártya azonosító mező feliratát adja vissza.

{{ text.sponsorem_card_number }} Sponsorem Kártya azonosító text.pay_status_finished A sikeresen lezárult fizetés szövegét adja vissza.

{{ text.pay_status_finished }} A fizetés sikeresen lezárult! text.total_price A végösszeg címke feliratát adja vissza.

{{ text.total_price }} Végösszeg text.transaction_id A tranzakció azonosító címke feliratát adja vissza.

{{ text.transaction_id }} Tranzakció azonosító text.licence_number Az engedély száma címke feliratát adja vissza.

{{ text.licence_number }} Engedély száma text.transaction_time A tranzakció időpontja címke feliratát adja vissza.

{{ text.transaction_time }} Tranzakció időpontja text.status A tranzakció státusz címkéjének a feliratát adja vissza.

{{ text.status }} Státusz text.pay_status_pending A függőben lévő fizetés feliratát adja vissza.

{{ text.pay_status_pending }} A fizetés függőben van! text.payment_pending_text A függőben lévő fizetés részleteinek a szövegét adja vissza.

{{ text.payment_pending_text }} Köszönjük türelmét! Az oldal 5 másodpercenként automatikusan frissül.

text.change_payment_method A fizetési mód változtatása szekció feliratát adja vissza.

{{ text.change_payment_method }} Fizetési mód megváltoztatása text.button_modify A módosítás gomb feliratát adja vissza.

{{ text.button_modify }} Módosít text.button_pay_restart A fizetés újraindítása szekció feliratát adja vissza.

{{ text.button_pay_restart }} Fizetés újraindítása text.sponsorem_card_number A Sponzorem kártya azonosító mező címkéjének feliratát adja vissza.

{{ text.sponsorem_card_number }} Sponsorem Kártya azonosító

---

*Original source: [https://unas.hu/tudastar/design/megrendeles-online-fizetes-oldaltartalom](https://unas.hu/tudastar/design/megrendeles-online-fizetes-oldaltartalom)*
