# getAutomatism kérés

> **Source:** https://unas.hu/tudastar/api/automata-folyamatok-getAutomatism-keres  
> **Crawled:** 2025-09-17T08:01:49.121Z

---

getAutomatism kérés getAutomatism kérésben határozhatod meg, hogy milyen feltételek alapján szeretnéd az automata folyamatokat listázni.

A getAutomatism kérés válasz formátumáról az adatszerkezet fejezetben olvashatsz.

A kérésben szereplő feltételek kombinálhatók.

Id integer Az egyedi azonosítója alapján kérdezhetsz le egy automatizmust.

Active string Aktív illetve inaktív automatizmusokra szűrhetsz.

Használható értékek yes no Schedule enum Időzített vagy azonnal lefutó folyamatokra szűrhetsz.

Használható értékek instant Azonnali folyamat delayed Időzített folyamat Operation enum Csak a kérésben szereplő művelettel létrehozott automatizmusok fognak szerepelni a válaszban.

használható értékek email E-mail küldés webhook Webhook change_customer_group Vásárló csoportba helyezés Event enum Csak a kérésben szereplő eseménnyel létrehozott automatizmusok fognak szerepelni a válaszban.

Az alábbi eseményekre tudsz szűrni.

order_send Megrendelés leadás vásárló felületen order_send_thirdparty Megrendelés beérkezése külső rendszerből abandoned_cart Kosárelhagyás newsletter_subscribe Hírlevélre feliratkozás newsletter_unsubscribe Hírlevélről leiratkozás customer_registration Vásárló regisztráció customer_modification Vásárló adatok módosítása customer_modify_admin Vásárló módosítása adminisztrátor által customer_delete Vásárló törlés successful_payment Sikeres fizetés

---

*Original source: [https://unas.hu/tudastar/api/automata-folyamatok-getAutomatism-keres](https://unas.hu/tudastar/api/automata-folyamatok-getAutomatism-keres)*
