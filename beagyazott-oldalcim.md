# Beágyazott oldalcím

> **Source:** https://unas.hu/tudastar/design/beagyazott-oldalcim  
> **Crawled:** 2025-09-17T08:14:32.005Z

---

Beágyazott oldalcím Az adott oldalhoz tartozó oldalcímet adja vissza.

Ez az elem kerül beillesztésre a [[ title ]] mező helyére.

A sablonhoz tartozó fájl: embed_title_1.html disp Csak akkor igaz a feltétel, ha az adott oldalnak nincs letiltva design beállítás használatával a fejléce.

A title_config design beállításnál megadott oldalnév és disable párossal van lehetőség letiltani az adott oldal fejlécét vagy ugyanitt az all és disable párossal minden fejléc esetében globálisan.

{% if disp %} .....

{% endif %} tag Az adott oldal fejlécéhez tartozó tag értékét adja vissza, mely alapértelmezetten h1.

Ezt a title_config design beállítás segítségével állíthatod be.

{{ tag }} title_text Az adott oldal fejlécének a szövegét adja vissza.

{{ title_text }}

---

*Original source: [https://unas.hu/tudastar/design/beagyazott-oldalcim](https://unas.hu/tudastar/design/beagyazott-oldalcim)*
