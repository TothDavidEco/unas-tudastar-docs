# getProductDB kérés

> **Source:** https://unas.hu/tudastar/api/termekek-getProductDB-keres  
> **Crawled:** 2025-09-17T07:59:07.737Z

---

getProductDB kérés A végpont segítségével tudod lekérni az áruházadból tömegesen, adatbázis formájában a termékeket.

Format enum A termékadatbázis fájl formátuma.

Lehetséges értékek csv Vesszővel elválasztott adatok csv2 Pontosvesszővel elválasztott adatok, alapértelmezett érték xls Excel5 formátum xlsx Excel2007 formátum txt Tabulátorral elválasztott adatok Compress enum Meghatározhatod, hogy tömörítve szeretnéd-e letölteni a termék adatbázist.

Használható értékek yes no LimitNum integer Ebben a mezőben meghatározhatod, hogy mennyi terméket szeretnél letölteni.

LimitStart integer Ha nem az összes terméket szeretnéd letölteni, itt adhatod meg, hogy hányadik terméktől induljon a letöltés.

Pozitív egész szám, csak a LimitNum paraméterrel együtt használható.

Order enum Termékek rendezése.

Lehetséges értékek category Kategóriák szerint (default) price Ár szerint name Termék neve szerint sku Cikkszám szerint id Azonosító szerint Category integer Ebben a mezőben egy kategória egyedi azonosítóját használhatod fel.

Az általad választott kategóriában szereplő termékek jelennek meg a válaszban.

Lang string Meghatározhatod, milyen nyelven szeretnéd letölteni a szöveges adatokat.

Ha a választott nyelvhez nem létezik tartalom, akkor az alap nyelvű változata szerepel majd a válaszban.

A nyelv ISO 639-1 szabvány szerinti két karakteres kódját kell használnod (pl.: hu, en, de).

TimeStart unix timestamp A mezőben meghatározott időbélyeg után módosított termékek kerülnek bele a válaszba.

TimeEnd unix timestamp A mezőben meghatározott időbélyeg előtt módosított termékek kerülnek a válaszba.

Termék adatbázis oszlopok szűrése Ha az alábbi mezők közül legalább egy szerepel a kérésben ("1" értéket kell megadni), akkor csak a termék cikkszáma és a megjelölt oszlop fog szerepelni a termék adatbázisban.

GetName Termék neve GetStatus Termék státusza GetPrice Termék normál nettó és bruttó ára GetPriceSale Termék akciós nettó és bruttó ára GetPriceSpecial További árak GetPriceAppearance Ár megjelenés GetCategory Kategória GetDescriptionShort Rövid leírás GetDescriptionLong Tulajdonságok GetLink Termékhez rögzített gyártó linkje GetMinQty Minimum rendelhető mennyiség GetStock Raktárkészlet GetUnit Mennyiségi egység GetAlterUnit Másodlagos mennyiségi egység GetWeight Tömeg GetPoint Termék után járó pont GetParam Termék paraméterek GetData Plusz adatok GetSticker Termék matricák GetAttach Kapcsolódó termékek, hasonló termékek GetPack Csomagtermék GetVariant Választható tulajdonságok GetAlterCategory Alternatív kategóriák GetImage Kép Link GetURL Termék részletek oldal URL-je GetExport Termék export beállítások GetOrder Egyedi sorrend érték GetExplicit Excplicit tartalom GetOnlineContent Online letölthető tartalom GetSeo SEF URL, Title, Description, Keywords, Alt GetType Alap típus GetImageConnect Képkapcsolat GetDiscount Kedvezmények GetUnitStep Lépésköz GetShipping Szállítási mód funkciók GetPayment Fizetési mód funkciók GetCustomerGroup Hozzárendelt vásárló csoport GetLang Hozzárendelt nyelv GetAddModDate Létrehozás dátuma, utolsó módosítás dátuma GetService Plusz szolgáltatások GetId Azonosító a webáruházban

---

*Original source: [https://unas.hu/tudastar/api/termekek-getProductDB-keres](https://unas.hu/tudastar/api/termekek-getProductDB-keres)*
