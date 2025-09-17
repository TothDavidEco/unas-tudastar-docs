# Limitációk

> **Source:** https://unas.hu/tudastar/api/limitaciok  
> **Crawled:** 2025-09-17T07:58:19.834Z

---

Limitációk Biztonsági okokból sikeres és sikertelen hívások számát is limitáljuk.

A limitek megsértése esetén minden esetben 1 órára letiltjuk IP cím alapján a kliens hozzáférését az adott webáruházhoz.

Sikeres hívások esetén minden végpontnál külön jelezzük az arra vonatkozó limitációkat.

Sikertelen hívások maximális száma minden végponton 20 db, sikeres hívás azonban lenullázza a sikertelen hívás számlálót.

Óránként maximum küldhető hívások száma egy IP címről: PREMIUM 2000 hívás / óra VIP 6000 hívás / óra Tiltás esetén a válaszban jelezzük, hogy az adott végpont pontosan mikor lesz újra használható: <?xml version="1.0" encoding="UTF-8" ?> <Error>Too much getOrder query, IP is banned till 02.28.2022 10:00:00</Error> A set hívás esetén felküldhető XML maximális mérete 128 MB lehet.

Az API rendszeren bármely nap éjfélkor (±10 perc) karbantartást végezhetünk, így ekkor nem javasoljuk semmilyen API hívás indítását.

A terhelés megfelelő elosztása érdekében a nagyobb (pl.

naponta egyszer indított) API hívásokat véletlenszerű időpontra célszerű ütemezni.

Ha 10 perc alatt 10 olyan hívás érkezik, ami alapján webáruház nem azonosítóható (pl.: hibás API kulcs, hibás autentikációs adatok, stb...), akkor az IP címet letiltjuk, így arról egyik webáruház API felülete sem lesz elérhető, az API semmilyen választ nem küld 2 órán keresztül.

---

*Original source: [https://unas.hu/tudastar/api/limitaciok](https://unas.hu/tudastar/api/limitaciok)*
