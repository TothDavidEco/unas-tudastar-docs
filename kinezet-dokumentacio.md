# Kinézet dokumentáció

> **Source:** https://unas.hu/tudastar/design  
> **Crawled:** 2025-09-17T07:57:59.408Z

---

<div class="loaded"> Betöltés folyamatban...

Webáruház rendszer Webáruház rendszer funkcióiIntegrációk, alkalmazásokVálasztható kinézetekReferenciák Árak Domain, webtárhely Hosting szolgáltatások WebtárhelyDomain regisztrációSSL tanúsítvány Támogatás RólunkÜgyfélszolgálatFacebook csoportHírlevél feliratkozásSzakértőkÚj fejlesztésekMegrendelés meneteWebáruház segédletAPI dokumentációKinézet dokumentációEgyedi kinézet Blog E-kereskedelmi hírek Hasznos vagy kártékony? Indíts partnerprogramot a webshopodban! Kattints a csillagok közé, itt a Triton kinézet! Email címek ellenőrzése felsőfokon Évértékelés 2024 Kinézet dokumentáció Keresés Megrendelés meneteÜgyfélfiók leírásWebáruház segédletWebtárhely dokumentációAPI dokumentációKinézet dokumentációSablon alapelemeiBoxok Belépés/ProfilChatFizetési megoldásokFórumHírekHírlevélJelszóemlékeztetőKategóriaKeresésKosárLátogató számlálóNaptárNyelvváltóÖsszehasonlításPartnerPénznemváltóPlusz adatok szűrésSzavazásSzűrésTanusítványTartalmi elemTermékajánlóTop termékekUtoljára megtekintett termékekOldaltartalmak 404 hibaBelépés nagykereskedőkéntBelépésCsomagpont módosításaCsomagpontokElőfizetésekFórumFórum témaHírekInformációkIntegráció részleteiKategóriaKeresés eredményKosárMegrendelés elküldéseMegrendelés ellenőrzéseMegrendelés nyomtatásaMegrendelés részletekMegrendelés visszaküldéseMegrendelés: fizetés és szállításMegrendelés: online fizetésNaptárPlusz oldaltartalomProfilRegisztrációRészletes keresésSikeres regisztráció / adatmódosításStartSzavazásTárolt kártyákTermék listaTermék lista - speciálisTermék részletek nyomtatásaTermék részletekTermékvéleményTöbb cím kezelésÚj cím hozzáadásaVásárlási feltételek nyomtatásaVásárlási feltételekBeágyazott elemek Ajánlom ismerősömnekAutomatikus keresési javaslatBreadcrumbCookie sávCsomagajánlatokÉrtesítő ablakokFelugró belépésFelugró termék részletekFelugró termék utóajánlatKérdés a termékrőlLapozásMarketing elemekMegrendelés lépéseiOkoskeresőOldalcímÖsszehasonlításPlusz menüpontokRészletes keresés űrlapTermék listaTermék lista - ajánlóTermék lista - csomagajánlatTermék lista - egyszerűsítettTermék lista - emailTermék lista - marketing célúTermék lista - marketing célú felugróMódosítható elemekBeállítások, változók Back-end változókBox változókDesign beállításokElem változókMenü változókStílus lapokJavaScript API Kosár getCart kérésgetCart válaszMegrendelés getOrder kérésgetOrder válaszTermék getProduct kérésgetProduct válaszVásárló getCustomer kérésgetCustomer válaszWebáruház getShop kérésgetShop válaszÍgy készíts egyedi kinézetetSablonszerkesztőIntegráció fejlesztés Kinézet dokumentációAz Unas webáruházakra TWIG segítségével lehet sablonokat készíteni.

A TWIG egy flexibilis, gyors és biztonságos sablonmotor PHP programnyelvhez.

Általánosan ismert motor, rengeteg nyílt forráskódú rendszer is ezt használja, ezáltal sok szakember ismeri.

A legnagyobb előnye, hogy általános, optimalizált funkcionalitást biztosít, átláthatóbb kódot eredményez, amivel az arculatok egyedi módosítása bárki által hatékonyan megvalósítható.

A sablonmotorról további információkat a TWIG dokumentációjában találsz.

Fontos! A jelen dokumentáció az Orion, Castor, Polaris, Antares, Pollux, Sirius, Taurus, Proteus és Triton kinézetcsaládok esetén használható, a korábbi kinézetcsaládokra nem vonatkozik.

Egyedi kinézet kezelése! Az egyedi kinézetek esetében csak azokat a sablonokat másold el egyedibe, amelyek feltétlenül szükségesek az egyedi átalakításhoz, fejlesztéshez.

A legegyszerűbb módja, ha a Beállítások / Kinézet, Arculat / Kinézet módosítás menüpont Választható kinézet átmásolása egyedi kinézethez lapfülén elmásolod egyedibe a kiválasztott kinézetet, majd a Egyedi kinézet lapfülön letöltöd azt.

Ilyenkor az egyedibe másolt kinézet az alapvetően szükséges fájljait másolja el, amik az egyedi kinézet működéséhez elengedhetetlenek.

A többi szükséges fájlt a Választható kinézet letöltése menüpont alatt le tudod tölteni és a szükséges fájllal kiegészíteni az egyedibe másolt kinézetet.

Itt érdemes mindig az adott fájl elmásolása előtt újra letölteni a teljes kinézetet, hogy az tartalmazza az időközben elkészült fejlesztéseket, javításokat.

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

*Original source: [https://unas.hu/tudastar/design](https://unas.hu/tudastar/design)*
