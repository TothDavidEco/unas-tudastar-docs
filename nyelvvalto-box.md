# Nyelvváltó box

> **Source:** https://unas.hu/tudastar/design/nyelvvalto-box  
> **Crawled:** 2025-09-17T08:11:52.977Z

---

Nyelvváltó box A nyelvváltó box segítségével az áruházban beállított nyelvek közül tud választani a látogató.

A listában csak azok a nyelvek jelennek meg, amelyek hozzá vannak adva és aktívak az adminisztrációs felület Beállítások / Szövegek, Nyelvek / Nyelvek beállítása menüpontja alatt.

Az áruházban a gyári alapszövegek a beállított nyelvhez tartozó értékeket kapják meg.

A box csak akkor jelenik meg, ha legalább kettő nyelv be van állítva az áruházban, amik között lehet váltani.

A sablonhoz tartozó fájl: box_lang_1.html Fontos! Ha olyan nyelvet állítasz be, amelyhez alapértelmezetten nem tartozik fordítás, akkor magyar nyelven jelennek meg a szövegek, a fordításokat saját kezűleg kell elkészítened hozzá.

more_langs_disp Csak akkor igaz a feltétel, ha egynél több nyelv van bekapcsolva az áruházban.

{% if more_langs_disp %} .....

{% endif %} langs Az áruházban beállított nyelvek tömbjét adja vissza.

{% for lang in langs %} .....

{% endfor %} lang.name Az adott nyelv nevét adja vissza.

{{ lang.name }} lang.code Az adott nyelv kódját adja vissza.

{{ lang.code }} lang.img_url Az adott nyelvhez tartozó zászló ikon URL-t adja vissza.

{{ lang.img_url }} lang.url Az adott nyelvhez tartozó URL-t adja vissza.

{{ lang.url }} lang.selected Csak akkor igaz a feltétel, ha az adott nyelv az aktuálisan kiválasztott nyelv az áruházban.

{% if lang.selected %} .....

{% endif %}

---

*Original source: [https://unas.hu/tudastar/design/nyelvvalto-box](https://unas.hu/tudastar/design/nyelvvalto-box)*
