# Plusz oldaltartalom

> **Source:** https://unas.hu/tudastar/design/plusz-oldaltartalom  
> **Crawled:** 2025-09-17T08:13:15.721Z

---

Plusz oldaltartalom A plusz oldal tulajdonképpen a saját kezűleg, manuálisan létrehozott oldalak sablonja, amelyhez különböző tartalmi elemeket lehet készíteni és hozzáadni.

Ilyen plusz menüt a Tartalom / Plusz menük, Oldalak menüpont alatt van lehetőséged létrehozni.

A sablonhoz tartozó fájl: content_page_1.html Fontos! A létrehozott plusz menü csak abban az esetben használja ezt a sablont, ha az adott plusz menü módosításánál a Milyen típusú oldal legyen beállításnál a Belső normál oldal vagy a Landoló oldal opció van kiválasztva.

scroll_script_disp Csak akkor igaz a feltétel, ha valamelyik űrlap beküldésekor probléma volt és a sikertelen poszt után vissza kell görgetni az adott űrlaphoz az oldalon belül.

{% if scroll_script_disp %} .....

{% endif %} scroll_script_selector A visszagörgető szkripthez szükséges szelektort adja vissza, ami megadja, hogy pontosan hova kell görgetni az oldalon.

{{ scroll_script_selector }} id Az aktuális plusz oldal azonosítóját adja vissza.

{{ id }} main_id Az aktuális oldal főmenüjének az azonosítóját adja vissza.

{{ main_id }} subpages_disp Csak akkor igaz a feltétel, ha az adott plusz oldalnak vannak aloldalai.

{% if subpages_disp %} .....

{% endif %} content_exists Csak akkor igaz a feltétel, ha legalább egy tartalmi elem van az aktuális plusz oldalon.

{% if content_exists %} .....

{% endif %} tags_disp Csak akkor igaz a feltétel, ha az adott oldalon lévő tartalmi elemek valamelyikéhez van hozzárendelve címke, ami alapján a címke szűrő tud működni.

{% if tags_disp %} .....

{% endif %} Fontos! A címke szűrő funkció csak VIP csomagban érhető el! tags Az adott plusz oldalon lévő címkék tömbjét adja vissza.

Itt az oldalhoz hozzáadott tartalmi elemek címkéinek összességére kell gondolni.

{% for tag in tags %} .....

{% endfor %} tag.id Az adott címke azonosítóját adja vissza.

{{ tag.id }} tag.name Az adott címke nevét adja vissza.

{{ tag.name }} tag_include_type Az adott címke szűrő típusát adja vissza.

Ezt a címke szűrőt behívó sablonban kell megadni a TWIG változóba.

{{ tag_include_type }} async_load Csak akkor igaz a feltétel, ha az oldal betöltése aszinkron módon történik, azaz egy AJAX betöltés eredménye.

Ez a címke szűrő miatt fontos, mert ott a szűrések esetén újratöltenek a tartalmak AJAX-osan, ez a több oldalnyi tartalmi elem miatt fontos.

{% if async_load %} .....

{% endif %} subpages Az aktuális plusz menü aloldalainak a tömbjét adja vissza.

{% for subpage in subpages %} .....

{% endfor %} subpage.url Az adott aloldalhoz tartozó link URL-t adja vissza.

{{ subpage.url }} subpage.target Az adott aloldalhoz tartozó link target attribútum értékét adja vissza.

{{ subpage.target }} subpage.title Az adott aloldalhoz tartozó link title attribútum értékét adja vissza.

{{ subpage.title }} subpage.og_img_disp Csak akkor igaz a feltétel, ha az adott aloldalhoz meg van adva OG image.

{% if subpage.og_img_disp %} .....

{% endif %} subpage.og_img_url Az adott aloldalhoz tartozó OG image forrás URL-t adja vissza.

{{ subpage.og_img_url }} paging_disp Csak akkor igaz a feltétel, ha több tartalmi elem van, mint amennyi egy oldalon megjelenhet.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Működés lapfül További beállítások szekciójában az Egy plusz oldalon maximum hány tartalmi elem jelenjen meg lapozás nélkül beállításhoz tartozó legördülő menüben lehet megadni.

{% if paging_disp %} .....

{% endif %} paging_content A lapozás részt adja vissza, amelynek külön sablonja van.

{{ paging_content }} page_actual_num Az aktuális oldal sorszámát adja vissza.

{{ page_actual_num }} page_contents Az aktuális plusz menü tartalmi elemeinek a tömbjét adja vissza.

{% for page_content in page_contents %} .....

{% endfor %} page_content.disp Csak akkor igaz a feltétel, ha az adott tartalmi elem publikálva van, azaz megjelenhet.

Ezt a Tartalom / Tartalmi elem kezelés menüpont alatt az adott tartalmi elem módosítás gombjára kattintva a Publikálva beállítással lehet módosítani.

{% if page_content.disp %} .....

{% endif %} page_content.type Az adott tartalmi elem típusát adja vissza.

{{ page_content.type }} normal | blog | form | gallery | product page_content.id Az adott tartalmi elem azonosítóját adja vissza.

{{ page_content.id }} text.button_back A vissza gomb feliratát adja vissza.

{{ text.button_back }} Vissza Fontos! A következő mezők a Normál típusú tartalmi elemek esetén értelmezhetőek.

page_content.normal_title Az adott tartalmi elem címét adja vissza.

{{ page_content.normal_title }} page_content.normal_content Az adott tartalmi elem tartalmát adja vissza.

{{ page_content.normal_content }} Fontos! A következő mezők a Blog típusú tartalmi elemek esetén értelmezhetőek.

og_image_disp Csak akkor igaz a feltétel, ha az adott tartalmi elemnél van beállítva OG image.

{% if og_image_disp %} .....

{% endif %} og_img_url Az adott tartalmi elemnél beállított OG image forrás URL-t adja vissza.

{{ og_img_url }} page_content.blog_details_disp Csak akkor igaz a feltétel, ha az adott blog típusú tartalmi elem részleteinek oldala az aktív.

{% if page_content.blog_details_disp %} .....

{% endif %} page_content.blog_details_link_disp Csak akkor igaz a feltétel, ha az adott blog tartalmi elem részleteire mutató link megjelenik, azaz ha a látogató nem egy konkrét blog tartalmi elem részleteinek az oldalán áll.

{% if page_content.blog_details_link_disp %} .....

{% endif %} page_content.blog_details_url Az adott blog tartalmi elem saját részleteire mutató link URL-t adja vissza.

{{ page_content.blog_details_url }} page_content.blog_title Az adott blog típusú tartalmi elem címét adja vissza.

{{ page_content.blog_title }} page_content.blog_date Az adott blog típusú tartalmi elemhez tartozó publikálási dátumot adja vissza.

{{ page_content.blog_date }} page_content.blog_time Az adott blog típusú tartalmi elemhez tartozó publikálási időpontot adja vissza.

{{ page_content.blog_time }} blog_month Az adott blog típusú tartalmi elemhez tartozó publikálási dátum hónap sorszámát adja vissza.

{{ blog_month }} blog_day Az adott blog típusú tartalmi elemhez tartozó publikálási dátum nap szám értékét adja vissza.

{{ blog_day }} blog_details Az adott blog típusú tartalmi elemhez tartozó cikk mező tartalmát adja vissza.

{{ blog_details }} page_content.blog_author_disp Csak akkor igaz a feltétel, ha az adott blog típusú tartalmi elemnél van megadva szerző.

{% if page_content.blog_author_disp %} .....

{% endif %} page_content.blog_author_name Az adott blog típusú tartalmi elemnél megadott szerző nevét adja vissza.

{{ page_content.blog_author_name }} page_content.blog_author_img_disp Csak akkor igaz a feltétel, ha az adott blog típusú tartalmi elemnél megadott szerzőhöz van feltöltött kép.

{% if page_content.blog_author_img_disp %} .....

{% endif %} page_content.blog_author_img_url Az adott blog típusú tartalmi elemnél beállított szerző képének a forrás URL-ét adja vissza.

{{ page_content.blog_author_img_url }} page_content.blog_intro_img_disp Csak akkor igaz a feltétel, ha az adott blog típusú tartalmi elemnél van beállítva bevezető kép.

{% if page_content.blog_intro_img_disp %} .....

{% endif %} page_content.blog_intro_img_url Az adott blog típusú tartalmi elemnél beállított bevezető kép forrás URL-t adja vissza.

{{ page_content.blog_intro_img_url }} page_content.blog_intro Az adott blog típusú tartalmi elemnél megadott cikk bevezetése mező tartalmát adja vissza.

{{ page_content.blog_intro }} page_content.back_url Az adott blog típusú tartalmi elemről az őt tartalmazó plusz menü oldalára mutató link URL-t adja vissza.

{{ page_content.back_url }} page_content.facebook_comments_disp Csak akkor igaz a feltétel, ha az adott blog típusú tartalmi elemnél be van kapcsolva a Facebook komment lehetőség.

Ezt a Tartalom / Tartalmi elem kezelés menüpont alatt az adott blog típusú tartalmi elem Módosítás gombjára kattintva a megjelenő adatlapon a Komment lehetőség beállítással van lehetőség ki- és bekapcsolni.

{% if page_content.facebook_comments_disp %} .....

{% endif %} page_content.facebook_comments Az adott blog típusú tartalmi elem Facebook kommentelés szkriptet és tartalmat adja vissza.

{{ page_content.facebook_comments }} Fontos! A következő mezők a Képgaléria típusú tartalmi elemek esetén van értelmezve.

page_content.gallery_type Az adott galéria típusú tartalmi elem altípusát adja vissza.

{{ page_content.gallery_type }} 1 | 2 page_content.gallery_images Az adott galéria típusú tartalmi elem képeinek tömbjét adja vissza.

{% for gallery_image in page_content.gallery_images %} .....

{% endfor %} gallery_image.url Az adott galériakép forrás URL-t adja vissza.

A kép mérete alapértelmezetten 100x100-as, de a gallery_img_maxwidth és gallery_img_maxheight back-end változókkal ez felüldefiniálható.

{{ backvar(gallery_img_maxwidth,150) }} {{ backvar(gallery_img_maxheight,150) }} .....

{{ gallery_image.url }} gallery_image.alt Az adott galériakép alt attribútum értékét adja vissza.

{{ gallery_image.alt }} gallery_image.text Az adott galériaképhez tartozó szöveget adja vissza.

{{ gallery_image.text }} gallery_image.width Az adott galériaképhez tartozó szélesség értékét adja vissza pixelben.

{{ gallery_image.width }} gallery_image.height Az adott galériaképhez tartozó magasság értékét adja vissza pixelben.

{{ gallery_image.height }} Fontos! A következő mezők az Űrlap típusú tartalmi elemek esetén értelmezhetőek.

page_content.form_disp Csak akkor igaz a feltétel, ha az adott űrlap típusú tartalmi elemhez legalább egy űrlap elem hozzá van adva.

{% if page_content.form_disp %} .....

{% endif %} page_content.form_start Az adott űrlap típusú tartalmi elem működéséhez form elem nyitó tag-et adja vissza.

{{ page_content.form_start }} page_content.form_end Az adott űrlap típusú tartalmi elem működéséhez form elem lezáró tag-et adja vissza.

{{ page_content.form_end }} page_content.form_elements Az adott űrlap típusú tartalmi elem űrlap elemeinek a tömbjét adja vissza.

{% for form_element in page_content.form_elements %} .....

{% endfor %} form_element.type Az adott űrlap elem típusát adja vissza.

{{ form_element.type }} form_element.fault_disp Csak akkor igaz a feltétel, ha az adott űrlap elemnél probléma volt beküldéskor.

{% if form_element.fault_disp %} .....

{% endif %} form_element.label Az adott űrlap elem feliratát adja vissza.

{{ form_element.label }} form_element.name Az adott űrlap elem név attribútum értékét adja vissza.

{{ form_element.name }} form_element.value Az adott űrlap elem value attribútum értékét adja vissza.

Csak szöveg beviteli mező, email cím, többsoros beviteli mező és fájl feltöltés típusú űrlap elem esetén van értelmezve.

{{ form_element.value }} form_element.error_text Az adott űrlap elemmel kapcsolatos probléma szövegét adja vissza.

{{ form_element.error_text }} form_element.radio_options Az adott rádiógombok típusú űrlap elem opcióinak a tömbjét adja vissza.

{% for option in form_element.radio_options %} .....

{% endfor %} form_element.checkbox_options Az adott jelölőnégyzet típusú űrlap elem opcióinak a tömbjét adja vissza.

{% for option in form_element.checkbox_options %} .....

{% endfor %} form_element.select_options Az adott legördülő menü típusú űrlap elem opcióinak a tömbjét adja vissza.

{% for option in form_element.select_options %} .....

{% endfor %} option.name Az adott opció name attribútumának értékét adja vissza.

Csak rádiógombok és jelölőnégyzet típusú űrlap elem esetén van értelmezve.

{{ option.name }} option.value Az adott opció value attribútumának értékét adja vissza.

{{ option.value }} option.text Az adott opcióhoz tartozó címkét adja vissza.

{{ option.text }} option.checked Csak akkor igaz a feltétel, ha az adott opció van bejelölve.

Csak rádiógombok és jelölőnégyzet típusú űrlap elem esetén van értelmezve.

{% if option.checked %} .....

{% endif %} option.selected Csak akkor igaz a feltétel, ha az adott opció van bejelölve.

Csak legördülő menü típusú űrlap elem esetén van értelmezve.

{% if option.selected %} .....

{% endif %} page_content.recaptcha_disp Csak akkor igaz a feltétel, ha az adott űrlap típusú tartalmi elemnél bekapcsolt a reCaptcha ellenőrzés.

Ezt a Tartalom / Tartalmi elem kezelés menüpont alatt az adott űrlap típusú tartalmi elem Szerkesztés gombjára kattintva a megjelenő adatlapon a"reCaptcha" ellenőrzés kapcsolóval van lehetőséged ki- és bekapcsolni.

{% if page_content.recaptcha_disp %} .....

{% endif %} page_content.recaptcha_script A reCaptcha működéséhez szükséges szkriptet adja vissza.

{{ recaptcha_script }} page_content.recaptcha_attributes A reCaptcha működéséhez szükséges gomb attribútumait adja vissza.

{{ recaptcha_attributes }} Fontos! A következő mezők a Termékajánló típusú tartalmi elemek esetén értelmezettek.

page_content.product_content Az ajánló típusú tartalmi elemben szereplő termékek listáját adja vissza.

A termék lista a Beágyazott elemek > Termék lista ajánló sablon alapján jelenik meg.

{{ page_content.product_list }} text.delete_filter A szűrés törlése gomb feliratát adja vissza.

{{ text.delete_filter }} Szűrés törlése text.button_send Az űrlap beküldésére szolgáló gomb feliratát adja vissza.

{{ text.button_send }} Küldés text.button_details Az részletek gomb feliratát adja vissza.

{{ text.button_details }} Részletek text.blog.more A további cikkek gomb feliratát adja vissza.

{{ text.blog.more }} További cikkek

---

*Original source: [https://unas.hu/tudastar/design/plusz-oldaltartalom](https://unas.hu/tudastar/design/plusz-oldaltartalom)*
