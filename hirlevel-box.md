# Hírlevél box

> **Source:** https://unas.hu/tudastar/design/hirlevel-box  
> **Crawled:** 2025-09-17T08:11:37.005Z

---

Hírlevél box A hírlevél boxban van lehetőség a látogató számára feliratkozni az áruház hírleveleire.

Ez vagy egy űrlap segítségével tehető meg a boxban vagy egy linket elhelyezve egy felugró ablak segítségével tudod megjeleníteni az űrlapot a látogató számára.

A hírlevél box ki-és bekapcsolására a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Boxok szekciójában a Hírlevél box megjelenítése beállításnál van lehetőséged.

A sablonhoz tartozó fájl: box_newsletter_1.html name_disp Csak akkor igaz a feltétel, ha az admin felületen be van állítva, hogy a hírlevél feliratkozáskor kérjen be nevet is az űrlap a látogatótól.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Boxok szekciója alatti Hírlevél boxban mely adatokat kérjük be beállítással lehet módosítani.

{% if name_disp %} .....

{% endif %} address_disp Csak akkor igaz a feltétel, ha az admin felületen be van állítva, hogy a hírlevél feliratkozáskor kérjen be címet is a rendszer a látogatótól.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Boxok szekciója alatti Hírlevél boxban mely adatokat kérjük be beállítással lehet módosítani.

{% if address_disp %} .....

{% endif %} box_num Az adott hírlevél box kiemelés sorszámát adja vissza.

Ez abban az esetben fontos, ha egy oldalon több hírlevél feliratkozási lehetőség van, így az űrlapok nem akadnak össze a névegyezőség miatt.

{{ box_num }} normal_form_start A normál feliratkozáshoz szükséges űrlap nyitó tag-et adja vissza.

{{ normal_form_start }} normal_form_end A normál feliratkozáshoz szükséges űrlap lezáró tag-et adja vissza.

{{ normal_form_end }} script A hírlevél box működéséhez szükséges szkriptet adja vissza.

{{ script }} field_num A hírlevél boxban szereplő beviteli szövegmezők számát adja vissza.

{{ field_num }} name_value A korábban beküldött név mező értékét adja vissza.

{{ name_value }} address_value A korábban beküldött cím mező értékét adja vissza.

{{ address_value }} email_value A korábban beküdlött email cím mező értékét adja vissza.

{{ email_value }} error_disp Csak akkor ad vissza értéket, ha hiba volt a hírlevél feliratkozás beküldésekor.

{% if error_disp %} .....

{% endif %} text.name A hírlevél box név mezőjének szövegét adja vissza.

{{ text.name }} Név text.email A hírlevél box email cím mezőjének szövegét adja vissza.

{{ text.email }} E-mail text.address A hírlevél box cím mezőjének szövegét adja vissza.

{{ text.address }} Cím text.accept_privacy_policy A hírlevél box adatkezelési tájékoztatóját elfogadtató jelölőnégyzet feliratát adja vissza.

{{ text.accept_privacy_policy }} Hozzájárulok az adataim kezeléséhez és elfogadom az Adatkezelési tájékoztatót.

text.button_subscribe A hírlevél box hírlevélre való feliratkozás gombjának szövegét adja vissza.

{{ text.button_subscribe }} Feliratkozás

---

*Original source: [https://unas.hu/tudastar/design/hirlevel-box](https://unas.hu/tudastar/design/hirlevel-box)*
