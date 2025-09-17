# getProduct kérés

> **Source:** https://unas.hu/tudastar/design/js-api-product-request  
> **Crawled:** 2025-09-17T08:15:26.691Z

---

getProduct kérés Az itt látható getProduct kéréssel tudjuk futásidőben lekérni szkript alapon egy adott termék vagy termékek adatait.

A válaszul kapott adatszerkezet megegyezik a normál API válaszával.

<script> UNAS.getProduct(function(result) { // TODO },{sku:'[sku]',content_type:'[content_type]',lang:'[lang]'}); </script> sku string A termék cikkszáma.

Ha ezt a mezőt használod, akkor csak kérésben használt cikkszámú termék fog megjelenni a válaszban.

Vesszővel elválasztva több cikkszám is megadható, így több termék is lekérdezhető.

Fontos! A cikkszám(ok) megadása kötelező, enélkül üres választ kapunk a hívásra! content_type enum Meghatározhatod, milyen adatok kerüljenek be a válaszba egy termékhez.

Négy szint közül választhatsz.

Ha ennek értékét nem határozod meg a kérésben, úgy az alapértelmezett short részletességgel kapsz választ.

Választható szintek minimal Gyors adatlekérés, minimális adathalmazzal.

short Szűkített lista, bővített törzsadatokkal.

normal Normál lista, leggyakrabban használt törzsadatokkal, alapértelmezett típus.

full Teljes lista, minden termék adattal.

Csak akkor érdemes használni, ha valóban szükséges.

lang string Meghatározhatod, hogy milyen nyelvű termék adatokat szeretnél letölteni.

A nyelvet az ISO 639-1 szabvány szerinti két karakteres kóddal kell meghatározni (pl.: hu, en, de).

Az adatszerkezet fejezetben külön badge jelöli a nyelvek szempontjából kezelt adatokat.

---

*Original source: [https://unas.hu/tudastar/design/js-api-product-request](https://unas.hu/tudastar/design/js-api-product-request)*
