# Naptár oldaltartalom

> **Source:** https://unas.hu/tudastar/design/naptar-oldaltartalom  
> **Crawled:** 2025-09-17T08:13:13.218Z

---

Naptár oldaltartalom A naptár oldal gyűjti össze az adott naphoz tartozó híreket.

Ide a naptár boxon keresztül juthat a látogató, ha rákattint egy olyan napra, amely naphoz tartozik publikált hír az áruházban.

A sablonhoz tartozó fájl: content_calendar_1.html Fontos! Az oldal URL-ben átírható a dátumot manuálisan, azonban ha nincs tényleges hír az adott dátumon, úgy a főoldalra lesz átirányítva.

news_disp Csak akkor igaz a feltétel, ha van hír az adott napon.

{% if news_disp %} .....

{% endif %} news Az adott napi hírek tömbjét adja vissza.

{% for news_item in news %} .....

{% endfor %} news_item.date Az adott hír publikációjának dátumát adja vissza.

{{ news_item.date }} news_item.time_disp Csak akkor igaz a feltétel, ha az adott hírnél engedélyezve van az időpont megjelenítése.

Ezt a Marketing / Hírek, Naptár menüpont alatt az adott hír szerkesztésénél a Hír időpontja résznél lévő Óra és perc nem szükséges jelölőnégyzettel lehet vezérelni.

{% if news_item.time_disp %} .....

{% endif %} news_item.time Az adott hír publikációjának időpontját adja vissza, ez alatt az óra és perc értendő.

{{ news_item.time }} news_item.title Az adott hírhez tartozó címet adja vissza.

{{ news_item.title }} news_item.content Az adott hír tartalmát adja vissza.

{{ news_item.content }} news_item.img_exists Csak akkor igaz a feltétel, ha az adott hírnek létezik a megadott bevezető képe.

{% if news_item.img_exists %} .....

{% endif %} news_item.img_url Az adott hírhez beállított bevezető kép forrás URL-t adja vissza.

{{ news_item.img_url }}

---

*Original source: [https://unas.hu/tudastar/design/naptar-oldaltartalom](https://unas.hu/tudastar/design/naptar-oldaltartalom)*
