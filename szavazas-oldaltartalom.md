# Szavazás oldaltartalom

> **Source:** https://unas.hu/tudastar/design/szavazas-oldaltartalom  
> **Crawled:** 2025-09-17T08:13:31.171Z

---

Szavazás oldaltartalom A szavazás oldalon tekinthető meg az összes eddigi szavazás, ami korábban létrehozásra került az áruházban.

A sablonhoz tartozó fájl: content_vote_1.html votes A szavazások tömbjét adja vissza.

{% for vote in votes %} .....

{% endfor %} vote.id Az adott szavazás azonosítóját adja vissza.

{{ vote.id }} vote.title Az adott szavazás címét adja vissza.

{{ vote.title }} vote.count Az adott szavazásra leadott szavazatok számát adja vissza.

{{ vote.count }} vote.already_voted Csak akkor igaz a feltétel, ha a kérdéses szavazásra már adott le szavazatot a látogató.

{% if vote.already_voted %} .....

{% endif %} vote.form_start Az adott szavazás leadásához szükséges form elem nyitó tag-et adja vissza.

{{ vote.form_start }} vote.form_end Az adott szavazás leadásához szükséges form elem lezáró tag-et adja vissza.

{{ vote.form_end }} vote.can_vote Csak akkor igaz a feltétel, ha az adott szavazás még nyitott és a látogató nem adott le rá szavazatot.

{% if vote.can_vote %} .....

{% endif %} vote.limit_disp Csak akkor igaz a feltétel, ha legalább egy szavazat érkezett a szavazásra.

{% if vote.limit_disp %} .....

{% endif %} vote.vote_options Az adott szavazás választási lehetőségeinek a tömbjét adja vissza.

{% for vote_option in vote.vote_options %} .....

{% endfor %} vote_option.value Az adott választási lehetőség értékét adja vissza.

{{ vote_option.value }} option.percent Az adott választási lehetőség eddig leadott szavazatok alapján számolt százalékos értékét adja vissza.

{{ vote_option.percent }} vote_option.width Az adott választási lehetőség eddigi leadott szavazatok alapján számolt százalékos értékhez tartozó szélesség értékét adja vissza.

Például 50% esetén 0.50 ez az érték.

{{ vote_option.width }} vote_option.count Az adott választási lehetőségre eddig leadott szavazatok számát adja vissza.

{{ vote_option.count }} vote_option.num Az adott választási lehetőség sorszámát adja vissza.

{{ vote_option.num }} text.button_vote A szavazás beküldésére szolgáló gomb feliratát adja vissza.

{{ text.button_vote }} Szavaz text.already_voted A már szavazott információ szövegezését adja vissza.

{{ text.already_voted }} Ebben a témában Ön már leadta szavazatát! text.accept_privacy_policy Az adatvédelmi tájékoztató elfogadásánál megjelenő feliratot adja vissza.

{{ text.accept_privacy_policy }} Hozzájárulok az adataim kezeléséhez és elfogadom az Adatkezelési tájékoztatót.

text.pcs A darabszám címkéjét adja vissza.

{{ text.pcs }} db text.vote_count A leadott szavazatok feliratot adja vissza.

{{ text.vote_count }} Leadott szavazatok száma

---

*Original source: [https://unas.hu/tudastar/design/szavazas-oldaltartalom](https://unas.hu/tudastar/design/szavazas-oldaltartalom)*
