# Login válasz

> **Source:** https://unas.hu/tudastar/api/azonositas-login-valasz  
> **Crawled:** 2025-09-17T07:58:15.222Z

---

Login válasz A visszakapott token Bearer autorizációs HTTP fejlécként használandó a későbbi hívásokhoz.

A lejárati időn belül a token több híváshoz is használható, így NEM szükséges minden más hívás előtt a login kérés.

Megfelelő API kulcs megadása esetén a sikeres XML válaszban az alábbi adatok jelennek meg.

Token string A későbbi hívásoknál használandó folyamat azonosító token.

Expire string A token érvényességének lejárati időpontja.

ShopId string A webáruház Unas rendszerbeli egyedi azonosítója.

Subscription string A webáruház Unas rendszerbeli előfizetési csomagja.

Permissions object Az API kulcshoz tartozó jogosultságok.

Permissions.Permission string Egy konkrét végpont, melyhez biztosított a hozzáférés.

Lehetséges értékek getOrder setOrder getStock setStock getProduct setProduct getProductDB setProductDB getProductParameter setProductParameter getCategory setCategory getCustomer setCustomer checkCustomer getCustomerGroup setCustomerGroup getNewsletter setNewsletter getScriptTag setScriptTag getPage setPage getPageContent setPageContent getStorage setStorage getAutomatism setAutomatism getOrderStatus setOrderStatus getCoupon setCoupon getMethod setMethod getOrderType setOrderType WebshopInfo object A webáruházra vonatkozó egyéb technikai adatok.

WebshopInfo.WebshopName string A webáruház neve.

WebshopInfo.WebshopURL string A webáruház elérési URL-je.

WebshopInfo.Contact object Kapcsolattartói adatok.

WebshopInfo.Contact.Name string Kapcsolattartó neve.

WebshopInfo.Contact.Email string Kapcsolattartó email címe.

WebshopInfo.Contact.Phone string Kapcsolattartó telefonszáma.

WebshopInfo.Contact.Mobile string Kapcsolattartó mobiltelefonszáma.

WebshopInfo.Trader object Webáruház üzemeltetőre vonatkozó adatok.

WebshopInfo.Trader.Name string Webáruház üzemeltető neve.

WebshopInfo.Trader.Country string Webáruház üzemeltető országa.

WebshopInfo.Trader.ZIP string Webáruház üzemeltető irányítószáma.

WebshopInfo.Trader.County string Webáruház üzemeltető megyéje.

WebshopInfo.Trader.City string Webáruház üzemeltető települése.

WebshopInfo.Trader.Address string Webáruház üzemeltető pontos címe.

WebshopInfo.Trader.Phone string Webáruház üzemeltető telefonszáma.

WebshopInfo.Trader.Fax string Webáruház üzemeltető fax száma.

WebshopInfo.Trader.VAT string Webáruház üzemeltető adószáma.

WebshopInfo.Trader.EUVAT string Webáruház üzemeltető közösségi (EU) adószáma.

WebshopInfo.Trader.Email string Webáruház üzemeltető email címe.

WebshopInfo.Trader.RegistrationNumber string Cég esetén a webáruház üzemeltető cégjegyzékszáma.

WebshopInfo.Trader.RegistrationCourt string Cégjegyzéket vezető bíróság.

WebshopInfo.Trader.RegistrationNumberSE string Egyéni vállalkozó nyilvántartási száma.

WebshopInfo.Trader.License string Működési engedély száma.

WebshopInfo.Trader.RegistrationDate string Nyilvántartásba vétel időpontja.

WebshopInfo.Trader.BankAccount string Webáruház üzemletető bankszámlaszáma.

WebshopInfo.Trader.IBAN string Webáruház üzemletető IBAN azonosítója.

WebshopInfo.Trader.Address string Személyes átvételi cím (ha más, mint a székhely).

WebshopInfo.Trader.Website string Weboldal címe.

WebshopInfo.PlusData object További, egyedileg megadott adatok.

WebshopInfo.PlusData.Data object Egy konkrét megadott további adat.

WebshopInfo.PlusData.Data.Name string Egy konkrét megadott további adat neve.

WebshopInfo.PlusData.Data.Value string Egy konkrét megadott további adat értéke.

WebshopInfo.Languages object Áruházban használt nyelvek.

WebshopInfo.Languages.Language object Áruházban használt nyelv.

WebshopInfo.Languages.Language.Code string Egy konkrét nyelv kódja.

WebshopInfo.Languages.Language.Default string Ez-e az alapnyelv.

Lehetséges érték yes Status string Azonosítás státusza.

Lehetséges érték ok

---

*Original source: [https://unas.hu/tudastar/api/azonositas-login-valasz](https://unas.hu/tudastar/api/azonositas-login-valasz)*
