# Beágyazott ajánlom ismerősömnek

> **Source:** https://unas.hu/tudastar/design/beagyazott-ajanlom-ismerosomnek  
> **Crawled:** 2025-09-17T08:13:59.874Z

---

Beágyazott ajánlom ismerősömnek Az "Ajánlom ismerősömnek" funkcióhoz tartozó oldal felugró ablakban jelenik meg a gyári kinézetekben.

A funkció a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Termék megjelenések szekciójában található Termék funkciók használata beállítással lehet ki- és bekapcsolni az Ajánlom ismerősömnek jelölőnégyzet segítségével.

A sablonhoz tartozó fájl: embed_recommend_1.html recommend_disp Csak akkor igaz a feltétel, ha legalább egy termék van az ajánló listában.

{% if recommend_disp %} .....

{% endif %} recaptcha_div A reCaptcha működéséhez szükséges div elemet adja vissza.

{{ recaptcha_div }} recaptcha_script A reCaptcha működéséhez szükséges szkriptet adja vissza.

{{ recaptcha_script }} form_start Az ajánlás küldéséhez szükséges form nyitó tag-et adja vissza.

{{ form_start }} form_end Az ajánlás küldéséhez szükséges form lezáró tag-et adja vissza.

{{ form_end }} recommend_sender_name Bejelentkezett állapotban a felhasználó nevét adja vissza.

{{ recommend_sender_name }} recommend_sender_email Bejelentkezett állapotban a felhasználó email címét adja vissza.

{{ recommend_sender_email }} product_list Az ajánlásban szereplő termékek listáját adja vissza, mely lista a Beágyazott elemek > Termék lista sablonját használja.

{{ product_list }} text.recommend_to_someone Az ajánlom az ismerősömnek ablak címét adja vissza.

{{ text.recommend_to_someone }} Ajánlom ismerősömnek text.recommend_text Az ajánlom ismerősömnek ablak alcímét adja vissza.

{{ text.recommend_text }} Itt ajánlhatja ismerősének a választott termékeket text.mail_sent A sikeres ajánlás elküldése esetén megjelenő feliratot adja vissza.

{{ text.mail_sent }} A levelet elküldtük! text.recipient_email A címzett email cím mezőjének feliratát adja vissza.

{{ text.recipient_email }} Ismerősöm e-mail címe: text.name A küldő név mezőjének feliratát adja vissza.

{{ text.name }} Név text.email A küldő email cím mezőjének feliratát adja vissza.

{{ text.email }} E-mail text.message Az üzenet mező feliratát adja vissza.

{{ text.message }} Üzenet text.accept_privacy_policy Az adatvédelmi tájékoztató elfogadásánál megjelenő feliratot adja vissza.

{{ text.accept_privacy_policy }} Hozzájárulok az adataim kezeléséhez és elfogadom az Adatkezelési tájékoztatót.

text.button_send_recommend Az ajánlás elküldésére szolgáló gomb feliratát adja vissza.

{{ text.button_send_recommend }} Ajánlat elküldés

---

*Original source: [https://unas.hu/tudastar/design/beagyazott-ajanlom-ismerosomnek](https://unas.hu/tudastar/design/beagyazott-ajanlom-ismerosomnek)*
