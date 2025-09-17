# Megrendelés visszaküldése oldaltartalom

> **Source:** https://unas.hu/tudastar/design/megrendeles-visszakuldese-oldaltartalom  
> **Crawled:** 2025-09-17T08:13:05.339Z

---

Megrendelés visszaküldése oldaltartalom A sablonhoz tartozó fájl: content_order_return_1.html custom_content_top_disp Csak akkor igaz a feltétel, ha a visszáru oldal feletti szerkeszthető tartalom nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Tartalom legördülő menünél a Visszáru oldal teteje opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_top_disp %} .....

{% endif %} custom_content_top A visszáru feletti szerkeszthető tartalmat adja vissza.

{{ custom_content_top }} custom_content_bottom_disp Csak akkor igaz a feltétel, ha a visszáru oldal alatti szerkeszthető tartalom nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Tartalom legördülő menünél a Visszáru oldal alja opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_bottom_disp %} .....

{% endif %} custom_content_bottom A visszáru oldal alatti szerkeszthető tartalmat adja vissza.

{{ custom_content_bottom }} form_start A visszaküldés funkció működéséhez szükséges form nyitó tag-et adja vissza illetve a működéshez szükséges hidden elemeket.

{{ form_start }} form_end A visszaküldés funkció működéséhez szükséges form lezáró tag-et adja vissza.

{{ form_end }} products A megrendelésben szereplő termékek tömbjét adja vissza.

Itt nem csak tényleges termékekre kell gondolni, termékként szerepelnek az ajándékok, kedvezmények, plusz szolgáltatások is.

Így előfordulhatnak olyan mezők, amelyek csak a valós termékeknél vannak értelmezve, azaz nem jelennek meg minden elemnél.

{% for product in products %} .....

{% endfor %} product.return_item_input_name Az adott termék visszáru funkcióhoz használt input elem name attribútum értékét adja vissza.

{{ product.return_item_input_name }} product.input_return_cause_id Az adott termékhez tartozó visszaküldés okának azonosítóját adja vissza.

{{ product.input_return_cause_id }} product.input_return_cause_value Az adott termékhez tartozó visszaküldés okának értékét adja vissza.

{{ product.input_return_cause_value }} product.data_sku Az adott termék cikkszámát adja vissza.

{{ product.data_sku }} product.checked Csak akkor igaz a feltétel, ha az adott termék visszaküldésre jelölt.

{% if product.checked %} .....

{% endif %} product.return_cause_options Az adott termék visszaküldéséhez tartozó okok tömbjét adja vissza.

Ez csak a select típusú visszaküldési ok megadásánál van értelmezve.

A select típusú visszaküldési okok lehetőséghez a Beállítások / Vásárlási folyamat / Megrendelés státuszok, típusok menüpont alatt létre kell hozni egy tétel státuszt, amelynél a Megrendelés típus legördülő menüben a Visszáru típust kell kiválasztani.

{% for option in product.return_cause_options %} .....

{% endfor %} option.value Az adott opció értékét adja vissza.

{{ option.value }} option.name Az adott opció nevét adja vissza.

{{ option.name }} option.selected Csak akkor igaz a feltétel, ha az adott opció van kiválasztva.

{% if option.selected %} .....

{% endif %} product.img_exists Csak akkor igaz a feltétel, ha van feltöltve kép a termékhez és a kép URL legenerálásra kerül a megadott back-end változók szerint.

Ezek a img_maxheight és img_maxwidth, amelyek nélkül a képet le sem generálja a rendszer.

{{ backvar(img_maxwidth,140) }} {{ backvar(img_maxheight,140) }} {% if product.img_exists %} .....

{% endif %} product.url Az adott termék részletek oldalára mutató link URL-t adja vissza.

Itt a kép mérete a változókban megadott maximális méretek szerint alakul.

{{ product.url }} product.type Az adott termék típusát adja vissza.

Ez abban az esetben lényeges, ha nem tényleges termékről van szó, ennek segítségével lehet közöttük különbséget tenni.

{{ product.type }} product.name Az adott termék nevét adja vissza.

{{ product.name }} product.sku Az adott termék cikkszámát adja vissza.

{{ product.sku }} product.num Az adott termék termék listabeli sorszámát adja vissza.

{{ product.num }} product.img_url Az adott termék képének forrás URL-t adja vissza.

{{ product.img_url }} product.img_alt Az adott termék képének alt attribútumát adja vissza.

{{ product.img_alt }} product.img_retina_exists Csak akkor igaz a feltétel, ha be van állítva a retina képarányhoz minimum és maximum érték a shop_config.img_retina_min és shop_config.img_retina_max design beállítások segítségével és a beállításokban megadott értékeknek megfelelően lehetőség van a termékhez retina kép legenerálására.

Ilyen esetben az alapértelmezett vagy a sablonban definiált képméret biztosítja az alapját a generált retina kép méretének.

{% if product.img_retina_exists %} .....

{% endif %} product.img_retina_url Az adott termékhez tartozó retina kép forrás URL-t adja vissza.

{{ product.img_retina_url }} product.img_retina_size Az adott termékhez tartozó retina kép méretének arányát adja vissza az alap képhez viszonyítva.

{{ product.img_retina_size }} product.plus_item Csak akkor igaz a feltétel, ha az adott termék nem egy valódi termék, hanem egy plusz szolgáltatás, ajándék, kupon vagy kedvezmény.

{% if product.plus_item %} .....

{% endif %} product.no_stock_disp Csak akkor igaz a feltétel, ha az adott termékből nincs elegendő a raktáron.

Ez a Rendelhető termékeknél fontos, hiszen ezen termékek akkor is vásárolhatóak, ha nincsenek raktáron.

{% if product.no_stock_disp %} .....

{% endif %} product.variant_[1|2|3]_disp Csak akkor igaz a feltétel, ha az adott terméknél az [1|2|3].

változat értéknél van adat.

{% if product.variant_1_disp %} .....

{% endif %} product.variant_[1|2|3]_title Az adott termék [1|2|3].

változat nevét adja vissza.

{{ product.variant_1_title }} product.variant_[1|2|3]_value Az adott termék [1|2|3].

változat értékét adja vissza.

{{ product.variant_1_value }} product.params_disp Csak akkor igaz a feltétel, ha az adott terméknek vannak olyan paraméterei, amelyek a megrendelési folyamatban engedélyezve vannak.

Ezt a Beállítások / Termék beállítások / Termék paraméterek menüpont alatt az adott paraméter Módosít gombjára kattintva az Itt is megjelenjen beállításnál a Vásárló számára (vásárló profil, megrendelési folyamat) érték bejelölésével lehet módosítani.

{% if product.params_disp %} .....

{% endif %} product.params Az adott termék kosár oldalon megjelenő paramétereinek a tömbjét adja vissza.

{% for param in product.params %} .....

{% endfor %} param.id Az adott paraméter azonosítóját adja vissza.

{{ param.id }} param.title Az adott paraméter nevét adja vissza.

{{ param.title }} param.value Az adott paraméter értékét adja vissza.

{{ param.value }} product.price_net Az adott termék nettó árát adja vissza.

{{ product.price_net }} product.price_gross Az adott termék bruttó árát adja vissza.

{{ product.price_gross }} product.qty Az adott termék mennyiségét adja vissza.

{{ product.qty }} product.unit Az adott termékhez tartozó mennyiségi egységet adja vissza.

{{ product.unit }} product.total_price Az adott termékhez tartozó teljes árat adja vissza.

Ez beállítástól függően nettó vagy bruttó érték is lehet.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Működés lapfül Kosár szekciójában a A kosárban az összesítésnél melyik ár jelenjen meg beállítással lehet módosítani.

{{ product.total_price }} product.total_price_net Az adott termékhez tartozó teljes nettó árat adja vissza.

{{ product.total_price_net }} product.total_price_gross Az adott termékhez tartozó teljes bruttó árat adja vissza.

{{ product.total_price_gross }} product.input_return_cause_disp Csak akkor igaz a feltétel, ha az adott termék visszaküldhető (pl.

nem szolgáltatás).

{% if product.input_return_cause_disp %} .....

{% endif %} price_net_disp Csak akkor igaz a feltétel, ha engedélyezve van a nettó ár megjelenítése megrendelés folyamat során.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Marketing lapfül További beállítások szekciójában lévő A vásárlási folyamatban a NETTÓ árak is megjelenjenek kapcsolóval lehet ki- és bekapcsolni.

{% if price_net_disp %} .....

{% endif %} return_cause_type A visszaküldési ok megadásának a típusát adja vissza.

Ez jelenleg csak az előre meghatározott opciók esetében van megkülönböztetve.

{{ return_cause_type }} options order_key A megrendelés azonosítóját adja vissza.

{{ order_key }} [payment|shipping]_method_disp Csak akkor igaz a feltétel, ha legalább egy visszáruhoz rendelt fizetési/szállítási mód van az áruházban.

{% if payment_method_disp %} .....

{% endif %} Fontos! A megrendelések visszaküldéséhez külön fizetési és szállítási módokat kell létrehozni és a megrendelés típusához beállítani.

A fizetési mód esetében a Beállítások / Fizetés, Szállítás, Logisztika / Fizetési módok menüpont alatt a kiválasztott fizetési módot szerkesztve a Megrendelés típus legördülő menüből a Visszáru értéket kell kiválasztani és elmenteni.

A szállítási mód esetében a Beállítások / Fizetés, Szállítás, Logisztika / Szállítási módok menüpont alatt a kiválasztott szállítási módot szerkesztve a Megrendelés típus legördülő menüből a Visszáru értéket kell kiválasztani és elmenteni.

[payment|shipping]_methods A kiválasztható fizetési/szállítási módok tömbjét adja vissza.

{% for method in payment_methods %} .....

{% endfor %} method.id Az adott fizetési/szállítási mód azonosítóját adja vissza.

{{ method.id }} method.name Az adott fizetési/szállítási mód nevét adja vissza.

{{ method.name }} method.details_disp Csak akkor igaz a feltétel, ha az adott fizetési/szállítási módnak van leírása.

{% if method.details_disp %} .....

{% endif %} method.details Az adott fizetési/szállítási mód leírását adja vissza.

{{ method.details }} method.input_value Az adott fizetési/szállítási módhoz tartozó rádiógomb value attribútumának az értékét adja vissza.

{{ method.input_value }} method.radio_checked Csak akkor igaz a feltétel, ha az adott fizetési/szállítási módhoz tartozó rádiógomb van kiválasztva.

{% if method.radio_checked %} .....

{% endif %} method.input_hidden_value Az adott fizetési módhoz tartozó rádiógomb hidden értékét adja vissza.

Ez csak a fizetési módok esetében van értelmezve.

{{ method.input_hidden_value }} customer_params A visszáruhoz kapcsolódó vásárlói paraméterek tömbjét adja vissza.

Ilyen paramétereket a Beállítások / Vásárlási folyamat / Vásárló paraméterek menüpont alatt tud létrehozni, a szerkesztésénél a Paraméter tartalma résznél mindenképp Visszáru kezdetű típust kell kiválasztani.

{% for param in customer_params %} .....

{% endfor %} param.id Az adott vásárlói paraméter azonosítóját adja vissza.

{{ param.id }} param.name Az adott vásárlói paraméter nevét adja vissza.

{{ param.name }} param.value Az adott vásárlói paraméter korábban megadott vagy kiválasztott értékét adja vissza, amennyiben hiba miatt nem sikerült beküldeni az űrlapot.

{{ param.value }} param.payment_type Az adott vásárlói paraméterhez kapcsolt fizetési mód típusát adja vissza.

Ez azért szükséges, mert az adott vásárlói paraméter esetében megadható, hogy milyen fizetési mód esetén legyen felhasználva.

Ezt a Beállítások / Vásárlási folyamat / Vásárló paraméterek menüpont alatt az a kívánt vásárlói paramétert szerkesztve a Paraméter tartalma résznél bármelyik visszárura vonatkozó beállítást kiválasztva a megjelenő Milyen fizetési módnál használható? legördülő menüben lehet beállítani.

{{ param.payment_type }} comment_value A korábban beírt megjegyzés értékét adja vissza, amennyiben hiba miatt nem sikerült beküldeni az űrlapot.

{{ comment_value }} back_url A vissza gombon lévő link URL-t adja vissza.

{{ back_url }} text.ordered_products A terméklista szekció feliratát adja vissza.

{{ text.ordered_products }} Megrendelt termékek text.product_name A megnevezés címke feliratát adja vissza.

{{ text.product_name }} Név text.price Az ár címke feliratát adja vissza.

{{ text.price }} Ár text.quantity A mennyiség címke feliratát adja vissza.

{{ text.quantity }} Mennyiség text.total_amount Az összesen címke feliratát adja vissza.

{{ text.total_amount }} Összesen text.plus_service A plusz szolgáltatás tétel feliratát adja vissza.

{{ text.plus_service }} Plusz szolgáltatás text.button_back A vissza gomb feliratát adja vissza.

{{ text.button_back }} Vissza text.note A megjegyzés mező címkéjének a feliratát adja vissza.

{{ text.note }} Megjegyzés text.payment_method A fizetési mód címke feliratát adja vissza.

{{ text.payment_method }} Fizetési mód text.net A nettó címke feliratát adja vissza.

{{ text.net }} Nettó text.gross A bruttó címke feliratát adja vissza.

{{ text.gross }} Bruttó text.shipping_method A szállítási mód címke feliratát adja vissza.

{{ text.shipping_method }} Szállítási mód text.coupon_code A kuponkód mező feliratát adja vissza.

{{ text.coupon_code }} Kuponkód text.product_return_cause A visszaküldés oka mező feliratát adja vissza.

{{ text.product_return_cause }} Visszaküldés oka text.more_customer_data A további vásárló adatok szekció feliratát adja vissza.

{{ text.more_customer_data }} További vásárló adatok text.button_order_return_start A visszaküldés gomb feliratát adja vissza.

{{ text.button_order_return_start }} Visszaküldés kezdeményezése

---

*Original source: [https://unas.hu/tudastar/design/megrendeles-visszakuldese-oldaltartalom](https://unas.hu/tudastar/design/megrendeles-visszakuldese-oldaltartalom)*
