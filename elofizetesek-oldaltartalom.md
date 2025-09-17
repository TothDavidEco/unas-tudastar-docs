# Előfizetések oldaltartalom

> **Source:** https://unas.hu/tudastar/design/elofizetesek-oldaltartalom  
> **Crawled:** 2025-09-17T08:12:34.480Z

---

Előfizetések oldaltartalom Az előfizetések oldalon láthatja a vásárló azon termékek listáját, amelyekre előfizetett.

Itt tudja őket áttekinteni és ha szükséges felmondani.

A Termék előfizetés VIP+ funkció, így külön előfizetéssel lehet használni.

A sablonhoz tartozó fájl: content_order_subscriptions_1.html tab_subscriptions_disp Csak akkor igaz a feltétel, ha a Termék előfizetés VIP+ funkcióra előfizettél és be van kapcsolva az előfizetés funkció.

{% if tab_subscriptions_disp %} .....

{% endif %} subscriptions_paging_disp Csak akkor igaz a feltétel, ha több megrendelés van, mint amennyi egy oldalon megjelenhet.

{% if subscriptions_paging_disp %} .....

{% endif %} subscriptions_paging_content Az előfizetésekhez tartozó lapozás részt adja vissza, amelynek külön sablonja van.

{{ subscriptions_paging_content }} subscriptions_disp Csak akkor igaz a feltétel, ha legalább egy termékre előfizetett a vásárló.

{% if subscriptions_disp %} .....

{% endif %} subscriptions A termék előfizetések tömbjét adja vissza.

{% for subscription in subscriptions %} .....

{% endfor %} subscription.id Az adott előfizetés azonosítóját előadja vissza.

{{ subscription.id }} subscription.product_name Az adott előfizetéshez tartozó termék nevét adja vissza.

{{ subscription.product_name }} subscription.qty Az adott előfizetésben szereplő termék mennyiséget adja vissza.

{{ subscription.qty }} subscription.product_unit Az adott előfizetésben szereplő termék mennyiségi egységét adja vissza.

{{ subscription.product_unit }} subscription.price_gross Az adott előfizetésben szereplő termék bruttó árát adja vissza.

{{ subscription.price_gross }} subscription.period Az adott előfizetés ciklusának hosszát adja vissza napokban.

{{ subscription.period }} subscription.date Az adott előfizetés kezdetének dátumát adja vissza.

{{ subscription.date }} subscription.expiration Az adott előfizetés következő esedékességének a dátumát adja vissza.

{{ subscription.expiration }} subscription.shipping_method Az adott előfizetéshez tartozó szállítási mód nevét adja vissza.

{{ subscription.shipping_method }} subscription.payment_method Az adott előfizetéshez tartozó fizetési mód nevét adja vissza.

{{ subscription.payment_method }} text.subscriptions Az előfizetések cím feliratát adja vissza.

{{ text.subscriptions }} Előfizetések text.product_name A név oszlop feliratát adja vissza.

{{ text.product_name }} Név text.qty_short A mennyiség felirat rövidített szövegét adja vissza.

{{ text.qty_short }} Menny.

text.price Az ár címke feliratát adja vissza.

{{ text.price }} Ár text.subscription_period A ciklus címke feliratát adja vissza.

{{ text.subscription_period }} Ciklus text.subscription_start Az előfizetés kezdete feliratot adja vissza.

{{ text.subscription_start }} Előfizetés kezdete text.subscription_due A következő esedékesség címke feliratát adja vissza.

{{ text.subscription_due }} Következő esedékesség text.shipping_method A szálíltási mód címke feliratát adja vissza.

{{ text.shipping_method }} Szállítási mód text.payment_method A fizetési mód címke feliratát adja vissza.

{{ text.payment_method }} Fizetési mód text.button_subscription_delete Az előfizetés felmondása gomb feliratát adja vissza.

{{ text.button_subscription_delete }} Felmondás text.no_subscriptions A nincs egy előfizetés sem feliratot adja vissza.

{{ text.no_subscriptions }} Nincs egy előfizetés sem!

---

*Original source: [https://unas.hu/tudastar/design/elofizetesek-oldaltartalom](https://unas.hu/tudastar/design/elofizetesek-oldaltartalom)*
