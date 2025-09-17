# Beágyazott értesítő ablakok

> **Source:** https://unas.hu/tudastar/design/beagyazott-ertesito-ablakok  
> **Crawled:** 2025-09-17T08:14:11.334Z

---

Beágyazott értesítő ablakok Az áruház, a működése során több esetben is felugró ablakot jelenít meg, ha fontos üzenetet szeretnél továbbítani a vásárló felé.

Ezek az üzenetek lehetnek egyszerű információk, figyelmeztetések vagy hibajelzések, illetve interakciót igénylő tartalmak.

A legtöbb ilyen ablak csak egy címet, szövegeket és gombokat tartalmaz, azonban vannak olyanok, amelyekben különféle adatokat kell megadni, ilyen például a hírlevél feliratkozás, új jelszó igénylése vagy a termékértesítőre feliratkozás.

A sablonhoz tartozó fájl: embed_overlay_1.html Fontos! Az egyes típusok esetén használt egyedi mezők a legtöbb esetben csak az adott típusnál vannak értelmezve, a többi esetében nem adnak vissza értéket.

button_close_disp Csak akkor igaz a feltétel, ha van bezárás gomb az adott felugró ablakon.

{% if button_close_disp %} .....

{% endif %} id Az adott felugró ablak azonosítóját adja vissza.

{{ id }} remind | login | cart_add_ok | delete_address_error| delete_address| delete_customer| cart_empty | product_subscription | newsletter title Az adott felugró ablak címét adja vissza.

{{ title }} text_disp Csak akkor igaz a feltétel, ha tartozik szöveg az adott felugró ablakhoz.

{% if text_disp %} .....

{% endif %} text_content Az adott felugró ablakhoz tartozó szöveget adja vissza.

{{ text_content }} texts_disp Csak akkor igaz a feltétel, ha több szöveg is tartozik az adott felugró ablakhoz.

{% if texts_disp %} .....

{% endif %} texts Az adott felugró ablak szövegeinek a tömbjét adja vissza.

{% for text in texts %} .....

{% endfor %} text.title_disp Csak akkor igaz a feltétel, ha az adott szöveghez tartozik cím is.

{% if text.title_disp %} .....

{% endif %} text.title Az adott szöveghez tartozó címet adja vissza.

{{ text.title }} text.value Az adott szöveg értékét adja vissza.

{{ text.value }} form_start Az adott felugró ablak működéséhez szükséges form elem nyitó tag-et adja vissza.

{{ form_start }} form_end Az adott felugró ablak működéséhez szükséges form elem lezáró tag-et adja vissza.

{{ form_end }} login_name A felhasználónév mező szövegét adja vissza.

Ennek értékét a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Belépés szekciójában lévő Vásárló azonosítás beállítás befolyásolja.

{{ login_name }} name_disp Csak akkor igaz a feltétel, ha az adminisztrációs felületen be van állítva, hogy a hírlevél feliratkozáskor kérjen be nevet is az űrlap a látogatótól.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Boxok szekciója alatti Hírlevél boxban mely adatokat kérjük be beállítással lehet módosítani.

{% if name_disp %} .....

{% endif %} address_disp Csak akkor igaz a feltétel, ha az adminisztrációs felületen be van állítva, hogy a hírlevél feliratkozáskor kérjen be címet is az űrlap a látogatótól.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Boxok szekciója alatti Hírlevél boxban mely adatokat kérjük be beállítással lehet módosítani.

{% if address_disp %} .....

{% endif %} buttons Az adott felugró ablak gombjainak a tömbjét adja vissza.

{% for button in buttons %} .....

{% endfor %} button.num Az adott gomb sorszámát adja vissza.

{{ button.num }} button.class Az adott gomb saját osztályait adja vissza.

{{ button.class }} button.onclick Az adott gomb onclick attribútum értékét adja vissza.

{{ button.onclick }} button.text Az adott gomb feliratát adja vissza.

{{ button.text }} amount A befizetésre váró összeg értékét adja vissza.

{{ amount }} wait Az adott másodpercnyi várakozásra felhívó szöveget adja vissza.

{{ wait }} text.name A név mező feliratát adja vissza.

{{ text.name }} Név text.email Az email cím mező feliratát adja vissza.

{{ text.demail }} E-mail text.address A cím mező feliratát adja vissza.

{{ text.address }} Cím text.accept_privacy_policy Az adatvédelmi tájékoztató elfogadására szolgáló jelölőnégyzet melletti feliratot adja vissza.

{{ text.accept_privacy_policy }} Hozzájárulok az adataim kezeléséhez és elfogadom az Adatkezelési tájékoztatót.

text.error_unpaid_order A kifizetetlen megrendelésre felhívó szöveget adja vissza.

{{ text.error_unpaid_order }} Önnek kifizetetlen megrendelése van! text.error_email_format A hibás email cím formátumra felhívó szöveget adja vissza.

{{ text.error_email_format }} Kérjük valós e-mail címet adjon meg! text.button_subscribe A feliratkozás gomb feliratát adja vissza.

{{ text.button_subscribe }} Feliratkozás text.filter_name A szűrés neve mező feliratát adja vissza.

{{ text.filter_name }} Szűrés neve text.error_name_required Az üres szűrés név mező esetén megjelenő feliratot adja vissza.

{{ text.error_name_required }} A név kitöltése kötelező! text.error_filter_already_exists A létező szűrőre felhívó szöveget adja vissza.

{{ text.error_filter_already_exists }} A menteni kívánt szűrés már létezik! text.error_filter_name_already_existss Az ilyen néven már létező szűrőre felhívó szöveget adja vissza.

{{ text.error_filter_name_already_exists }} Ilyen néven már létezik mentett szűrés text.error_email_required Az email cím megadására felszólító szöveget adja vissza.

{{ text.error_email_required }} Kérem adja meg email címét! text.overlay_title_price_modify Az árcsökkenés értesítő feliratkozás ablak címét adja vissza.

{{ text.overlay_title_price_modify }} Feliratkozás árcsökkenés értesítőre text.overlay_title_stock_modify A készletértesítő feliratkozás ablak címét adja vissza.

{{ text.overlay_title_stock_modify }} Feliratkozás készlet értesítőre

---

*Original source: [https://unas.hu/tudastar/design/beagyazott-ertesito-ablakok](https://unas.hu/tudastar/design/beagyazott-ertesito-ablakok)*
