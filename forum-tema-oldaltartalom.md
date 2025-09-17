# Fórum téma oldaltartalom

> **Source:** https://unas.hu/tudastar/design/forum-tema-oldaltartalom  
> **Crawled:** 2025-09-17T08:12:39.128Z

---

Fórum téma oldaltartalom A fórum téma oldalon kerülnek listázásra az adott témához írt hozzászólások illetve itt van lehetőség új hozzászólás létrehozására is.

A sablonhoz tartozó fájl: content_forum_topic_1.html back_url A vissza gombhoz szükséges URL-t adja vissza.

{{ back_url }} topic_title Az aktuális fórumtéma címét adja vissza.

{{ topic_title }} comments_disp Csak akkor igaz a feltétel, ha van legalább egy hozzászólás a fórumtémához.

{% if comments_disp %} .....

{% endif %} paging_disp Csak akkor igaz a feltétel, ha több hozzászólás van a fórumtémához, mint amennyi egy oldalon megjelenhet.

Ennek a számát a Marketing / Vélemény, Szavazás, Fórum / Fórum menüpont alatt a Fórum beállítások lapfül Hány bejegyzés lehet egy oldalon beállítással tudod módosítani.

{% if paging_disp %} .....

{% endif %} paging_content A lapozás részt adja vissza, amelynek külön sablonja van.

{{ paging_content }} comments Az adott fórumtéma hozzászólásnak tömbjét adja vissza.

{% for comment in comments %} .....

{% endfor %} comment.name Az adott hozzászóláshoz tartozó nevet adja vissza.

{{ comment.name }} comment.date Az adott hozzászóláshoz tartozó dátumot adja vissza.

{{ comment.date }} comment.time Az adott hozzászóláshoz tartozó időpontot adja vissza.

{{ comment.time }} comment.content Az adott hozzászólás tartalmát adja vissza.

{{ comment.content }} new_comment_form_start Az új hozzászólás beküldéséhez szükséges form elem nyitó tag-et adja vissza.

{{ new_comment_form_start }} new_comment_form_end Az új hozzászólás beküldéséhez szükséges form elem lezáró tag-et adja vissza.

{{ new_comment_form_end }} new_comment_posted_name A már megadott nevet adja vissza (korábban elküldött, de hibás form esetén a korábban beírt érték).

{{ new_comment_posted_name }} new_comment_posted_email A már megadott email címet adja vissza (korábban elküldött, de hibás form esetén a korábban beírt érték).

{{ new_comment_posted_email }} new_comment_posted_comment A már megadott hozzászólást adja vissza (korábban elküldött, de hibás form esetén a korábban beírt érték).

{{ new_comment_posted_comment }} new_comment_content_error_disp Csak akkor igaz a feltétel, ha probléma volt a megadott hozzászólás szöveggel a form beküldése során.

{% if new_comment_content_error_disp %} new_comment_pp_error_disp Csak akkor igaz a feltétel, ha probléma volt az adatvédelmi tájékoztató elfogadásával a form beküldése során.

{% if new_comment_pp_error_disp %} new_comment_pp_checked Csak akkor igaz a feltétel, ha már próbáltuk beküldeni az form-ot, de valamiért hiba volt és már be volt jelölve az adatvédelmi tájékoztató elfogadása.

{% if new_comment_pp_checked %} .....

{% endif %} recaptcha_disp Csak akkor igaz a feltétel, ha a fórumtéma hozzászólásához bekapcsoltad a reCaptcha ellenőrzést.

Ezt a Marketing / Vélemény, Szavazás, Fórum / Fórum menüpont alatt a Fórum beállítások lapfül "reCaptcha" ellenőrzés beállítással tudod módosítani.

{% if recaptcha_disp %} .....

{% endif %} recaptcha_script A reCaptcha működéséhez szükséges script-et adja vissza.

{{ recaptcha_script }} recaptcha_attributes A reCaptcha működéséhez szükséges gomb attribútumait adja vissza.

{{ recaptcha_attributes }} text.button_back A vissza gomb feliratát adja vissza.

{{ text.button_back }} Vissza text.comment_on_the_topic A hozzászólás form címét adja vissza.

{{ text.comment_on_the_topic }} Hozzászólás a témához text.no_comments_in_topic Üres fórumhoz tartozó szöveget adja vissza.

{{ text.no_comments_in_topic }} Nincsenek bejegyzések ebben a témában! text.name A név mező címkéjét adja vissza.

{{ text.name }} Név text.email Az email cím mező címkéjét adja vissza.

{{ text.email }} E-mail text.comment A hozzászólás mező címkéjét adja vissza.

{{ text.comment }} Hozzászólás text.error_required Hiányzó adat esetén megjelenő hibaüzenet szövegét adja vissza.

{{ text.error_required }} Kötelező kitölteni! text.accept_privacy_policy Az adatvédelmi tájékoztató elfogadásánál megjelenő feliratot adja vissza.

{{ text.accept_privacy_policy }} Hozzájárulok az adataim kezeléséhez és elfogadom az Adatkezelési tájékoztatót.

text.error_privacy_policy Az el nem fogadott adatvédelmi tájékoztatóhoz tartozó hibaüzenet szövegét adja vissza.

{{ text.error_privacy_policy }} Nem fogadta el az Adatkezelési tájékoztatót! text.button_send_comment A hozzászólást beküldő gomb feliratát adja vissza.

{{ text.button_send_comment }} Hozzászólás elküldése

---

*Original source: [https://unas.hu/tudastar/design/forum-tema-oldaltartalom](https://unas.hu/tudastar/design/forum-tema-oldaltartalom)*
