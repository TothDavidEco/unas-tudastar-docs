# getNewsletter kérés

> **Source:** https://unas.hu/tudastar/api/hirlevel-feliratkozok-getNewsletter-keres  
> **Crawled:** 2025-09-17T08:00:29.309Z

---

getNewsletter kérés getNewsletter kérésben határozhatod meg, milyen feltételek alapján szeretnéd a feliratkozókat listázni.

A getNewsletter kérés válasz formátumáról az adatszerkezet fejezetben olvashatsz.

A kérésben szereplő feltételek kombinálhatók.

Type enum Feliratkozó típusa.

Használható értékek subscriber Feliratkozó customer Vásárló Auth enum A feliratkozás állapotára utal, egyes rendszerek "double opt-in"-ként hivatkoznak erre az adatra - valójában a megerősítésre vonatkozik.

Használható értékek yes vagy 1 Megerősítette feliratkozását no vagy 0 Nem erősítette meg feliratkozását TimeStart unix timestamp Ezen időpont után feliratkozott igénylőket listázhatod ezzel a szűrő feltétellel.

TimeEnd unix timestamp Ezen időpont előtt feliratkozott igénylőket listázhatod ezzel a szűrő feltétellel.

Email string Konkrét email cím ellenőrzése, lekérése a rendszerből.

---

*Original source: [https://unas.hu/tudastar/api/hirlevel-feliratkozok-getNewsletter-keres](https://unas.hu/tudastar/api/hirlevel-feliratkozok-getNewsletter-keres)*
