# API dokumentáció

> **Source:** https://unas.hu/tudastar/api  
> **Crawled:** 2025-09-17T07:57:54.778Z

---

<div class="loaded"> Betöltés folyamatban...

Webáruház rendszer Webáruház rendszer funkcióiIntegrációk, alkalmazásokVálasztható kinézetekReferenciák Árak Domain, webtárhely Hosting szolgáltatások WebtárhelyDomain regisztrációSSL tanúsítvány Támogatás RólunkÜgyfélszolgálatFacebook csoportHírlevél feliratkozásSzakértőkÚj fejlesztésekMegrendelés meneteWebáruház segédletAPI dokumentációKinézet dokumentációEgyedi kinézet Blog E-kereskedelmi hírek Hasznos vagy kártékony? Indíts partnerprogramot a webshopodban! Kattints a csillagok közé, itt a Triton kinézet! Email címek ellenőrzése felsőfokon Évértékelés 2024 API dokumentáció Keresés Megrendelés meneteÜgyfélfiók leírásWebáruház segédletWebtárhely dokumentációAPI dokumentációAzonosítás Login kérésLogin válaszPéldákLimitációkMegrendelések getOrder kérésgetOrder válaszsetOrder kéréssetOrder válaszAdatszerkezetPéldákRaktárkészlet getStock kérésgetStock válaszsetStock kéréssetStock válaszAdatszerkezetPéldákTermékek getProduct kérésgetProduct válaszsetProduct kéréssetProduct válaszAdatszerkezetgetProductDB kérésgetProductDB válaszsetProductDB kéréssetProductDB válaszPéldákTermék paraméterek getProductParameter kérésgetProductParameter válaszsetProductParameter kéréssetProductParameter válaszAdatszerkezetPéldákKategóriák getCategory kérésgetCategory válaszsetCategory kéréssetCategory válaszAdatszerkezetPéldákVásárlók getCustomer kérésgetCustomer válaszsetCustomer kéréssetCustomer válaszAdatszerkezetcheckCustomer kéréscheckCustomer válaszPéldákVásárló csoportok getCustomerGroup kérésgetCustomerGroup válaszsetCustomerGroup kéréssetCustomerGroup válaszAdatszerkezetPéldákHírlevél feliratkozók getNewsletter kérésgetNewsletter válaszsetNewsletter kéréssetNewsletter válaszAdatszerkezetPéldákScriptek getScriptTag kérésgetScriptTag válaszsetScriptTag kéréssetScriptTag válaszAdatszerkezetPéldákPlusz menük, oldalak getPage kérésgetPage válaszsetPage kéréssetPage válaszAdatszerkezetPéldákTartalmi elemek getPageContent kérésgetPageContent válaszsetPageContent kéréssetPageContent válaszAdatszerkezetPéldákFájlok, mappák getStorage kérésgetStorage válaszsetStorage kéréssetStorage válaszAdatszerkezetPéldákAutomata folyamatok getAutomatism kérésgetAutomatism válaszsetAutomatism kéréssetAutomatism válaszAdatszerkezetWebhook ellenőrzésPéldákMegrendelés státuszok getOrderStatus kérésgetOrderStatus válaszsetOrderStatus kéréssetOrderStatus válaszAdatszerkezetPéldákKuponok getCoupon kérésgetCoupon válaszsetCoupon kéréssetCoupon válaszAdatszerkezetPéldákFizetési és szállítási módok getMethod kérésgetMethod válaszsetMethod kéréssetMethod válaszAdatszerkezetPéldákTovábbi raktárak getWarehouse kérésgetWarehouse válaszsetWarehouse kéréssetWarehouse válaszAdatszerkezetPéldákMegrendelés típusok getOrderType kérésgetOrderType válaszsetOrderType kéréssetOrderType válaszAdatszerkezetPéldákÁtvételi pont csoportok getDeliveryPointGroup kérésgetDeliveryPointGroup válaszsetDeliveryPointGroup kéréssetDeliveryPointGroup válaszAdatszerkezetPéldákÁtvételi pontok getDeliveryPoint kérésgetDeliveryPoint válaszsetDeliveryPoint kéréssetDeliveryPoint válaszAdatszerkezetPéldákCsomagajánlatok getPackageOffer kérésgetPackageOffer válaszsetPackageOffer kéréssetPackageOffer válaszAdatszerkezetPéldákTermék vélemények getProductReview kérésgetProductReview válaszsetProductReview kéréssetProductReview válaszAdatszerkezetPéldákVáltozás naplóKinézet dokumentációIntegráció fejlesztés API dokumentációAz API célja, hogy lehetővé tegye az UNAS webáruházak egyszerű, akár kétirányú összekapcsolását külső (pl.: számlázó, készletkezelő, marketing stb...) rendszerekkel.

Lehetőség van adatok lekérdezésére, módosítására, új adatok rögzítésére illetve adatok törlésére.

Az API kapcsolat kialakításához fejlesztői ismeretek szükségesek.

Az API kommunikáció HTTP alapú webszolgáltatásokon keresztül történik.

Az API kapcsolat PREMIUM és VIP előfizetői csomaggal használható.

Minden kérés XML formátumban küldhető át illetve minden válasz is XML formában érkezik.

Az API a https://api.unas.eu/shop/ címen érhető el, minden funkció POST metódussal használható.

A kapcsolathoz TLS 1.2 vagy TLS 1.3 protokollt támogatjuk.

A hívás során a konkrét funkció elérési pontját az API URL után kell fűzni (pl.: https://api.unas.eu/shop/setProduct).

Sikeres hívás esetén 200-as HTTP válaszkódot adunk vissza.

Általános hiba esetén minden kérés egy XML-t ad vissza, amiben egyetlen Error node szerepel, a HTTP válaszkód ilyen esetben 400.

Az API általános működési elve, hogy az egyes kérésekben szereplő XML node-okat dolgozza fel.

Ha a kérésben szereplő XML-ben nem küldesz egy node-ot, akkor az általánosságban azt jelenti, hogy nem szeretnéd azt módosítani.

Ha üresen küldöd, akkor pedig törölni szeretnéd a korábban rögzített értéket.

Néhány esetben eltérhet a működés ettől a megoldástól.

Az API az egy kérésben szereplő entitásokat (pl.

product, stock, category, stb...) sorrendben értékeli ki és dolgozza fel.

Hiba esetén a feldolgozás leáll, a hibát a szerver visszaadja a kliensnek, de az azt követő entitásokat már nem dolgozza fel.

Weboldalunk az alapvető működéshez szükséges cookie-kat használ.

Szélesebb körű funkcionalitáshoz (marketing, statisztika, személyre szabás) egyéb cookie-kat engedélyezhetsz.

Részletesebb információkat az Adatkezelési tájékoztatóban találsz.

Működéshez szükséges cookie-k A működéshez szükséges cookie-k döntő fontosságúak a weboldal alapvető funkciói szempontjából, és a weboldal ezek nélkül nem fog megfelelően működni.

Ezek a sütik nem tárolnak személyazonosításra alkalmas adatokat.

Marketing cookie-k A marketing cookie-kat a látogatók weboldal-tevékenységének nyomon követésére használjuk.

A cél az, hogy releváns hirdetéseket tegyünk közzé az egyéni felhasználók számára (pl.

Google Ads, Facebook Ads), valamint aktivitásra buzdítsuk őket, ez pedig még értékesebbé teszi weboldalunkat.

Analitikai cookie-k Az adatok névtelen formában való gyűjtésén és jelentésén keresztül a statisztikai cookie-k segítenek a weboldal tulajdonosának abban, hogy megértse, hogyan lépnek interakcióba a látogatók a weboldallal.

Cookie-k személyre szabáshoz A személyre szabáshoz használt cookie-k segítségével olyan információkat tudunk megjegyezni, amelyek megváltoztatják a weboldal magatartását, illetve kinézetét

---

*Original source: [https://unas.hu/tudastar/api](https://unas.hu/tudastar/api)*
