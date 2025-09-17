# Vásárló adatbázis

> **Source:** https://unas.hu/tudastar/admin/vasarlo-adatbazis  
> **Crawled:** 2025-09-17T08:05:01.153Z

---

Vásárló adatbázis Egy áruház üzemeltető mindennapi munkája során gyakran előfordulhat a tömeges vásárlói adatok módosítására vonatkozó igény.

Lehet ez pl.

egy vásárló csoportba sorolás vagy kedvezmény beállítás, mindez tömegesen, lerövidítve az ezzel kapcsolatos adminisztrációs időt.

Erre szolgál többek között a vásárlók exportálása és importálása funkció.

Vásárlók exportálása Ezen az oldalon különböző formátumú táblázatba exportálhatod a regisztrált vásárlókat.

A letöltés során külön szabályozhatod, hogy a vásárló mely adatai szerepeljenek az exportált adatok között.

Kiválaszthatod, hogy csak azon vásárlók adatait szeretnéd-e letölteni, akik hírlevelet is igényeltek, használhatsz vásárló csoport szerinti szűrést és akár tömörítve is letöltheted az adatbázist.

Vásárlók importálása A vásárló export funkcióban letöltött adatbázist szerkesztés után itt töltheted vissza.

A rendszer a vásárlókat az email cím vagy ha nem áll rendelkezésre, akkor a megfelelő beállítás mellett a felhasználónév alapján azonosítja.

A feltöltendő adatbázis mérete maximum 5MB lehet.

Ha ezt meghaladja a fájl mérete, akkor kérjük tömörítsd be ZIP tömörítővel.

Adatbázis mezők E-mail * - A felhasználó email címe.

Telefon, Kap.

Mobil - Kapcsolattartói adatok: név, telefonszám, mobil telefonszám Száll.

Megye, Száll.

Város, Száll.

Utca, Száll.

Ország * - A szállítási címhez kapcsolódó adatok.

Név *, Szám.

Megye, Szám.

Város, Szám.

Ország * - A számlázási címhez kapcsolódó adatok.

Adószám - Ha a vásárló töltött ki adószámot, akkor ennek az értéke.

ÁFA mentesen vásárolhat * - Ha a vásárló áfa mentesen vásárolhat, akkor az értéke igen, ellenkező esetben nem.

Vásárló típus * - Amennyiben vásárló típus adatot is bekérsz a regisztráció során, akkor ennek az értéke az alábbi lehet: Magánszemély, Cég vagy Egyéb Paraméter - A vásárlóhoz kapcsolódó paraméterek, a különböző paraméterek külön oszlopban egymás mellett szerepelnek.

Hírlevél * - Ha a vásárló feliratkozott a hírlevélre, értéke igen, ellenkező esetben nem.

Pontgyűjtő számla - A vásárló aktuális pont egyenlege.

Gyűjtött pontok - A felhasználó által gyűjtött pontok összege.

Felhasznált pontok - Azon pontok összege, amelyeket a vásárló a vásárlásai során felhasznált.

Lejárt pontok - Ha a pontgyűjtés úgy van beállítva, hogy a pontok meghatározott időn belül lejárnak, akkor ezen lejárt pontok összege.

Végösszeg Kedv.

- A vásárlóhoz beállított végösszeg kedvezmény százalékos mértéke.

Termék Kedv.

- A vásárlóhoz beállított közvetlen termék kedvezmény százalékos mértéke.

Nyelv - A vásárló nyelvének nyelvkódja, pl.

hu, en, sk stb.

Rendelések száma - A vásárló rendeléseinek száma.

Rendelések összege - A vásárlóhoz kapcsolódó rendelések összege.

Utolsó rendelés - A vásárló utolsó rendelésének dátuma.

Regisztráció - A vásárló regisztrációjának dátuma.

Módosítás - Ha a vásárló módosított az adatain, akkor az utolsó módosítás dátuma.

Belépés - Az utolsó vásárló általi belépés dátuma.

IP - A regisztráció során az adott felhasználó IP címe.

Forrás - Annak az oldalnak az URL-je, ahonnan a vásárló érkezett.

Csoport - Ha a vásárló valamilyen vásárló csoportba van sorolva, akkor a vásárló csoport megnevezése.

Engedélyezve - Az áruházba való belépés engedélyezésének állapotjelzője, értéke 1 engedélyezés esetén, 0 tiltott esetben.

Megjegyzés - A vásárlóhoz kapcsolódó adminisztrátori megjegyzés.

Szállítási mód tiltás - Ha egy adott vásárlónál szállítási módot szeretnél tiltani, akkor itt kell megadni a szállítási mód nevét.

Több szállítási mód tiltása esetén | jellel elválasztva add meg a szállítási módok megnevezését, pl.

Fizetési mód tiltás - Ha egy adott vásárlónak fizetési módot szeretnél tiltani, akkor itt kell megadni a fizetési mód nevét.

Több fizetési mód tiltása esetén | jellel elválasztva add meg a szállítási módok megnevezését, pl.

Utánvéttel|Fizetés BARION-nal.

Engedélyezte a profilalkotást - Ebben a mezőben azt lehet leolvasni, hogy a vásárló a regisztráció során engedélyezte-e a profil alkotást.

Kódolt jelszó - A vásárló által megadott jelszó bcrypt kódolással.

Jelszó - Új vásárló rögzítése esetén hozz létre egy ilyen mezőt és ebbe add meg a kívánt jelszót a vásárlóhoz.

Meglévő vásárló esetén nem módosítható.

Rendelések összege külső rendszerekben - Ha külső rendszerben is vannak rögzítve rendelések az adott vásárlóhoz, akkor ebbe a mezőbe add meg ezen rendelések összegét és ezt hozzá adjuk a Rendelések összege mezőhöz, az érték mindig az alap pénznemben legyen megadva.

A vásárló import funkció segítségével nem módosítható a Paraméter, a Rendelések száma, a Rendelések összege, az Engedélyezte a profilalkotást, a Regisztráció, a Módosítás és a Belépés mezők értékei.

A fenti kötelező adatok (*-al megjelölt) kitöltésével új felhasználót is lehet rögzíteni a rendszerbe, felhasználót törölni viszont import funkcióval nem lehetséges.

Irány a funkció

---

*Original source: [https://unas.hu/tudastar/admin/vasarlo-adatbazis](https://unas.hu/tudastar/admin/vasarlo-adatbazis)*
