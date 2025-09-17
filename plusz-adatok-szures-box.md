# Plusz adatok szűrés box

> **Source:** https://unas.hu/tudastar/design/plusz-adatok-szures-box  
> **Crawled:** 2025-09-17T08:12:02.100Z

---

Plusz adatok szűrés box A plusz adat szűrés boxban lehetőség van az áruházban definiálható három plusz adatra szűrni.

Ezt a funkciót a Beállítások / Alapbeállítások menüpont alatt a Működés lapfül Szűrés szekciójában a Szűrés box bekapcsolása (Termék plusz adatokra) kapcsolóval van lehetőséged aktiválni.

A három plusz adathoz külön mezők vannak definiálva, amiknél a szükséges paramétereket megfelelően megadva, kapható vissza a kívánt sorszámú plusz adathoz tartozó értékek.

A sablonhoz tartozó fájl: box_product_data_1.html no_data Csak akkor igaz a feltétel, ha nincs egy plusz adat sem definiálva az áruházban.

{% if no_data %} .....

{% endif %} data_[1|2|3]_disp Csak akkor igaz a feltétel, ha az [1|2|3].

plusz adat definiálva van az áruházban.

{% if data_1_disp %} .....

{% endif %} data_[1|2|3]_name Az [1|2|3].

plusz adat nevét adja vissza.

{{ data_1_name }} select_[1|2|3]_onchange Az [1|2|3].

plusz adatot kiválasztó select onchange eseményét adja vissza.

{{ select_1onchange }} data_[1|2|3]_options Az [1|2|3].

plusz adat értékeinek tömbjét adja vissza.

{% for option in data_1_options %} .....

{% endfor %} option.value Az adott plusz adat értékéhez tartozó opció értékét adja vissza.

{{ option.value }} option.name Az adott plusz adat értékéhez tartozó opció nevét adja vissza.

{{ option.name }} option.selected Csak akkor igaz a feltétel, ha az adott plusz adat értékéhez tartozó opció van kiválasztva.

{% if option.selected %} .....

{% endif %} text.no_available_filter A szűrési lehetőségek hiányára felhívó szöveget adja vissza.

{{ text.no_available_filter }} Nincs szűrési lehetőség text.please_select A szűrőben alapból megjelenő opció szövegét adja vissza.

{{ text.design.art_data_select }} Kérem válasszon!

---

*Original source: [https://unas.hu/tudastar/design/plusz-adatok-szures-box](https://unas.hu/tudastar/design/plusz-adatok-szures-box)*
