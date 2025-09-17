# Raktárkészlet intervallumok

> **Source:** https://unas.hu/tudastar/admin/raktarkeszlet-intervallumok  
> **Crawled:** 2025-09-17T08:05:45.336Z

---

Raktárkészlet intervallumok A raktárkészlet intervallum funkció segítségével a különböző raktárkészlet szintekhez (intervallumokhoz) különböző szövegeket lehet megadni.

Így jelezhető, hogy adott termék például hamarosan elfogy vagy éppen nagyon sok van belőle.

Bizonyos mennyiség alatt megjeleníthető például "utolsó darabok" vagy "külső raktárról" felirat, nagyobb mennyiség esetén az "azonnal raktárról" üzenet.

Mindezek természetesen a webáruház különböző nyelvein is kezelhetőek.

Új intervallum hozzáadásához kattints a Hozzáad gombra, töltsd ki az intervallum kezdete és intervallum vége mezőket és add meg a kívánt szöveget, amit a vásárlónak szeretnél megjeleníteni.

Több raktár Ha több raktárat is kezelsz az áruházadban, akkor csak azok fognak beleszámítani a raktárkészlet intervallum számításba, amelyeknél bekapcsolásra került hogy fogyaszthatunk a raktárról.

Több nyelv esetén nyelvenként eltérő szöveget is megadhatsz.

Ha minden adatot megfelelően kitöltöttél, akkor nyugtázáshoz kattints a Ment gombra.

Cseremezők A megjelenő szöveg mezőben az alábbi cseremezők használhatóak: [me] vagy [unit] - Az adott terméknél beállított mennyiségi egység.

[stock_act] - A feltételnek megfelelő raktár készlete.

[stock] - Az összraktárkészlet Példa Ha szeretnéd jelezni, hogy hány darab érhető el azonnal és mennyi rendelhető, akkor használhatod ebben a formában: [stock_act][unit] azonnal, összesen [stock][unit] rendelhető.

A vásárló felületen mindig a termék készletének megfelelő szöveg jelenik meg.

Ha a termék készlete nem esik bele egyik megadott intervallumba sem, akkor mindig a raktárkészlet kijelzése alapbeállításnál választott opciónak megfelelően jelenik meg a készlet információ.

Design megjelenés A nincs raktáron és a rendelhető státuszokat nem befolyásolja a beállított intervallum szöveg, csak az olyan kinézetekben (pl.: Callisto), ahol ha nincs raktáron a termék, akkor is megjelenik a konkrét darabszám.

Irány a funkció

---

*Original source: [https://unas.hu/tudastar/admin/raktarkeszlet-intervallumok](https://unas.hu/tudastar/admin/raktarkeszlet-intervallumok)*
