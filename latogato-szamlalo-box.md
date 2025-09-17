# Látogató számláló box

> **Source:** https://unas.hu/tudastar/design/latogato-szamlalo-box  
> **Crawled:** 2025-09-17T08:11:48.461Z

---

Látogató számláló box A látogató számláló boxban lehetőség van feltüntetni a vásárlók számára, hogy hány látogató fordult meg eddig az áruházban.

A funkciót a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Boxok szekciójában lévő Látogató számláló box megjelenítése beállítás segítségével van lehetőséged aktiválni.

A sablonhoz tartozó fájl: box_counter_1.html numbers A látogatószám számjegyeinek tömbjét adja vissza.

Itt a legnagyobb helyi értéktől indulva a legkisebbig halad a rendszer.

{% for number in numbers %} .....

{% endfor %} number.value Az adott helyi értéken szereplő számot adja vissza.

{{ number.value }} count A teljes látogatószámot adja vissza egyben, egy számként.

{{ count }}

---

*Original source: [https://unas.hu/tudastar/design/latogato-szamlalo-box](https://unas.hu/tudastar/design/latogato-szamlalo-box)*
