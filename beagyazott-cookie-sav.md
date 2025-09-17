# Beágyazott cookie sáv

> **Source:** https://unas.hu/tudastar/design/beagyazott-cookie-sav  
> **Crawled:** 2025-09-17T08:14:06.766Z

---

Beágyazott cookie sáv A cookie sávban tudja a látogató beállítani és elfogadni az áruház alapvető működésével és marketing tevékenységeivel kapcsolatos sütikezelést.

A cookie elfogadásával kapcsolatos beállítást a Beállítások / Vásárlási feltételek / Adatkezelési beállítások menüpont alatt a Cookie lapfülön található Cookie engedélyezés sáv részen lehet módosítani.

Fontos! Itt az opcióknak megfelelően történik a sablonok kezelése: Alsó sáv - Minden elfogadása / elutasítása esetén a embed_cookie_1.html sablont használja a rendszer.

Alsó sáv - Automatikus elfogadás nyugtázással (Nem GDPR kompatibilis) esetén a embed_cookie_2.html sablon kerül felhasználásra.

Alsó sáv - Egyetlen jelölőnégyzet minden célhoz esetén a embed_cookie_3.html sablon tölt be.

Felugró ablak - Célonként külön jelölőnégyzet, Elfogadom és Beállítások gombbal esetén a embed_cookie_4.html sablont használja a rendszer.

Felugró ablak - Célonként külön jelölőnégyzet, Összes elfogadésa, Szükségesek elfogadása és Beállítások gombbal esetén a embed_cookie_5.html sablon kerül felhasználásra.

Felugró ablak - Célonként külön jelölőnégyzet (mindíg látszik), Kiválasztottak elfogadása gombbal esetén a embed_cookie_6.html sablon tölt be.

close Csak akkor igaz a feltétel, ha történt már interakció a látogató részéről, ez típusonként változó lehet.

{% if close %} .....

{% endif %} allow Csak akkor igaz a feltétel, ha a sütik elfogadásra kerültek.

{% if allow %} .....

{% endif %} disallow Csak akkor igaz a feltétel, ha a sütik elutasításra kerültek.

{% if disallow %} .....

{% endif %} consent_date Csak akkor igaz a feltétel, ha a süti beállítások mentéséhez tartozik dátum.

{% if consent_date %} .....

{% endif %} consent_id Csak akkor igaz a feltétel, ha a süti beállítások mentéséhez tartozik egyedi azonosító.

{% if consent_id %} .....

{% endif %} config_default_open Csak akkor igaz a feltétel, ha a beállításokhoz tartozó jelölőnégyzetek fixen láthatóak kell legyenek.

{% if config_default_open %} .....

{% endif %} checkbox_marketing_checked Csak akkor igaz a feltétel, ha a marketing tevékenységhez használt sütik jelölőnégyzete be van jelölve.

{% if checkbox_marketing_checked %} .....

{% endif %} checkbox_statistics_checked Csak akkor igaz a feltétel, ha az analitikákhoz használt sütik jelölőnégyzete be van jelölve.

{% if checkbox_statistics_checked %} .....

{% endif %} checkbox_personalization_checked Csak akkor igaz a feltétel, ha a személyre szabáshoz használt sütik jelölőnégyzete be van jelölve.

{% if checkbox_personalization_checked %} .....

{% endif %} text.cookie_consent_settings A süti beállítások feliratát adja vissza.

{{ text.cookie_consent_settings }} Cookie beállítások text.cookie_consent_text_1 A süti beállítások elfogadásának leírását adja vissza.

{{ text.cookie_consent_text_1 }} Weboldalunk az alapvető működéshez szükséges cookie-kat használ.

Szélesebb körű funkcionalitáshoz marketing jellegű cookie-kat engedélyezhet, amivel elfogadja az Adatkezelési tájékoztatóban foglaltakat.

text.cookie_consent_text_2 A sütikezeléshez tudomásul vételéhez kapcsolódó szöveget adja vissza.

{{ text.cookie_consent_text_2 }} Weboldalunk cookie-kat használ az Adatkezelési tájékoztatóban foglaltak szerint, melyek nem alkalmasak személyes azonosításra.

text.button_not_allow Az elutasítás gomb feliratát adja vissza.

{{ text.button_not_allow }} Nem engedélyezem text.button_allow Az elfogadás gomb feliratát adja vissza.

{{ text.button_allow }} Engedélyezem text.statistics_cookies Az analitikai sütikhez tartozó jelölőnégyzet feliratát adja vissza.

{{ text.statistics_cookies }} Analitikai cookie-k text.personalization_cookies A személyre szabáshoz használt sütikhez tartozó jelölőnégyzet feliratát adja vissza.

{{ text.personalization_cookies }} Cookie-k személyre szabáshoz text.marketing_cookies A marketing sütikhez tartozó jelölőnégyzet feliratát adja vissza.

{{ text.marketing_cookies }} Marketing cookie-k text.functional_cookies A működéshez kapcsolódó sütikhez tartozó jelölőnégyzet feliratát adja vissza.

{{ text.functional_cookies }} Működéshez szükséges cookie-k text.button_ok A sütikezelés tudomásulvételéhez tartozó gomb feliratát adja vissza.

{{ text.button_ok }} Rendben text.box.cookie_alert_button_set A beállítom gomb feliratát adja vissza.

{{ text.box.cookie_alert_button_set }} Beállítom text.box.cookie_consent_date A hozzájárulás időpontja címke feliratát adja vissza.

{{ text.box.cookie_consent_date }} Hozzájárulás időpontja text.box.cookie_consent_id Az egyedi azonosító címke feliratát adja vissza.

{{ text.box.cookie_consent_id }} Egyedi azonosító text.box.button_cookie_allow_selected A kiválasztottak elfogadása gomb feliratát adja vissza.

{{ text.box.button_cookie_allow_selected }} Kiválasztottak elfogadása text.box.button_cookie_allow Az összes elfogadása gomb feliratát adja vissza.

{{ text.box.button_cookie_allow }} Összes elfogadása text.box.button_cookie_decline A szükségesek elfogadása gomb feliratát adja vissza.

{{ text.box.button_cookie_decline }} Szükségesek elfogadása text.box.button_set Az elfogadom gomb feliratát adja vissza.

{{ text.box.button_set }} Elfogadom text.box.button_settings A beállítások gomb feliratát adja vissza.

{{ text.box.button_settings }} Beállítások

---

*Original source: [https://unas.hu/tudastar/design/beagyazott-cookie-sav](https://unas.hu/tudastar/design/beagyazott-cookie-sav)*
