# Példák

> **Source:** https://unas.hu/tudastar/api/termek-velemenyek-peldak  
> **Crawled:** 2025-09-17T08:04:26.394Z

---

Példák Termék vélemény lekérése azonosító alapján Az alábbi getProductReview kérésben a 689247 azonosítójú véleményt kérdezzük le.

Kérés <?xml version="1.0" encoding="UTF-8" ?> <Params> <Id>689247</Id> </Params> Válasz <?xml version="1.0" encoding="UTF-8" ?> <ProductReviews> <ProductReview> <Id>689247</Id> <Lang>hu</Lang> <Sku>ABC123</Sku> <Score>4</Score> <Name><![CDATA[Kiss Géza]]></Name> <Email>unas@unas.hu</Email> <Message><![CDATA[Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.

Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.

Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.

Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.]]></Message> <Pros><![CDATA[Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.

Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.

Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.

Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.]]></Pros> <Cons><![CDATA[Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.

Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.

Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.

Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.]]></Cons> <Images> <ImageUrl><![CDATA[https://shop.unas.hu/pic/review_image1.jpg]]></ImageUrl> <ImageUrl><![CDATA[https://shop.unas.hu/pic/review_image2.jpg]]></ImageUrl> <ImageUrl><![CDATA[https://shop.unas.hu/pic/review_image3.jpg]]></ImageUrl> </Images> <Date>2025.06.01 12:00:00</Date> <Active>yes</Active> <Confirmed>no</Confirmed> <VerifiedCustomer>yes</VerifiedCustomer> <Answer><![CDATA[Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.

Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.

Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.

Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.]]></Answer> <Respondent><![CDATA[Adminisztrátor]]></Respondent> </ProductReview> </ProductReviews> Termék vélemény létrehozása Az alábbi setProductReview kérésben egy termék véleményt hozunk létre.

Kérés <?xml version="1.0" encoding="UTF-8" ?> <ProductReviews> <ProductReview> <Action>add</Action> <Lang>hu</Lang> <Sku>ABC123</Sku> <Score>5</Score> <Name><![CDATA[Nagy Béláné]]></Name> <Email>unas@unas.hu</Email> <Message><![CDATA[Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.

Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.

Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.

Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.]]></Message> <Date>2025.06.10 20:00:00</Date> <Active>yes</Active> <Confirmed>no</Confirmed> <VerifiedCustomer>yes</VerifiedCustomer> </ProductReview> </ProductReviews> Válasz <?xml version="1.0" encoding="UTF-8" ?> <ProductReviews> <ProductReview> <Action>add</Action> <Id>689248</Id> <Status>ok</Status> </ProductReview> </ProductReviews> Termék vélemény törlése Az alábbi setProductReview kérésben egy termék vélemény kerül törlésre.

Kérés <?xml version="1.0" encoding="UTF-8" ?> <ProductReviews> <ProductReview> <Id>689249</Id> <Action>delete</Action> </ProductReview> </ProductReviews> Válasz <?xml version="1.0" encoding="UTF-8" ?> <ProductReviews> <ProductReview> <Action>delete</Action> <Id>689249</Id> <Status>ok</Status> </ProductReview> </ProductReviews>

---

*Original source: [https://unas.hu/tudastar/api/termek-velemenyek-peldak](https://unas.hu/tudastar/api/termek-velemenyek-peldak)*
