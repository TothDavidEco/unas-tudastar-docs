# Termékvélemény oldaltartalom

> **Source:** https://unas.hu/tudastar/design/termekvelemeny-oldaltartalom  
> **Crawled:** 2025-09-17T08:13:46.068Z

---

Termékvélemény oldaltartalom Az adott termékhez kapcsolódó véleményeket összegző oldal, amelyre a termék részletek oldalról juthat el, amennyiben a funkció aktív az áruházban.

A funkciót a Marketing / Vélemény, Szavazás, Fórum / Vélemény menüpont alatt a Termék vélemény beállítások lapfül A látogatók írhatnak véleményt a termékekről? beállításhoz tartozó Igen, a beépített funkció segítségével opció segítségével lehet bekapcsolni.

A sablonhoz tartozó fájl: content_product_reviews_1.html Fontos! A funkcióhoz tartozó sablon csak abban az esetben van használva, ha az áruházba beépített funkciót van használatban, a Facebook alapú esetben nincs rá lehetőség.

back_url Az adott termék oldalára vezető link URL-t adja vissza, ahonnan a termék vélemény oldalra jutott.

{{ back_url }} already_reviewed Csak akkor igaz a feltétel, ha legalább egy vélemény már van írva a termékhez.

{% if already_reviewed %} .....

{% endif %} reviews_disp Csak akkor igaz a feltétel, ha be van kapcsolva a termékvéleményezés funkció.

{% if reviews_disp %} .....

{% endif %} product_name Az adott termék nevét adja vissza, amelyhez tartozó véleményeket tartalmazza az oldal.

{{ product_name }} product_img_exists Csak akkor igaz a feltétel, ha van megadott termékkép.

{% if product_img_exists %} .....

{% endif %} product_img_url A termék kép forrás URL-ét adja vissza.

Alapértelmezetten 100x150-es kép jelenik meg, ami a product_img_width és product_img_height back-end változókkal felüldefiniálható.

{{ backvar(product_img_width,50) }} {{ backvar(product_img_height,50) }} ...

{{ product_img_url }} product_img_retina_exists Csak akkor igaz a feltétel, ha be van állítva a retina képarányhoz minimum és maximum érték a shop_config.img_retina_min és shop_config.img_retina_max design beállítások segítségével és a beállításokban megadott értékeknek megfelelően lehetőség van a termékhez retina kép legenerálására.

Ilyen esetben az alapértelmezett vagy a sablonban definiált képméret biztosítja az alapját a generált retina kép méretének.

{% if product_img_retina_exists %} .....

{% endif %} product_img_retina_url A termékhez tartozó retina kép forrás URL-t adja vissza.

{{ product_img_retina_url }} product_img_retina_size A termékhez tartozó retina kép méretének arányát adja vissza az alap képhez viszonyítva.

{{ product_img_retina_size }} product_img_alt A termék képének alt attribútumát adja vissza.

{{ product_img_alt }} product_img_title A termék képének title attribútumát adja vissza.

{{ product_img_title }} product_img_id A termék képének azonosítóját adja vissza.

{{ product_img_id }} product_short_desc_disp Csak akkor igaz a feltétel, ha a terméknél rögzítésre került rövid leírás.

{% if product_short_desc_disp %} .....

{% endif %} product_short_desc A termékhez tartozó rövid leírást adja vissza.

{{ product_short_desc }} product_url A termék részletek oldalára mutató link URL-t adja vissza.

{{ product_url }} form_start A termék véleményezéshez szükséges form nyitó tag-et adja vissza.

{{ form_start }} form_end A termék véleményezéshez szükséges form lezáró tag-et adja vissza.

{{ form_end }} login_needed Csak akkor igaz a feltétel, ha cak regisztrált és belépett vásárló írhat véleményt.

Ezt a Marketing / Vélemény, Szavazás, Fórum / Vélemény menüpont alatt a Termék vélemény beállítások lapfülön lévő Csak regisztrált és belépett vásárló írhat véleményt beállítással van lehetőséged módosítani.

{% if login_needed %} .....

{% endif %} only_verified_customer_can_write_opinion Csak akkor igaz a feltétel, ha csak igazolt vásárló írhat véleményt.

Ezt a Marketing / Vélemény, Szavazás, Fórum / Vélemény menüpont alatt a Termék vélemény beállítások lapfülön lévő Csak igazolt vásárló írhat véleményt beállítással van lehetőséged módosítani.

{% if only_verified_customer_can_write_opinion %} .....

{% endif %} only_verified_registered_customer_can_write_opinion Csak akkor igaz a feltétel, ha csak regisztrált és belépett vásárló írhat véleményt.

Ezt a Marketing / Vélemény, Szavazás, Fórum / Vélemény menüpont alatt a Termék vélemény beállítások lapfülön lévő Csak igazolt vásárló írhat véleményt és Csak regisztrált és belépett vásárló írhat véleményt beállítások együttesével van lehetőséged módosítani.

{% if only_verified_registered_customer_can_write_opinion %} .....

{% endif %} who_can_write_review_info_text A véleményezés korlátozottságára felhívó szöveget adja vissza.

Ezt a Marketing / Vélemény, Szavazás, Fórum / Vélemény menüpont alatt a Termék vélemény beállítások lapfülön lévő Csak igazolt vásárló írhat véleményt és Csak regisztrált és belépett vásárló írhat véleményt beállítások befolyásolják.

{{ who_can_write_review_info_text }} author_name A véleményező nevét adja vissza abban az esetben, ha korábban megadta a nevet vagy belépés után automatikusan kitöltésre került, azonban hibás form beküldés után visszakerült a látogató a véleményezés oldalra.

{{ author_name }} author_email_disp Csak akkor igaz a feltétel, ha a véleményező email címét is bekéri a véleményezés során.

Ezt az admin felület Marketing / Vélemény, Szavazás, Fórum / Vélemény menüpont Termék vélemény beállítások lapfüle alatti Vélemény írásakor email cím kezelése beállítással van lehetőséged módosítani.

{% if author_email_disp %} .....

{% endif %} author_email_error_disp Csak akkor igaz a feltétel, ha a megadott email címmel probléma volt.

{% if author_email_error_disp %} .....

{% endif %} author_email A véleményező email címét adja vissza abban az esetben, ha korábban megadta a nevet vagy belépés után automatikusan kitöltésre került, azonban hibás form beküldés után visszakerült a látogató a véleményezés oldalra.

{{ author_email }} message_error_disp Csak akkor igaz a feltétel, ha a megadott üzenettel probléma volt.

{% if message_error_disp %} .....

{% endif %} posted_message A véleményező üzenetét adja vissza (korábban elküldött, de hibás form esetén a korábban beírt érték).

{{ posted_message }} pro_con_disp Csak akkor igaz a feltétel, ha be van állítva az előnyök és hátrányok kezelése a funkciónál.

Ezt a Marketing / Vélemény, Szavazás, Fórum / Vélemény menüpont Termék vélemény beállítások lapfüle alatti Termék értékelés esetén az előnyök/hátrányok kezelése? beállítással van lehetőség módosítani.

{% if pro_con_disp %} .....

{% endif %} pro_error_disp Csak akkor igaz a feltétel, ha probléma volt a megadott előnnyel.

{% if pro_error_disp %} .....

{% endif %} posted_pro Az űrlapon a véleményező által írt előnyt adja vissza (korábban elküldött, de hibás form esetén a korábban beírt érték).

{{ posted_pro }} con_error_disp Csak akkor igaz a feltétel, ha probléma volt a megadott hátránnyal.

{% if con_error_disp %} .....

{% endif %} posted_con Az űrlapon a véleményező által írt hátrányt adja vissza (korábban elküldött, de hibás form esetén a korábban beírt érték).

{{ posted_con }} posted_score A form-on a véleményező által adott értékelés értékét adja vissza (korábban elküldött, de hibás form esetén a korábban beírt érték) {{ posted_score }} pp_error_disp Csak akkor igaz a feltétel, ha probléma volt az adatvédelmi tájékoztató elfogadásával.

{% if pp_error_disp %} .....

{% endif %} pp_accepted Csak akkor igaz a feltétel, ha korábban elküldött, de hibás űrlap esetén be volt pipálva az adatvédelmi tájékoztatót elfogadó checkbox.

{% if pp_accepted %} .....

{% endif %} recaptcha_disp Csak akkor igaz a feltétel, be van kapcsolva a véleményezés funkciónál a reCaptcha ellenőrzés.

Ezt a Marketing / Vélemény, Szavazás, Fórum / Vélemény menüpont Termék vélemény beállítások lapfüle alatti "reCaptcha" ellenőrzés beállítással van lehetőség módosítani.

{% if recaptcha_disp %} .....

{% endif %} recaptcha_script A reCaptcha működéséhez szükséges szkriptet adja vissza.

{{ recaptcha_script }} recaptcha_attributes A reCaptcha működéséhez szükséges gomb attribútumait adja vissza.

{{ recaptcha_attributes }} button_onclick_value A reCaptcha nélküli működéshez szükséges gomb onclick attribútumát adja vissza.

{{ button_onclick_value }} reviews_count Az összes eddigi vélemény számát adja vissza {{ reviews_count }} reviews_score_avg Az összes eddigi vélemény átlag pontértékét adja vissza.

{{ reviews_score_avg }} reviews_score_percent Az összes eddigi vélemény átlag pontértékét adja vissza százalékosan.

{{ reviews_score_percent }} review_star_[1|2|3|4|5]_count Az összes eddigi [1|2|3|4|5] pontot kapott vélemény számát adja vissza.

{{ review_star_1_count }} paging_disp Csak akkor igaz a feltétel, ha több véleményezés van, mint ami egy oldalra kiférne.

Az egy oldalon megjelenő vélemények számát az ehhez tartozó design változóval van lehetőség módosítani.

{% if paging_disp %} .....

{% endif %} paging_content A lapozás részt adja vissza, amelynek külön sablonja van.

{{ paging_content }} reviews A vélemények tömbjét adja vissza.

Az oldalanként megjelenő vélemények számát a review_count_per_page back-end változóval lehet meghatározni.

{{ backvar(review_count_per_page,4) }} .....

{% for review in reviews %} .....

{% endfor %} review.number Az adott vélemény sorszámát adja vissza.

{{ review.number }} review.score Az adott vélemény értékelését adja vissza.

{{ review.score }} review.date Az adott vélemény dátumát adja vissza.

{{ review.date }} review.time Az adott vélemény időpontját adja vissza.

{{ review.time }} review.author_name_disp Csak akkor igaz a feltétel, ha az adott véleményhez adtak meg véleményező nevet.

{% if review.author_name_disp %} .....

{% endif %} review.author_name Az adott véleményhez tartozó véleményező nevet adja vissza.

{{ review.author_name }} review.message Az adott vélemény szövegét adja vissza.

{{ review.message }} review.pro_disp Csak akkor igaz a feltétel, ha az adott véleménynél van megadva előny.

{% if review.pro_disp %} .....

{% endif %} review.pro Az adott véleményhez tartozó előnyt adja vissza.

{{ review.pro }} review.con_disp Csak akkor igaz a feltétel, ha az adott véleménynél van megadva hátrány.

{% if review.con_disp %} .....

{% endif %} review.con Az adott véleményhez tartozó hátrányt adja vissza.

{{ review.con }} review.images_disp Csak akkor igaz a feltétel, ha az adott véleménynél van feltöltve kép.

{% if review.images_disp %} .....

{% endif %} review.images Az adott véleményhez feltöltött képek tömbjét adja vissza.

{% for image in review.images %} .....

{% endfor %} image.url Az adott kép forrás URL-jét adja vissza.

{{ image.url }} review.admin_answer_disp Csak akkor igaz a feltétel, ha az adott véleményre az adminisztrátor válaszolt.

{% if review.admin_answer_disp %} .....

{% endif %} review.respondent Az adott véleményre válaszadó adminisztrátor nevét adja vissza.

{{ review.respondent }} review.admin_answer Az adott véleményre adott adminisztrátori választ adja vissza.

{{ review.admin_answer }} review.is_verified_customer Csak akkor igaz a feltétel, ha az adott véleményt egy igazolt vásárló írta.

{% if review.is_verified_customer %} .....

{% endif %} upload_review_images Csak akkor igaz a feltétel, ha az oldalon legalább egy kép van feltöltve a véleményekhez.

{% if upload_review_images %} .....

{% endif %} text.verified_customer Az igazolt vásárlás címke feliratát adja adja vissza.

{{ text.verified_customer }} Igazolt vásárlás text.images A képek címke feliratát adja adja vissza.

{{ text.images }} Képek text.review A vélemény(ek) feliratát adja adja vissza.

{{ text.review }} vélemény text.reviews_avg Az átlagos értékelés feliratát adja vissza.

{{ text.reviews_avg }} Átlagos értékelés text.question_no_review Még nem írt véleményt felirat szövegét adja vissza.

{{ text.question_no_review }} Még nem írt véleményt a termékről? text.button_write_review A vélemény írás gomb feliratát adja vissza.

{{ text.button_write_review }} Véleményt írok! text.button_back A vissza gomb feliratát adja vissza.

{{ text.button_back }} Vissza text.button_send Az elküldés gomb feliratát adja vissza.

{{ text.button_send }} Elküld text.advantages Az előnyök feliratát adja vissza.

{{ text.advantages }} Előnyök text.disadvantages A hátrányok feliratát adja vissza.

{{ text.disadvantages }} Hátrányok text.reviews_about_product A termékvélemények szövegét adja vissza.

{{ text.reviews_about_product }} Vélemények a termékről text.write_review_about_product A vélemény írása funkció szövegét adja vissza.

{{ text.write_review_about_product }} Vélemény írása a termékről text.not_logged_in A belépéshez kötött véleményezés figyelmeztető szövegét adja vissza.

{{ text.not_logged_in }} Csak regisztrált vásárló, belépést követően írhat véleményt.

text.only_verified_customer_can_write_opinion Az igazolt vásárláshoz kötött véleményezés figyelmeztető szövegét adja vissza.

{{ text.only_verified_customer_can_write_opinion }} Csak olyan vásárló írhat véleményt, aki megvásárolta a terméket az elmúlt [opinion_period]ban.

text.only_verified_registered_cust_can_write_opinion A belépéshez és igazolt vásárláshoz kötött véleményezés figyelmeztető szövegét adja vissza.

{{ text.only_verified_registered_cust_can_write_opinion }} Csak olyan regisztrált vásárló írhat véleményt, aki megvásárolta a terméket az elmúlt [opinion_period]ban.

text.name A név mező címkéjét adja vissza.

{{ text.name }} Név text.email A email mező címkéjét adja vissza.

{{ text.email }} E-mail text.message Az üzenet mező címkéjét adja vissza.

{{ text.message }} Üzenet text.rating Az értékelés mező címét adja vissza.

{{ text.rating }} Értékelés text.error_required A kötelezően kitöltendő mezőre felhívó szöveget adja vissza.

{{ text.error_required }} Kötelező kitölteni! text.error_privacy_policy A még nem elfogadott adatvédelmi tájékoztató felhívó szöveget adja vissza.

{{ text.error_privacy_policy }} Nem fogadta el az Adatkezelési tájékoztatót!

---

*Original source: [https://unas.hu/tudastar/design/termekvelemeny-oldaltartalom](https://unas.hu/tudastar/design/termekvelemeny-oldaltartalom)*
