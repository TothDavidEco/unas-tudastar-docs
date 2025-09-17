# Hírek box

> **Source:** https://unas.hu/tudastar/design/hirek-box  
> **Crawled:** 2025-09-17T08:11:34.680Z

---

Hírek box A hírek box tartalmazza az áruházban létrehozott híreket.

A box megjelenítéséhez szükséges legalább egy hírt létrehozni az áruházban a Marketing / Hírek, Naptár menüpont alatt az adott nyelven - minden nyelv esetén csak a hozzá tartozó híreket jeleníti meg.

Ebből fakadóan többnyelvű áruház esetén ha több nyelvű hírt szeretnél létrehozni, azt külön-külön nyelvenként kell létrehozni.

Itt azok a hírek jelennek meg, amelyek adatlapján bejelölésre került a Megjelenés beállítás alatt a Megjelenjen a hírek boxban? jelölőnégyzet.

A sablonhoz tartozó fájl: box_news_1.html news Az áruházban létrehozott és a boxban megjelenést beállított hírek tömbjét adja vissza az aktuálisan beállított nyelvhez kapcsolódóan.

A tömb maximálisan az adminisztrátori felületen beállított számú hírt tartalmazhatja, amit a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Boxok szekciójánál található A hírek boxban hány hír jelenjen meg beállítással módosíthatsz.

{% for news_item in news %} .....

{% endfor %} news_item.date Az adott hírnél beállított dátumot adja vissza.

{{ news_item.date }} news_item.time Az adott hírnél beállított időpontot adja vissza.

A mező csak akkor ad vissza értéket, ha ezt a Marketing / Hírek, Naptár menüpont alatt az adott hír szerkesztésénél a Hír időpontja résznél lévő Óra és perc nem szükséges jelölőnégyzettel bekapcsoltad.

{{ news_item.time }} news_item.url Az adott hírre mutató link URL-t adja vissza.

{{ news_item.url }} news_item.title Az adott hír címét adja vissza.

{{ news_item.title }} news_item.content Az adott hír tartalmát adja vissza.

{{ news_item.content }} news_item.img_exists Csak akkor igaz a feltétel, ha az adott hírnek létezik bevezető képe.

{% if news_item.img_exists %} .....

{% endif %} news_item.img_url Az adott hírhez tartozó bevezető kép forrás URL-t adja vissza.

{{ news_item.img_url }} news_url A hírek oldalra mutató link URL-t adja vissza.

{{ news_url }} news_more_disp Csak akkor igaz a feltétel, ha több megjelenítendő hír van, mint amennyi az adminisztrátori oldalon be van állítva, hogy megjelenhet.

{% if news_more_disp %} .....

{% endif %} text.button_next A hírek box egy-egy híréhez vezető link feliratát adja vissza.

{{ text.button_next }} Tovább

---

*Original source: [https://unas.hu/tudastar/design/hirek-box](https://unas.hu/tudastar/design/hirek-box)*
