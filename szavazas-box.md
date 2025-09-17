# Szavazás box

> **Source:** https://unas.hu/tudastar/design/szavazas-box  
> **Crawled:** 2025-09-17T08:12:04.419Z

---

Szavazás box A szavazás boxban az áruházban található utolsó szavazást böngészheti a látogató, amelyre tud szavazni vagy ha már megtette, akkor a szavazás eredményét láthatja.

A szavazás funkciót a Marketing / Vélemény, Szavazás, Fórum / Szavazás menüpont alatt van lehetőséged be- és kikapcsolni, valamint itt hozhatsz létre új szavazást is.

A sablonhoz tartozó fájl: box_vote_1.html vote_disp Csak akkor igaz a feltétel, ha van létrehozva szavazás az áruházban.

{% if vote_disp %} .....

{% endif %} form_start A szavazás box működéséhez szükséges űrlap nyitó tag-et adja vissza.

{{ form_start }} form_end A szavazás box működéséhez szükséges űrlap lezáró tag-et adja vissza.

{{ form_end }} vote_title Az áruházban létrehozott utolsó szavazás címét adja vissza.

{{ vote_title }} already_voted Csak akkor igaz a feltétel, ha az utolsó szavazásra már adott le szavazatot a látogató.

{% if already_voted %} .....

{% endif %} vote_options Az utolsó szavazás választási lehetőségeinek tömbjét adja vissza.

{% for option in vote_options %} .....

{% endfor %} option.

value A szavazás adott választási lehetőségéhez tartozó rádiógomb value attribútumát adja vissza (csak megválaszolatlan szavazás esetén van értelmezve).

value }} option.name A szavazás adott választási lehetőségének szövegét adja vissza.

{{ option.name }} option.percent A szavazás adott választási lehetőségének eddigi százalékos értékét adja vissza (csak megválaszolt szavazás esetén van értelmezve).

{{ option.percent }} vote_url A szavazások oldalhoz vezető URL-t adja vissza.

{{ vote_url }} text.accept_privacy_policy Az adatvédelmi tájékoztató elfogadásánál megjelenő feliratot adja vissza.

{{ text.accept_privacy_policy }} Hozzájárulok az adataim kezeléséhez és elfogadom az Adatkezelési tájékoztatót.

text.button_vote A szavazat beküldésére szolgáló gomb feliratát adja vissza {{ text.button_vote }} Szavaz text.more_votes A további szavazásokhoz vezető link feliratát adja vissza.

{{ text.more_votes }} További szavazások text.no_open_vote A nincs nyitott szavazás feliratot adja vissza.

{{ text.no_open_vote }} Nincs nyitott szavazás

---

*Original source: [https://unas.hu/tudastar/design/szavazas-box](https://unas.hu/tudastar/design/szavazas-box)*
