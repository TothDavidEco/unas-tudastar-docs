# Fórum oldaltartalom

> **Source:** https://unas.hu/tudastar/design/forum-oldaltartalom  
> **Crawled:** 2025-09-17T08:12:36.805Z

---

Fórum oldaltartalom A látogató a fórum oldalon tudja megtekinteni az áruház fórumában létrehozott témákat illetve itt van lehetőség újakat is létrehozni.

A funkciót a Marketing / Vélemény, Szavazás, Fórum / Fórum menüpont alatt a Fórum beállítások lapfül Használni akarja a Fórum Funkciót beállításával tudod ki- és bekapcsolni.

A sablonhoz tartozó fájl: content_forum_1.html forum_disp Csak akkor igaz a feltétel, ha legalább egy fórumtéma létre van hozva az áruházban.

{% if forum_disp %} .....

{% endif %} paging_disp Csak akkor igaz a feltétel, ha több fórumtéma van, mint amennyi egy oldalon megjelenhet.

Ennek a számát a Marketing / Vélemény, Szavazás, Fórum / Fórum menüpont alatt a Fórum beállítások lapfül Hány téma lehet egy oldalon beállítással tudod módosítani.

{% if paging_disp %} .....

{% endif %} paging_content A lapozás részt adja vissza, amelynek külön sablonja van.

{{ paging_content }} topics A fórumtémák tömbjét adja vissza.

{% for topic in topics %} .....

{% endfor %} topic.url Az adott fórumtémára mutató link URL-t adja vissza.

{{ topic.url }} topic.title Az adott fórumtéma címét adja vissza.

{{ topic.title }} new_topic_disp Csak akkor igaz a feltétel, ha engedélyezve van a látogatók számára fórumtéma létrehozása.

Ezt a Marketing / Vélemény, Szavazás, Fórum / Fórum menüpont alatt a Fórum beállítások lapfül Ki hozhat létre fórum témát beállítással tudod módosítani.

{% if new_topic_disp %} .....

{% endif %} new_topic_form_start Az új fórumtéma létrehozásához szükséges form elem nyitó tag-et adja vissza.

{{ new_topic_form_start }} new_topic_form_end Az új fórumtéma létrehozásához szükséges form elem lezáró tag-et adja vissza.

{{ new_topic_form_end }} text.forum_topics A fórum témák szekció feliratát adja vissza.

{{ text.forum_topics }} Fórum témák text.no_topics Üres fórumra figyelmeztető szöveget adja vissza.

{{ text.no_topics }} Nincsenek témák! text.create_new_topic Az új téma létrehozása form fejlécét adja vissza.

{{ text.create_new_topic }} Új téma létrehozása text.button_create_new_topic Az új téma létrehozása gomb feliratát adja vissza.

{{ text.button_create_new_topic }} Új téma létrehozása text.topic_title Az új téma létrehozása beviteli mező címkéjét adja vissza.

{{ text.topic_title }} Téma címe

---

*Original source: [https://unas.hu/tudastar/design/forum-oldaltartalom](https://unas.hu/tudastar/design/forum-oldaltartalom)*
