# Integráció részletei oldaltartalom

> **Source:** https://unas.hu/tudastar/design/integracio-reszletei-oldaltartalom  
> **Crawled:** 2025-09-17T08:12:46.100Z

---

Integráció részletei oldaltartalom A tájékoztató szövegek oldal tulajdonképpen a fizetési módokhoz kapcsolódó tartalmakat jeleníti meg.

Bizonyos fizetési módok esetében a Beállítások / Fizetés, Szállítás, Logisztika / Fizetési módok menüpontban az adott fizetési mód módosítására kattintva a felső gombsornál egy Tájékoztató szövegek gomb is látható, erre kattintva juthatsz az ehhez kapcsolódó szerkesztő oldalára.

Itt szekciókra bontva tudod szerkeszteni a tartalmakat.

Amennyiben egy alapértelmezett szekcióról van szó, abban az esetben az Alapbeállítás gombra kattintva lehetőség van visszaállítani a szekció szövegét az alapértékre.

A sablonhoz tartozó fájl: content_integration_details_1.html sections Az adott speciális fizetési mód tájékoztató szekcióinak a tömbjét adja vissza.

{% for section in sections %} .....

{% endfor %} section.title_disp Csak akkor igaz a feltétel, ha az adott szekciónak van címe.

{% if section.title_disp %} .....

{% endif %} section.title Az adott szekció címét adja vissza.

{{ section.title }} section.content_disp Csak akkor igaz a feltétel, ha az adott szekciónak van tartalma {% if section.content_disp %} .....

{% endif %} section.content Az adott szekció tartalmát adja vissza.

{{ section.content }}

---

*Original source: [https://unas.hu/tudastar/design/integracio-reszletei-oldaltartalom](https://unas.hu/tudastar/design/integracio-reszletei-oldaltartalom)*
