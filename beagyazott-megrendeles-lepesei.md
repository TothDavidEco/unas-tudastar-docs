# Beágyazott megrendelés lépései

> **Source:** https://unas.hu/tudastar/design/beagyazott-megrendeles-lepesei  
> **Crawled:** 2025-09-17T08:14:27.365Z

---

Beágyazott megrendelés lépései A megrendelésfolyamat jelző a teljes megrendelés folyamaton végigvezet, így nyomon követheti ezáltal a vásárló, hogy aktuálisan hol tart a vásárlási folyamatban.

Figyelembe veszi a lépések számát és dinamikusan illeszkedik a lépésekhez a beállítások függvényében.

A sablonhoz tartozó fájl: embed_orderflow_1.html step_count A megrendelési folyamat lépéseinek a számát adja vissza.

{{ step_count }} steps A megrendelési folyamat lépéseinek a tömbjét adja vissza.

{% for step in steps %} .....

{% endfor %} step.key Az adott lépés azonosítóját adja vissza.

{{ step.key }} reg | mods | control | send | checkout step.number Az adott lépés sorszámát adja vissza.

{{ step.number }} step.title Az adott lépés nevét adja vissza.

{{ step.title }} actual_number Az aktuális lépés sorszámát adja vissza.

{{ actual_number }} actual_title Az aktuális lépés nevét adja vissza.

{{ actual_title }} actual_key Az aktuális lépés azonosítóját adja vissza.

{{ actual_key }} reg | mods | control | send | checkout fade_reg Csak akkor igaz a feltétel, ha a vásárló a regisztráció lépésénél áll vagy már túljutott rajta.

{% if fade_reg %} .....

{% endif %} fade_mods Csak akkor igaz a feltétel, ha a vásárló a fizetés/szállítási módok lépésénél áll vagy már túljutott rajta.

{% if fade_mods %} .....

{% endif %} fade_control Csak akkor igaz a feltétel, ha a vásárló a megrendelés ellenőrzése lépésénél áll vagy már túljutott rajta.

{% if fade_control %} .....

{% endif %} fade_send Csak akkor igaz a feltétel, ha a vásárló a megrendelés küldése lépésénél áll vagy már túljutott rajta.

{% if fade_send %} .....

{% endif %} fade_checkout Csak akkor igaz a feltétel, ha a vásárló a fizetés lépésénél áll vagy már túljutott rajta.

{% if fade_checkout %} .....

{% endif %} link_reg Csak akkor igaz a feltétel, ha a vásárló már túljutott a regisztráció lépésén.

{% if link_reg %} .....

{% endif %} link_reg_url A regisztráció oldalára vezető link URL-t adja vissza.

A link ilyen jellegű használata már nem regisztrációnak, hanem adatmódosításnak minősül.

{{ link_reg_url }} link_mods Csak akkor igaz a feltétel, ha a vásárló már túljutott a fizetési/szállítási mód megadása lépésen.

{% if link_mods %} .....

{% endif %} link_mods_url A fizetési/szállítási módok oldalára vezető link URL-t adja vissza.

{{ link_mods_url }} text.common.orderflow_newcust Az adatok megadása lépés feliratát adja vissza.

{{ text.common.orderflow_newcust }} Adatok megadása text.common.orderflow_mods A szállítási és fizetési mód választása lépés feliratát adja vissza.

{{ text.common.orderflow_mods }} Szállítás és fizetés text.common.orderflow_control Az adatok ellenőrzése lépés feliratát adja vissza.

{{ text.common.orderflow_control }} Adatok ellenőrzése text.common.orderflow_send A megrendelés elküldése lépés feliratát adja vissza.

{{ text.common.orderflow_send }} Megrendelés elküldése text.common.orderflow_checkout Az online fizetés lépés feliratát adja vissza.

{{ text.common.orderflow_checkout }} Online fizetés

---

*Original source: [https://unas.hu/tudastar/design/beagyazott-megrendeles-lepesei](https://unas.hu/tudastar/design/beagyazott-megrendeles-lepesei)*
