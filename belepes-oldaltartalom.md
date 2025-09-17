# Belépés oldaltartalom

> **Source:** https://unas.hu/tudastar/design/belepes-oldaltartalom  
> **Crawled:** 2025-09-17T08:12:27.486Z

---

Belépés oldaltartalom A belépés oldal egy összetett funkciót képvisel, amelyhez több sablon is tartozik, ezek megjelenését beállításokkal lehet vezérelni az adminisztrációs felületen.

Ilyen módon van lehetőség háromféle beléptetésre az áruházba.

A sablonhoz tartozó fájl: content_login_1.html Alapesetben a normál beléptető oldalt használja az áruház.

Ezt a módot a Beállítások / Alapbeállítások menüpont Vásárló lapfül Belépés szekciójában van lehetőséged bekapcsolni a Belépés típusa beállítás Külön oldalon lehessen belépni opciójával.

custom_content_top_disp Csak akkor igaz a feltétel, ha a belépés oldal feletti szerkeszthető tartalom nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Válasszon tartalmat legördülő menünél a Belépés oldal teteje opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_top_disp %} .....

{% endif %} custom_content_top A belépés oldal teteje szerkeszthető tartalmat adja vissza.

{{ custom_content_top }} custom_content_bottom_disp Csak akkor igaz a feltétel, ha a belépés oldal alatti szerkeszthető tartalom nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Válasszon tartalmat legördülő menünél a Belépés oldal alja opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_bottom_disp %} .....

{% endif %} custom_content_bottom A belépés oldal alja szerkeszthető tartalmat adja vissza.

{{ custom_content_bottom }} form_start A belépéshez szükséges form nyitó tag-et adja vissza.

{{ form_start }} form_end A belépéshez szükséges form lezáró tag-et adja vissza.

{{ form_end }} facebook_disp Csak akkor igaz a feltétel, ha be van kapcsolva az áruházban a Facebook bejelentkezési mód, amit a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Belépés szekciója alatt lévő Facebook Login használata a belépéshez beállítással tudsz módosítani.

{% if facebook_disp %} .....

{% endif %} facebook_url A Facebook bejelentkezéshez szükséges iframe forrás URL-t adja vissza.

{{ facebook_url }} google_disp Csak akkor igaz a feltétel, ha be van kapcsolva az áruházban a Google bejelentkezési mód, amit a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Belépés szekciója alatt lévő Google Login használata a belépéshez beállítással tudsz módosítani.

{% if google_disp %} .....

{% endif %} google_url A Google bejelentkezéshez szükséges iframe forrás URL-t adja vissza.

{{ google_url }} reg_url A regisztráció oldalára mutató link URL-t adja vissza.

{{ reg_url }} noreg_disp Csak akkor igaz a feltétel, ha az áruházban engedélyezve van a regisztráció nélküli vásárlás.

A funkció módosítható a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Adatok megadása szekcióban található Vásárlás típusa beállítással.

A jelen feltétel akkor igaz, amennyiben a A vásárló döntheti el, hogy regisztrál, vagy regisztráció nélkül rendel érték van kiválasztva.

{% if noreg_disp %} .....

{% endif %} noreg_url A regisztráció nélküli vásárlás folyamatára mutató link URL-t adja vissza.

{{ noreg_url }} username_title A bejelentkező űrlap felhasználónév mezőjéhez használható szöveget adja vissza.

Ez a szöveg a bejelentkezési mód beállításától függ, amit a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Belépés szekciójában található Belépés típusa beállítással lehet módosítani.

{{ username_title }} E-mailF.név text.is_returning_customer A már regisztrált felhasználó bejelentkező űrlaphoz tartozó feliratot adja vissza.

{{ text.is_returning_customer }} Visszatérő vásárló? text.password A jelszó mező feliratát adja vissza.

{{ text.password }} Jelszó text.forgot_my_password Az elfelejtett jelszó funkció feliratát adja vissza.

{{ text.forgot_my_password }} Elfelejtettem a jelszavamat text.button_login A belépés gomb feliratát adja vissza.

{{ text.button_login }} Belép text.is_new_customer Az új vásárlóhoz tartozó szekció feliratát adja vissza.

{{ text.is_new_customer }} Új vásárló? text.registration_advantages A regisztrációra ösztönző tartalom feliratát adja vissza.

{{ text.registration_advantages }} Regisztráció előnyei text.registration_promo_text_1 A regisztrációs előnyök első pontját adja vissza.

{{ text.registration_promo_text_1 }} Visszatérve gyorsabban tud vásárolni text.registration_promo_text_2 A regisztrációs előnyök második pontját adja vissza.

{{ text.registration_promo_text_2 }} Nyomonkövetheti a rendelését text.registration_promo_text_3 A regisztrációs előnyök harmadik pontját adja vissza.

{{ text.registration_promo_text_3 }} Hírlevelet is igényelhet text.registration A regisztráció menüpont címét adja vissza.

{{ text.registration }} Regisztráció text.button_continue_without_registration A regisztráció nélküli vásárlás gomb feliratát adja vissza.

{{ text.button_continue_without_registration }} Regisztráció nélkül vásárolok text.shopping_without_registration_title A regisztráció nélküli vásárlás szekció címét adja vissza.

{{ text.shopping_without_registration_title }} Vásárlás regisztráció nélkül text.shopping_without_registration_title_sub A regisztráció nélküli vásárlás szekció alcímét adja vissza.

{{ text.shopping_without_registration_title_sub }} Ha nem kíván regisztrálni, válassza ezt az opciót!

---

*Original source: [https://unas.hu/tudastar/design/belepes-oldaltartalom](https://unas.hu/tudastar/design/belepes-oldaltartalom)*
