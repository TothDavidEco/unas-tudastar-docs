# Vásárlási feltételek oldaltartalom

> **Source:** https://unas.hu/tudastar/design/vasarlasi-feltetelek-oldaltartalom  
> **Crawled:** 2025-09-17T08:13:55.369Z

---

Vásárlási feltételek oldaltartalom Az információk oldalon jelennek meg a különböző tájékoztatók, amelyek kapcsolódnak a vásárlási folyamatokhoz, illetve elengedhetetlenek egy webáruház szabályszerű működéséhez.

Ilyen tájékoztatók az Általános szerződési feltételek, Vásárlási tudnivalók és az Adatkezelési tájékoztató.

Ezeket a Beállítások / Vásárlási feltételek / Általános szerződési feltételek, a Beállítások / Vásárlási feltételek / Adatkezelési tájékoztató és a Beállítások / Vásárlási feltételek / Vásárlási tudnivalók menüpontok alatt van lehetőséged szerkeszteni.

A sablonhoz tartozó fájl: content_terms_1.html tab_count A megjelenő lapfülek számát adja vissza.

{{ tab_count }} tabs A lapfülek tömbjét adja vissza.

{% for tab in tabs %} .....

{% endfor %} tab.title Az adott lapfül címét adja vissza.

{{ tab.title }} tab.id Az adott lapfül azonosítóját adja vissza.

{{ tab.id }} tab.embedded Csak akkor igaz a feltétel, ha az adott lapfülön lévő tájékoztató szerkesztésénél a Hogyan szerkeszti? beállításnál a HTML kóddal, és saját PDF feltöltésével opció van kiválasztva.

Ez a beállítási lehetőség csak az Általános szerződési feltételek és az Adatkezelési tájékoztató esetében létezik.

{% if tab.embedded %} .....

{% endif %} tab.content Az adott lapfülhöz beállított HTML tartalmat adja vissza.

A mező csak a HTML kóddal, és saját PDF feltöltésével beállítás mellett van értelmezve.

{{ tab.content }} tab.pdf_disp Csak akkor igaz a feltétel, ha a szerkesztés módja Több szekciós beépített szerkesztővel, automatikus PDF generálással (ajánlott).

{% if tab.pdf_disp %} .....

{% endif %} tab.pdf_url Az adott lapfülön található tartalom alapján generált PDF tartalomra mutató link URL-t adja vissza.

{{ tab.pdf_url }} tab.parts Az adott lapfülön található tartalom részeinek tömbjét adja vissza.

Ezek az adminisztrációs felületen lévő szerkesztő sorszámozott részeiben szerkeszthetők egyenként.

{% for part in tab.parts %} .....

{% endfor %} part.title_disp Csak akkor igaz a feltétel, ha az adott tartalmi rész rendelkezik címmel.

{% if part.title_disp %} .....

{% endif %} part.num Az adott tartalmi elem sorszámát adja vissza.

{{ part.num }} part.title Az adott tartalmi elem címét adja vissza.

{{ part.title }} part.content Az adott tartalmi elem tartalmát adja vissza.

{{ part.content }} tab_default_disp Csak akkor igaz a feltétel, ha GET paraméterben kap lapfül azonosítót az oldal, például tab=terms.

{% if tab_default_disp %} .....

{% endif %} tab_default A GET paraméterben megkapott lapfül azonosítót adja vissza.

{{ tab_default }} text.printing A nyomtatás gomb feliratát adja vissza.

{{ text.printing }} Nyomtatás

---

*Original source: [https://unas.hu/tudastar/design/vasarlasi-feltetelek-oldaltartalom](https://unas.hu/tudastar/design/vasarlasi-feltetelek-oldaltartalom)*
