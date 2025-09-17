# Tanusítvány box

> **Source:** https://unas.hu/tudastar/design/tanusitvany-box  
> **Crawled:** 2025-09-17T08:12:09.278Z

---

Tanusítvány box Az áruházhoz tartozó tanúsítványokat megjelenítő box.

Ilyen tanúsítvány az SSL-hez tartozó tanúsítvány vagy a különböző árösszehasonlítók által adott logó.

Az SSL-hez tartozó logót van lehetőség ki- és bekapcsolni a Beállítások / SSL beállítás menüpont alatt, azonban az árösszehasonlítók által adott logóknak csupán helyet biztosít ez a box, azok megjelenését az árösszehasonlító maga vezérli annak fényében, hogy az áruház megfelel a logóhoz tartozó feltételeknek vagy sem.

A sablonhoz tartozó fájl: box_cert_1.html certs Az áruházhoz tartozó tanúsítványok tömbjét adja vissza.

{% for cert in certs %} .....

{% endfor %} cert.content Az adott tanúsítványhoz tartozó HTML tartalmat adja vissza.

{{ cert.content }} cert.ssl_disp Csak akkor igaz a feltétel, ha az adott tanúsítvány egy SSL tanúsítvány.

{% if cert.ssl_disp: %} .....

{% endif %} cert.ssl_img_url Az adott tanúsítványhoz tartozó kép forrás URL-t adja vissza (a mező csak az SSL tanúsítványokon van értelmezve).

{{ cert.ssl_img_url }}

---

*Original source: [https://unas.hu/tudastar/design/tanusitvany-box](https://unas.hu/tudastar/design/tanusitvany-box)*
