# Jelszóemlékeztető box

> **Source:** https://unas.hu/tudastar/design/jelszoemlekezteto-box  
> **Crawled:** 2025-09-17T08:11:39.306Z

---

Jelszóemlékeztető box A jelszóemlékeztető box segítségével lehetséges egy teljesen különálló jelszó emlékeztető részt kialakítani az áruházban.

A sablonhoz tartozó fájl: box_remind_1.html remind_allow Csak akkor igaz a feltétel, ha az áruházban be van kapcsolva a felhasználókezelés.

Ennek módosítására a Beállítások / Alapbeállítások menüpont Megrendelés lapfülének Adatok megadása szekciójában lévő Vásárlás típusa beállítás alatt van lehetőséged.

{% if remind_allow %} .....

{% endif %} form_start A jelszóemlékeztető működéséhez szükséges űrlap nyitó tag-et adja vissza.

{{ form_start }} form_end A jelszóemlékeztető működéséhez szükséges űrlap lezáró tag-et adja vissza.

{{ form_end }} username_title A jelszóemlékeztető űrlap felhasználónév mezőjéhez használható szövegét adja vissza.

Ez a szöveg a bejelentkezési mód beállításától függ, amit a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Belépés szekciójában található Belépés típusa beállítással tudod módosítani.

{{ username_title }} E-mailF.név text.request_new_password A jelszóemlékeztető box címét adja vissza.

{{ text.request_new_password }} Új jelszó kérése text.request_password A jelszóemlékeztető űrlapot beküldő gomb feliratát adja vissza.

{{ text.request_password }} Jelszó kérés

---

*Original source: [https://unas.hu/tudastar/design/jelszoemlekezteto-box](https://unas.hu/tudastar/design/jelszoemlekezteto-box)*
