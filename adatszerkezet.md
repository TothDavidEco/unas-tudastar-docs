# Adatszerkezet

> **Source:** https://unas.hu/tudastar/api/termek-velemenyek-adatszerkezet  
> **Crawled:** 2025-09-17T08:04:24.117Z

---

Adatszerkezet A termék vélemények kezeléséhez az ebben a fejezetben megtalálható adatszerkezetnek megfelelően kapod a getProductReview kérésre a választ, illetve ilyen formában kell beküldened a setProductReview kérést.

Az egyes mezőkhöz külön található leírás is, továbbá feltüntetjük azt is, hogy melyik adattag használható a getProductReview illetve setProductReview végpontokhoz a GET illetve SET jelölések mentén.

Action enum SET A műveletet leíró mező.

Használható értékek add Hozzáadás modify Módosítás delete Törlés Id integer GET SET A termék vélemény azonosítója.

Lang string GET SET A termék vélemény nyelve.

SET végpontnál, új vélemény létrehozása esetén kötelezően megadható elem, míg meglévő vélemény módosítása során csak azonosító adatként használható, nem módosítható.

Sku string GET SET A termék cikkszáma, melyhez a vélemény tartozik.

SET végpontnál, új vélemény létrehozása esetén kötelezően megadható elem, míg meglévő vélemény módosítása során nem módosítható.

Score int GET SET A termék vélemény értéke.

SET végpontnál, új vélemény létrehozása esetén kötelezően megadható elem, míg meglévő vélemény módosítása során nem módosítható.

Használható értékek 1 2 3 4 5 Name string GET SET A termék véleményt író neve.

SET végpontnál, új vélemény létrehozása esetén kötelezően megadható elem, míg meglévő vélemény módosítása során nem módosítható.

Email string GET SET A termék véleményt író email címe.

SET végpontnál, meglévő vélemény szerkesztése során nem módosítható.

Message string GET SET A termék vélemény szövege.

SET végpontnál, új vélemény létrehozása esetén kötelezően megadható elem, míg meglévő vélemény módosítása során nem módosítható.

Pros string GET SET A termék véleményhez tartozó, külön feltüntetett előnyök.

SET végpontnál, új vélemény létrehozása esetén megadható elem, míg meglévő vélemény módosítása során nem módosítható.

Cons string GET SET A termék véleményhez tartozó, külön feltüntetett hátrányok.

SET végpontnál, új vélemény létrehozása esetén megadható elem, míg meglévő vélemény módosítása során nem módosítható.

Images object GET A termék véleményhez tartozó képek elérési útvonala (URL).

Images.ImageUrl string GET A konkrét képhez tartozó elérési útvonal (URL).

Date string GET SET A termék vélemény rögzítésének ideje.

SET végpontnál, új vélemény létrehozása esetén kötelezően megadható elem, míg meglévő vélemény módosítása során nem módosítható.

Active string GET SET A termék vélemény állapota (megjelenik-e a vásárló felületen vagy sem).

Használható értékek yes no Confirmed string GET SET A termék vélemény jóváhagyott állapota.

Használható értékek yes no VerifiedCustomer string GET SET A termék véleményt igazolt vásárló írta-e vagy sem.

Használható értékek yes no Answer string GET SET A termék véleményre adott adminisztrátori válasz.

Respondent string GET SET A termék véleményre adott adminisztrátori választ író neve.

---

*Original source: [https://unas.hu/tudastar/api/termek-velemenyek-adatszerkezet](https://unas.hu/tudastar/api/termek-velemenyek-adatszerkezet)*
