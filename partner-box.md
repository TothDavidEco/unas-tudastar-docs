# Partner box

> **Source:** https://unas.hu/tudastar/design/partner-box  
> **Crawled:** 2025-09-17T08:11:57.541Z

---

Partner box Az áruházhoz kapcsolt partnerek logóit tartalmazó box.

Ilyen partnerek lehetnek a külső marketing rendszerek, minősítő rendszerek vagy árösszehasonlító rendszerek.

Ezeket rendre a Marketing / Külső marketing rendszerek, Beállítások / Külső kapcsolatok / Minősítő rendszerek és Beállítások / Külső kapcsolatok / Árösszehasonlító export, Feed menüpontok alatt van lehetőséged beállítani és az áruházhoz kapcsolni.

A sablonhoz tartozó fájl: box_partner_1.html partners Az áruházban beállított partnerek tömbjét adja vissza.

{% for partner in partners %} .....

{% endfor %} partner.custom Csak akkor igaz a feltétel, ha az adott partnerhez tartozó logó egyedi és egyben generálja a rendszer a logót és a kapcsolódó tartalmat is.

{% if partner.custom %} .....

{% endif %} partner.content A partnerhez tartozó egyedi logót adja vissza, ilyen esetben teljes HTML tartalomról van szó.

{{ partner.content }} partner.url A partnerhez tartozó link URL-t adja vissza.

{{ partner.url }} partner.alt A partnerhez tartozó link alt attribútumának az értéket adja vissza.

{{ partner.alt }} partner.nofollow A partnerhez tartozó link nofollow értékét adja vissza.

{{ partner.nofollow }} partner.img_url A partnerhez tartozó logó kép forrás URL-t adja vissza.

{{ partner.img_url }}

---

*Original source: [https://unas.hu/tudastar/design/partner-box](https://unas.hu/tudastar/design/partner-box)*
