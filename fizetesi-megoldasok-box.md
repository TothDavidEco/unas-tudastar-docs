# Fizetési megoldások box

> **Source:** https://unas.hu/tudastar/design/fizetesi-megoldasok-box  
> **Crawled:** 2025-09-17T08:11:29.989Z

---

Fizetési megoldások box A fizetési megoldások boxban jelennek meg az áruházban beállított speciális fizetési módokhoz tartozó logók.

Ezeket a fizetési módokat a Beállítások / Fizetés, Szállítás, Logisztika / Bankkártyás, Speciális fizetési módok menüpont alatt lehet bekapcsolni.

Az adott speciális fizetési mód adatlapján pedig a Megjelenítés a Fizetési megoldás boxban beállítással tudod állítani, hogy az adott speciális fizetési mód megjelenjen-e a boxban.

A sablonhoz tartozó fájl: box_checkout_1.html payment_methods Az áruházban beállított speciális fizetési módok tömbjét adja vissza.

{% for payment_method in payment_methods %} .....

{% endfor %} payment_method.link_disp Csak akkor igaz a feltétel, ha az adott speciális fizetési mód logójához tartozik link is.

{% if payment_method.link_disp %} .....

{% endif %} payment_method.url Az adott speciális fizetési mód linkhez tartozó URL-t adja vissza.

{{ payment_method.url }} payment_method.id Az adott speciális fizetési mód azonosítóját adja vissza.

{{ payment_method.id }} payment_method.title Az adott speciális fizetési módhoz tartozó link title attribútumát adja vissza.

{{ payment_method.title }} payment_method.alt Az adott speciális fizetési módhoz tartozó link alt attribútumát adja vissza.

{{ payment_method.alt }}

---

*Original source: [https://unas.hu/tudastar/design/fizetesi-megoldasok-box](https://unas.hu/tudastar/design/fizetesi-megoldasok-box)*
