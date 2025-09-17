# Fórum box

> **Source:** https://unas.hu/tudastar/design/forum-box  
> **Crawled:** 2025-09-17T08:11:32.342Z

---

Fórum box A fórum boxban jelenhetnek meg az áruház fórumában létrehozott témák illetve a téma linkek.

A box csak akkor jelenik meg, ha be van kapcsolva a fórum funkció a Marketing / Vélemény, Szavazás, Fórum / Fórum menüpont alatt a Fórum beállítások lapfülön a Fórum funkció beállítás a Igen, létre akarok hozni különböző fórum témákat értékre van állítva.

A sablonhoz tartozó fájl: box_forum_1.html forum_url A fórum oldalra mutató URL-t adja vissza.

{{ forum_url }} forum_disp Csak akkor igaz a feltétel, ha van legalább egy létrehozott téma a fórumban.

Fórum témát a Marketing / Vélemény, Szavazás, Fórum / Fórum menüpont alatt a Fórum témák, bejegyzések lapfülnél van lehetőséged létrehozni.

{% if forum_disp %} .....

{% endif %} topics A fórumban létrehozott témák tömbjét adja vissza.

{% for topic in topics %} .....

{% endfor %} topic.link Az adott fórumtémára mutató URL-t adja vissza.

{{ topic.link }} topic.title Az adott fórumtéma címét adja vissza.

{{ topic.title }} forum_link_disp Csak akkor igaz a feltétel, ha ötnél több téma van az áruház fórumában.

{% if forum_link_disp %} .....

{% endif %} new_topic_link_disp Csak akkor igaz a feltétel, ha engedélyezve van a fórumtéma létrehozása az adminisztrátori felület Marketing / Vélemény, Szavazás, Fórum / Fórum menüpontjában a Fórum beállítások lapfül Ki hozhat létre fórum témát beállítása alatt.

{% if new_topic_link_disp %} .....

{% endif %} text.more_topics Ha ötnél több fórumtéma van, akkor ez a szöveg jelenik meg feliratként a további témákhoz vezető linken.

{{ text.more_topics }} További témák text.forum A fórum funkció címét adja vissza.

{{ text.forum }} Fórum text.no_topics Ha még nincs fórumtéma az áruházban, akkor ez a szöveg jelenik meg feliratként.

{{ text.no_topics }} Nincsenek témák! text.create_topic Ha engedélyezve van a fórumtéma létrehozás, akkor ez a szöveg jelenik meg feliratként a linken.

{{ text.create_topic }} Téma létrehozás

---

*Original source: [https://unas.hu/tudastar/design/forum-box](https://unas.hu/tudastar/design/forum-box)*
