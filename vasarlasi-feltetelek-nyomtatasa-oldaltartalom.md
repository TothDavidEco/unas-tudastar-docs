# Vásárlási feltételek nyomtatása oldaltartalom

> **Source:** https://unas.hu/tudastar/design/vasarlasi-feltetelek-nyomtatasa-oldaltartalom  
> **Crawled:** 2025-09-17T08:13:53.123Z

---

Vásárlási feltételek nyomtatása oldaltartalom A vásárlási feltételek nyomtatása oldal tulajdonképpen maga a vásárlási feltételek oldal teljes HTML alapú változata, ami alapján a PDF generálása történik.

A sablonhoz tartozó fájl: content_terms_print_1.html css A nyomtatásnál használt gyári CSS kódot adja vissza.

{{ css }} title Az adott dokumentum címét adja vissza.

{{ title }} id Az információs oldal azonosítóját adja vissza.

{{ id }} embedded Csak akkor igaz a feltétel, ha az adott információs oldal szerkesztésénél a Hogyan szerkeszti? beállításnál a HTML kóddal, és saját PDF feltöltésével opció van kiválasztva.

Ez a beállítási lehetőség csak az Általános szerződési feltételek és az Adatkezelési tájékoztató esetében használható.

{% if embedded %} .....

{% endif %} content Az információs oldalhoz beállított HTML tartalmat adja vissza.

A mező csak a HTML kóddal, és saját PDF feltöltésével beállítás mellett van értelmezve.

{{ content }} parts Az információs oldalon található tartalom részeinek tömbjét adja vissza.

Ezek az adminisztrációs felületen lévő szerkesztő sorszámozott részeiben szerkeszthetők egyenként.

{% for part in parts %} .....

{% endfor %} part.title Az adott tartalmi elem címét adja vissza.

{{ part.title }} part.content Az adott tartalmi elem tartalmát adja vissza.

{{ part.content }}

---

*Original source: [https://unas.hu/tudastar/design/vasarlasi-feltetelek-nyomtatasa-oldaltartalom](https://unas.hu/tudastar/design/vasarlasi-feltetelek-nyomtatasa-oldaltartalom)*
