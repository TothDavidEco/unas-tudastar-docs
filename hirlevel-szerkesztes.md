# Hírlevél szerkesztés

> **Source:** https://unas.hu/tudastar/admin/hirlevel-szerkesztes  
> **Crawled:** 2025-09-17T08:05:58.907Z

---

Hírlevél szerkesztés A rendszerben a regisztrált vásárlók igényelhetnek hírlevelet is.

E mellett lehetőség van arra is, hogy egy látogató regisztráció nélkül feliratkozhasson hírlevél csatornádra.

Ezen az oldalon hírlevél sablonokat készíthetsz, amiket később elküldhetsz feliratkozóidnak, vásárlóidnak.

Ezen sablonok közül választhatsz akkor is, ha nem hírlevelet, hanem csak egy egyszeri levelet küldenél vásárlódnak.

Új hírlevél sablon készítéséhez kattints a Létrehoz gombra, majd töltsd ki a hírlevél készítéséhez kapcsolódó mezőket, ezután kattints a Ment gombra.

Ha már korábban hoztál létre hírlevelet és azt szeretnéd módosítani vagy törölni, akkor kattints az adott hírlevél sorában a megfelelő gombra.

A hírlevél szövegében különböző cseremezőket használhatsz, melyek az üzenet elküldése során lecserélődnek az adott vásárló konkrét adatára.

A használható kódok a levél tárgyában és törzsében: [name] - kapcsolattartó neve [email] - kapcsolattartó email címe [cust_id] - a kapcsolattartó felhasználó egyedi azonosítója [username] - a kapcsolattartó felhasználó neve, email címes azonosítás esetén az email cím, felhasználóneves azonosítás esetén a felhasználónév [points_account] - pont egyenleg (pl.: 200 Ft) [points_account_raw] - pont egyenleg, csak számot tartalmaz pénznemet nem (pl.: 200) [discount_sum] - végösszeg kedvezmény [discount_direct] - termékből adott közvetlen kedvezmény [address] - a kapcsolattartó címe összefűzve (irányítószám, város, utca, házszám) [date] - az aktuális dátum [link_unsubscribe] - hírlevél leiratkozó link Rendeléshez kapcsolt követő levelek esetén az alábbi mezők is használhatók: [order_key]: rendelés száma [order_amount]: rendelés végösszege [order_date]: rendelés dátuma [points_credited]: pontgyűjtés használata esetén, az utolsó rendeléshez kapcsolódó felírt pont összege [address] - a kapcsolattartó címe összefűzve (irányítószám, város, utca, házszám) [shipping_address] - a szállítási címe összefűzve (irányítószám, város, utca, házszám) [url_track] - URL az adott regisztrált vásárlóhoz tartozó, webáruházi rendelés követés oldalhoz.

[link_track] - Ha az adott rendeléshez nem tartozik regisztrált vásárló, akkor a link-ben lévő azonosító alapján megnézheti az adott rendelés részleteit.

A link nem kattintható, így igény esetén hivatkozásként rárakható tetszőleges szövegre.

Speciális típus a követő hírlevél kosár elhagyáshoz.

Azoknak a regisztrált látogatóknak is küldhető beállított idő után hírlevél, akik valamilyen terméket a kosarukba helyeztek, de nem vásárolták meg azt.

Ehhez a szerveren tárolt kosártípus szükséges, amelyet beállíthatsz a Beállítások / Alapbeállítások / Működés lapfülön.

Ilyen leveleknél használható a [product_list] cseremező, ami a kosárba helyezett termékek listáját tartalmazza.

Amennyiben olyan termék listát szeretnél, amiben a termék fő képe is megjelenik, akkor használható a [product_table] cseremező, ezen felül használható olyan cseremező is, ami a termékek listáját tartalmazza olyan URL végződéssel, amivel direktben a termékek véleményezhetők, ez esetben ezt a cseremezőt tudod használni [product_list_opinion].

Irány a funkció

---

*Original source: [https://unas.hu/tudastar/admin/hirlevel-szerkesztes](https://unas.hu/tudastar/admin/hirlevel-szerkesztes)*
