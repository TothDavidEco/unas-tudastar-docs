# UNAS API Documentation

> **Comprehensive API documentation for UNAS e-commerce platform**

This repository contains the complete UNAS API documentation crawled and organized from the official Hungarian documentation at https://unas.hu/tudastar/api.

## 📋 Overview

The UNAS API enables simple, bi-directional integration of UNAS webshops with external systems including:
- 💳 Billing systems
- 📦 Inventory management
- 📧 Marketing tools  
- 📊 Analytics platforms

## 🔧 Key Technical Details

- **Protocol**: HTTP-based web services
- **Format**: XML for all requests and responses  
- **Authentication**: API key or username-based
- **Base URL**: `https://api.unas.eu/shop/`
- **Method**: All endpoints use POST
- **Security**: TLS 1.2 and TLS 1.3 supported
- **Availability**: PREMIUM and VIP subscription packages only

## 📚 Documentation Sections

1. [Tudástár](tudastar.md) - *https://unas.hu/tudastar*
2. [API dokumentáció](api-dokumentacio.md) - *https://unas.hu/tudastar/api*
3. [Webáruház segédlet](webaruhaz-segedlet.md) - *https://unas.hu/tudastar/admin*
4. [Kinézet dokumentáció](kinezet-dokumentacio.md) - *https://unas.hu/tudastar/design*
5. [Megrendelés menete](megrendeles-menete.md) - *https://unas.hu/tudastar/rendeles*
6. [Ügyfélfiók leírás](ugyfelfiok-leiras.md) - *https://unas.hu/tudastar/ugyfelfiok*
7. [Webtárhely dokumentáció](webtarhely-dokumentacio.md) - *https://unas.hu/tudastar/hosting*
8. [Integráció fejlesztés](integracio-fejlesztes.md) - *https://unas.hu/tudastar/integracio*
9. [Azonosítás](azonositas.md) - *https://unas.hu/tudastar/api/azonositas*
10. [Login kérés](login-keres.md) - *https://unas.hu/tudastar/api/azonositas-login-keres*
11. [Login válasz](login-valasz.md) - *https://unas.hu/tudastar/api/azonositas-login-valasz*
12. [Példák](peldak.md) - *https://unas.hu/tudastar/api/azonositas-peldak*
13. [Limitációk](limitaciok.md) - *https://unas.hu/tudastar/api/limitaciok*
14. [Megrendelések](megrendelesek.md) - *https://unas.hu/tudastar/api/megrendelesek*
15. [getOrder kérés](getorder-keres.md) - *https://unas.hu/tudastar/api/megrendelesek-getOrder-keres*
16. [getOrder válasz](getorder-valasz.md) - *https://unas.hu/tudastar/api/megrendelesek-getOrder-valasz*
17. [setOrder kérés](setorder-keres.md) - *https://unas.hu/tudastar/api/megrendelesek-setOrder-keres*
18. [setOrder válasz](setorder-valasz.md) - *https://unas.hu/tudastar/api/megrendelesek-setOrder-valasz*
19. [Adatszerkezet](adatszerkezet.md) - *https://unas.hu/tudastar/api/megrendelesek-adatszerkezet*
20. [Példák](peldak.md) - *https://unas.hu/tudastar/api/megrendelesek-peldak*
21. [Raktárkészlet](raktarkeszlet.md) - *https://unas.hu/tudastar/api/raktarkeszlet*
22. [getStock kérés](getstock-keres.md) - *https://unas.hu/tudastar/api/raktarkeszlet-getStock-keres*
23. [getStock válasz](getstock-valasz.md) - *https://unas.hu/tudastar/api/raktarkeszlet-getStock-valasz*
24. [setStock kérés](setstock-keres.md) - *https://unas.hu/tudastar/api/raktarkeszlet-setStock-keres*
25. [setStock válasz](setstock-valasz.md) - *https://unas.hu/tudastar/api/raktarkeszlet-setStock-valasz*
26. [Adatszerkezet](adatszerkezet.md) - *https://unas.hu/tudastar/api/raktarkeszlet-adatszerkezet*
27. [Példák](peldak.md) - *https://unas.hu/tudastar/api/raktarkeszlet-peldak*
28. [Termékek](termekek.md) - *https://unas.hu/tudastar/api/termekek*
29. [getProduct kérés](getproduct-keres.md) - *https://unas.hu/tudastar/api/termekek-getProduct-keres*
30. [getProduct válasz](getproduct-valasz.md) - *https://unas.hu/tudastar/api/termekek-getProduct-valasz*
31. [setProduct kérés](setproduct-keres.md) - *https://unas.hu/tudastar/api/termekek-setProduct-keres*
32. [setProduct válasz](setproduct-valasz.md) - *https://unas.hu/tudastar/api/termekek-setProduct-valasz*
33. [Adatszerkezet](adatszerkezet.md) - *https://unas.hu/tudastar/api/termekek-adatszerkezet*
34. [getProductDB kérés](getproductdb-keres.md) - *https://unas.hu/tudastar/api/termekek-getProductDB-keres*
35. [getProductDB válasz](getproductdb-valasz.md) - *https://unas.hu/tudastar/api/termekek-getProductDB-valasz*
36. [setProductDB kérés](setproductdb-keres.md) - *https://unas.hu/tudastar/api/termekek-setProductDB-keres*
37. [setProductDB válasz](setproductdb-valasz.md) - *https://unas.hu/tudastar/api/termekek-setProductDB-valasz*
38. [Példák](peldak.md) - *https://unas.hu/tudastar/api/termekek-peldak*
39. [Termék paraméterek](termek-parameterek.md) - *https://unas.hu/tudastar/api/termek-parameterek*
40. [getProductParameter kérés](getproductparameter-keres.md) - *https://unas.hu/tudastar/api/termek-parameterek-getProductParameter-keres*
41. [getProductParameter válasz](getproductparameter-valasz.md) - *https://unas.hu/tudastar/api/termek-parameterek-getProductParameter-valasz*
42. [setProductParameter kérés](setproductparameter-keres.md) - *https://unas.hu/tudastar/api/termek-parameterek-setProductParameter-keres*
43. [setProductParameter válasz](setproductparameter-valasz.md) - *https://unas.hu/tudastar/api/termek-parameterek-setProductParameter-valasz*
44. [Adatszerkezet](adatszerkezet.md) - *https://unas.hu/tudastar/api/termek-parameterek-adatszerkezet*
45. [Példák](peldak.md) - *https://unas.hu/tudastar/api/termek-parameterek-peldak*
46. [Kategóriák](kategoriak.md) - *https://unas.hu/tudastar/api/kategoriak*
47. [getCategory kérés](getcategory-keres.md) - *https://unas.hu/tudastar/api/kategoriak-getCategory-keres*
48. [getCategory válasz](getcategory-valasz.md) - *https://unas.hu/tudastar/api/kategoriak-getCategory-valasz*
49. [setCategory kérés](setcategory-keres.md) - *https://unas.hu/tudastar/api/kategoriak-setCategory-keres*
50. [setCategory válasz](setcategory-valasz.md) - *https://unas.hu/tudastar/api/kategoriak-setCategory-valasz*
51. [Adatszerkezet](adatszerkezet.md) - *https://unas.hu/tudastar/api/kategoriak-adatszerkezet*
52. [Példák](peldak.md) - *https://unas.hu/tudastar/api/kategoriak-peldak*
53. [Vásárlók](vasarlok.md) - *https://unas.hu/tudastar/api/vasarlok*
54. [getCustomer kérés](getcustomer-keres.md) - *https://unas.hu/tudastar/api/vasarlok-getCustomer-keres*
55. [getCustomer válasz](getcustomer-valasz.md) - *https://unas.hu/tudastar/api/vasarlok-getCustomer-valasz*
56. [setCustomer kérés](setcustomer-keres.md) - *https://unas.hu/tudastar/api/vasarlok-setCustomer-keres*
57. [setCustomer válasz](setcustomer-valasz.md) - *https://unas.hu/tudastar/api/vasarlok-setCustomer-valasz*
58. [Adatszerkezet](adatszerkezet.md) - *https://unas.hu/tudastar/api/vasarlok-adatszerkezet*
59. [checkCustomer kérés](checkcustomer-keres.md) - *https://unas.hu/tudastar/api/vasarlok-checkCustomer-keres*
60. [checkCustomer válasz](checkcustomer-valasz.md) - *https://unas.hu/tudastar/api/vasarlok-checkCustomer-valasz*
61. [Példák](peldak.md) - *https://unas.hu/tudastar/api/vasarlok-peldak*
62. [Vásárló csoportok](vasarlo-csoportok.md) - *https://unas.hu/tudastar/api/vasarlo-csoportok*
63. [getCustomerGroup kérés](getcustomergroup-keres.md) - *https://unas.hu/tudastar/api/vasarlo-csoportok-getCustomerGroup-keres*
64. [getCustomerGroup válasz](getcustomergroup-valasz.md) - *https://unas.hu/tudastar/api/vasarlo-csoportok-getCustomerGroup-valasz*
65. [setCustomerGroup kérés](setcustomergroup-keres.md) - *https://unas.hu/tudastar/api/vasarlo-csoportok-setCustomerGroup-keres*
66. [setCustomerGroup válasz](setcustomergroup-valasz.md) - *https://unas.hu/tudastar/api/vasarlo-csoportok-setCustomerGroup-valasz*
67. [Adatszerkezet](adatszerkezet.md) - *https://unas.hu/tudastar/api/vasarlo-csoportok-adatszerkezet*
68. [Példák](peldak.md) - *https://unas.hu/tudastar/api/vasarlo-csoportok-peldak*
69. [Hírlevél feliratkozók](hirlevel-feliratkozok.md) - *https://unas.hu/tudastar/api/hirlevel-feliratkozok*
70. [getNewsletter kérés](getnewsletter-keres.md) - *https://unas.hu/tudastar/api/hirlevel-feliratkozok-getNewsletter-keres*
71. [getNewsletter válasz](getnewsletter-valasz.md) - *https://unas.hu/tudastar/api/hirlevel-feliratkozok-getNewsletter-valasz*
72. [setNewsletter kérés](setnewsletter-keres.md) - *https://unas.hu/tudastar/api/hirlevel-feliratkozok-setNewsletter-keres*
73. [setNewsletter válasz](setnewsletter-valasz.md) - *https://unas.hu/tudastar/api/hirlevel-feliratkozok-setNewsletter-valasz*
74. [Adatszerkezet](adatszerkezet.md) - *https://unas.hu/tudastar/api/hirlevel-feliratkozok-adatszerkezet*
75. [Példák](peldak.md) - *https://unas.hu/tudastar/api/hirlevel-feliratkozok-peldak*
76. [Scriptek](scriptek.md) - *https://unas.hu/tudastar/api/scriptek*
77. [getScriptTag kérés](getscripttag-keres.md) - *https://unas.hu/tudastar/api/scriptek-getScriptTag-keres*
78. [getScriptTag válasz](getscripttag-valasz.md) - *https://unas.hu/tudastar/api/scriptek-getScriptTag-valasz*
79. [setScriptTag kérés](setscripttag-keres.md) - *https://unas.hu/tudastar/api/scriptek-setScriptTag-keres*
80. [setScriptTag válasz](setscripttag-valasz.md) - *https://unas.hu/tudastar/api/scriptek-setScriptTag-valasz*
81. [Adatszerkezet](adatszerkezet.md) - *https://unas.hu/tudastar/api/scriptek-adatszerkezet*
82. [Példák](peldak.md) - *https://unas.hu/tudastar/api/scriptek-peldak*
83. [Plusz menük, oldalak](plusz-menuk-oldalak.md) - *https://unas.hu/tudastar/api/plusz-menuk-oldalak*
84. [getPage kérés](getpage-keres.md) - *https://unas.hu/tudastar/api/plusz-menuk-oldalak-getPage-keres*
85. [getPage válasz](getpage-valasz.md) - *https://unas.hu/tudastar/api/plusz-menuk-oldalak-getPage-valasz*
86. [setPage kérés](setpage-keres.md) - *https://unas.hu/tudastar/api/plusz-menuk-oldalak-setPage-keres*
87. [setPage válasz](setpage-valasz.md) - *https://unas.hu/tudastar/api/plusz-menuk-oldalak-setPage-valasz*
88. [Adatszerkezet](adatszerkezet.md) - *https://unas.hu/tudastar/api/plusz-menuk-oldalak-adatszerkezet*
89. [Példák](peldak.md) - *https://unas.hu/tudastar/api/plusz-menuk-oldalak-peldak*
90. [Tartalmi elemek](tartalmi-elemek.md) - *https://unas.hu/tudastar/api/tartalmi-elemek*
91. [getPageContent kérés](getpagecontent-keres.md) - *https://unas.hu/tudastar/api/tartalmi-elemek-getPageContent-keres*
92. [getPageContent válasz](getpagecontent-valasz.md) - *https://unas.hu/tudastar/api/tartalmi-elemek-getPageContent-valasz*
93. [setPageContent kérés](setpagecontent-keres.md) - *https://unas.hu/tudastar/api/tartalmi-elemek-setPageContent-keres*
94. [setPageContent válasz](setpagecontent-valasz.md) - *https://unas.hu/tudastar/api/tartalmi-elemek-setPageContent-valasz*
95. [Adatszerkezet](adatszerkezet.md) - *https://unas.hu/tudastar/api/tartalmi-elemek-adatszerkezet*
96. [Példák](peldak.md) - *https://unas.hu/tudastar/api/tartalmi-elemek-peldak*
97. [Fájlok, mappák](fajlok-mappak.md) - *https://unas.hu/tudastar/api/fajlok-mappak*
98. [getStorage kérés](getstorage-keres.md) - *https://unas.hu/tudastar/api/fajlok-mappak-getStorage-keres*
99. [getStorage válasz](getstorage-valasz.md) - *https://unas.hu/tudastar/api/fajlok-mappak-getStorage-valasz*
100. [setStorage kérés](setstorage-keres.md) - *https://unas.hu/tudastar/api/fajlok-mappak-setStorage-keres*
101. [setStorage válasz](setstorage-valasz.md) - *https://unas.hu/tudastar/api/fajlok-mappak-setStorage-valasz*
102. [Adatszerkezet](adatszerkezet.md) - *https://unas.hu/tudastar/api/fajlok-mappak-adatszerkezet*
103. [Példák](peldak.md) - *https://unas.hu/tudastar/api/fajlok-mappak-peldak*
104. [Automata folyamatok](automata-folyamatok.md) - *https://unas.hu/tudastar/api/automata-folyamatok*
105. [getAutomatism kérés](getautomatism-keres.md) - *https://unas.hu/tudastar/api/automata-folyamatok-getAutomatism-keres*
106. [getAutomatism válasz](getautomatism-valasz.md) - *https://unas.hu/tudastar/api/automata-folyamatok-getAutomatism-valasz*
107. [setAutomatism kérés](setautomatism-keres.md) - *https://unas.hu/tudastar/api/automata-folyamatok-setAutomatism-keres*
108. [setAutomatism válasz](setautomatism-valasz.md) - *https://unas.hu/tudastar/api/automata-folyamatok-setAutomatism-valasz*
109. [Adatszerkezet](adatszerkezet.md) - *https://unas.hu/tudastar/api/automata-folyamatok-adatszerkezet*
110. [Webhook ellenőrzés](webhook-ellenorzes.md) - *https://unas.hu/tudastar/api/automata-folyamatok-webhook-ellenorzes*
111. [Példák](peldak.md) - *https://unas.hu/tudastar/api/automata-folyamatok-peldak*
112. [Megrendelés státuszok](megrendeles-statuszok.md) - *https://unas.hu/tudastar/api/megrendeles-statuszok*
113. [getOrderStatus kérés](getorderstatus-keres.md) - *https://unas.hu/tudastar/api/megrendeles-statuszok-getOrderStatus-keres*
114. [getOrderStatus válasz](getorderstatus-valasz.md) - *https://unas.hu/tudastar/api/megrendeles-statuszok-getOrderStatus-valasz*
115. [setOrderStatus kérés](setorderstatus-keres.md) - *https://unas.hu/tudastar/api/megrendeles-statuszok-setOrderStatus-keres*
116. [setOrderStatus válasz](setorderstatus-valasz.md) - *https://unas.hu/tudastar/api/megrendeles-statuszok-setOrderStatus-valasz*
117. [Adatszerkezet](adatszerkezet.md) - *https://unas.hu/tudastar/api/megrendeles-statuszok-adatszerkezet*
118. [Példák](peldak.md) - *https://unas.hu/tudastar/api/megrendeles-statuszok-peldak*
119. [Kuponok](kuponok.md) - *https://unas.hu/tudastar/api/kuponok*
120. [getCoupon kérés](getcoupon-keres.md) - *https://unas.hu/tudastar/api/kuponok-getCoupon-keres*
121. [getCoupon válasz](getcoupon-valasz.md) - *https://unas.hu/tudastar/api/kuponok-getCoupon-valasz*
122. [setCoupon kérés](setcoupon-keres.md) - *https://unas.hu/tudastar/api/kuponok-setCoupon-keres*
123. [setCoupon válasz](setcoupon-valasz.md) - *https://unas.hu/tudastar/api/kuponok-setCoupon-valasz*
124. [Adatszerkezet](adatszerkezet.md) - *https://unas.hu/tudastar/api/kuponok-adatszerkezet*
125. [Példák](peldak.md) - *https://unas.hu/tudastar/api/kuponok-peldak*
126. [Fizetési és szállítási módok](fizetesi-es-szallitasi-modok.md) - *https://unas.hu/tudastar/api/fizetesi-szallitasi-modok*
127. [getMethod kérés](getmethod-keres.md) - *https://unas.hu/tudastar/api/fizetesi-szallitasi-modok-getMethod-keres*
128. [getMethod válasz](getmethod-valasz.md) - *https://unas.hu/tudastar/api/fizetesi-szallitasi-modok-getMethod-valasz*
129. [setMethod kérés](setmethod-keres.md) - *https://unas.hu/tudastar/api/fizetesi-szallitasi-modok-setMethod-keres*
130. [setMethod válasz](setmethod-valasz.md) - *https://unas.hu/tudastar/api/fizetesi-szallitasi-modok-setMethod-valasz*
131. [Adatszerkezet](adatszerkezet.md) - *https://unas.hu/tudastar/api/fizetesi-szallitasi-modok-adatszerkezet*
132. [Példák](peldak.md) - *https://unas.hu/tudastar/api/fizetesi-szallitasi-modok-peldak*
133. [További raktárak](tovabbi-raktarak.md) - *https://unas.hu/tudastar/api/tovabbi-raktarak*
134. [getWarehouse kérés](getwarehouse-keres.md) - *https://unas.hu/tudastar/api/tovabbi-raktarak-getWarehouse-keres*
135. [getWarehouse válasz](getwarehouse-valasz.md) - *https://unas.hu/tudastar/api/tovabbi-raktarak-getWarehouse-valasz*
136. [setWarehouse kérés](setwarehouse-keres.md) - *https://unas.hu/tudastar/api/tovabbi-raktarak-setWarehouse-keres*
137. [setWarehouse válasz](setwarehouse-valasz.md) - *https://unas.hu/tudastar/api/tovabbi-raktarak-setWarehouse-valasz*
138. [Adatszerkezet](adatszerkezet.md) - *https://unas.hu/tudastar/api/tovabbi-raktarak-adatszerkezet*
139. [Példák](peldak.md) - *https://unas.hu/tudastar/api/tovabbi-raktarak-peldak*
140. [Megrendelés típusok](megrendeles-tipusok.md) - *https://unas.hu/tudastar/api/megrendeles-tipusok*
141. [getOrderType kérés](getordertype-keres.md) - *https://unas.hu/tudastar/api/megrendeles-tipusok-getOrderType-keres*
142. [getOrderType válasz](getordertype-valasz.md) - *https://unas.hu/tudastar/api/megrendeles-tipusok-getOrderType-valasz*
143. [setOrderType kérés](setordertype-keres.md) - *https://unas.hu/tudastar/api/megrendeles-tipusok-setOrderType-keres*
144. [setOrderType válasz](setordertype-valasz.md) - *https://unas.hu/tudastar/api/megrendeles-tipusok-setOrderType-valasz*
145. [Adatszerkezet](adatszerkezet.md) - *https://unas.hu/tudastar/api/megrendeles-tipusok-adatszerkezet*
146. [Példák](peldak.md) - *https://unas.hu/tudastar/api/megrendeles-tipusok-peldak*
147. [Átvételi pont csoportok](atveteli-pont-csoportok.md) - *https://unas.hu/tudastar/api/atveteli-pont-csoportok*
148. [getDeliveryPointGroup kérés](getdeliverypointgroup-keres.md) - *https://unas.hu/tudastar/api/atveteli-pont-csoportok-getDeliveryPointGroup-keres*
149. [getDeliveryPointGroup válasz](getdeliverypointgroup-valasz.md) - *https://unas.hu/tudastar/api/atveteli-pont-csoportok-getDeliveryPointGroup-valasz*
150. [setDeliveryPointGroup kérés](setdeliverypointgroup-keres.md) - *https://unas.hu/tudastar/api/atveteli-pont-csoportok-setDeliveryPointGroup-keres*
151. [setDeliveryPointGroup válasz](setdeliverypointgroup-valasz.md) - *https://unas.hu/tudastar/api/atveteli-pont-csoportok-setDeliveryPointGroup-valasz*
152. [Adatszerkezet](adatszerkezet.md) - *https://unas.hu/tudastar/api/atveteli-pont-csoportok-adatszerkezet*
153. [Példák](peldak.md) - *https://unas.hu/tudastar/api/atveteli-pont-csoportok-peldak*
154. [Átvételi pontok](atveteli-pontok.md) - *https://unas.hu/tudastar/api/atveteli-pontok*
155. [getDeliveryPoint kérés](getdeliverypoint-keres.md) - *https://unas.hu/tudastar/api/atveteli-pontok-getDeliveryPoint-keres*
156. [getDeliveryPoint válasz](getdeliverypoint-valasz.md) - *https://unas.hu/tudastar/api/atveteli-pontok-getDeliveryPoint-valasz*
157. [setDeliveryPoint kérés](setdeliverypoint-keres.md) - *https://unas.hu/tudastar/api/atveteli-pontok-setDeliveryPoint-keres*
158. [setDeliveryPoint válasz](setdeliverypoint-valasz.md) - *https://unas.hu/tudastar/api/atveteli-pontok-setDeliveryPoint-valasz*
159. [Adatszerkezet](adatszerkezet.md) - *https://unas.hu/tudastar/api/atveteli-pontok-adatszerkezet*
160. [Példák](peldak.md) - *https://unas.hu/tudastar/api/atveteli-pontok-peldak*
161. [Csomagajánlatok](csomagajanlatok.md) - *https://unas.hu/tudastar/api/csomagajanlatok*
162. [getPackageOffer kérés](getpackageoffer-keres.md) - *https://unas.hu/tudastar/api/csomagajanlatok-getPackageOffer-keres*
163. [getPackageOffer válasz](getpackageoffer-valasz.md) - *https://unas.hu/tudastar/api/csomagajanlatok-getPackageOffer-valasz*
164. [setPackageOffer kérés](setpackageoffer-keres.md) - *https://unas.hu/tudastar/api/csomagajanlatok-setPackageOffer-keres*
165. [setPackageOffer válasz](setpackageoffer-valasz.md) - *https://unas.hu/tudastar/api/csomagajanlatok-setPackageOffer-valasz*
166. [Adatszerkezet](adatszerkezet.md) - *https://unas.hu/tudastar/api/csomagajanlatok-adatszerkezet*
167. [Példák](peldak.md) - *https://unas.hu/tudastar/api/csomagajanlatok-peldak*
168. [Termék vélemények](termek-velemenyek.md) - *https://unas.hu/tudastar/api/termek-velemenyek*
169. [getProductReview kérés](getproductreview-keres.md) - *https://unas.hu/tudastar/api/termek-velemenyek-getProductReview-keres*
170. [getProductReview válasz](getproductreview-valasz.md) - *https://unas.hu/tudastar/api/termek-velemenyek-getProductReview-valasz*
171. [setProductReview kérés](setproductreview-keres.md) - *https://unas.hu/tudastar/api/termek-velemenyek-setProductReview-keres*
172. [setProductReview válasz](setproductreview-valasz.md) - *https://unas.hu/tudastar/api/termek-velemenyek-setProductReview-valasz*
173. [Adatszerkezet](adatszerkezet.md) - *https://unas.hu/tudastar/api/termek-velemenyek-adatszerkezet*
174. [Példák](peldak.md) - *https://unas.hu/tudastar/api/termek-velemenyek-peldak*
175. [Kezdőlap](kezdolap.md) - *https://unas.hu/tudastar/admin/webaruhaz-kezdolap*
176. [Megrendelések](megrendelesek.md) - *https://unas.hu/tudastar/admin/megrendelesek*
177. [Megrendelések listája](megrendelesek-listaja.md) - *https://unas.hu/tudastar/admin/megrendelesek-listaja*
178. [Megrendelés részletek](megrendeles-reszletek.md) - *https://unas.hu/tudastar/admin/megrendeles-reszletek*
179. [Elhagyott kosarak](elhagyott-kosarak.md) - *https://unas.hu/tudastar/admin/elhagyott-kosarak*
180. [Összeszedés](osszeszedes.md) - *https://unas.hu/tudastar/admin/osszeszedes*
181. [Beszerzés](beszerzes.md) - *https://unas.hu/tudastar/admin/beszerzes*
182. [Termék előfizetések](termek-elofizetesek.md) - *https://unas.hu/tudastar/admin/termek-elofizetesek*
183. [Megrendelések exportálása](megrendelesek-exportalasa.md) - *https://unas.hu/tudastar/admin/megrendelesek-exportalasa*
184. [Csomagfeladás](csomagfeladas.md) - *https://unas.hu/tudastar/admin/csomagfeladas*
185. [Számlázás, Ügyvitel](szamlazas-ugyvitel.md) - *https://unas.hu/tudastar/admin/szamlazas-ugyvitel*
186. [Vásárlók kezelése](vasarlok-kezelese.md) - *https://unas.hu/tudastar/admin/vasarlok-kezelese*
187. [Vásárlók listája](vasarlok-listaja.md) - *https://unas.hu/tudastar/admin/vasarlok-listaja*
188. [Vásárló adatlap](vasarlo-adatlap.md) - *https://unas.hu/tudastar/admin/vasarlo-adatlap*
189. [Vásárló adatbázis](vasarlo-adatbazis.md) - *https://unas.hu/tudastar/admin/vasarlo-adatbazis*
190. [Vásárló csoportok](vasarlo-csoportok.md) - *https://unas.hu/tudastar/admin/vasarlo-csoportok*
191. [Termékek](termekek.md) - *https://unas.hu/tudastar/admin/termekek*
192. [Kategóriák létrehozása](kategoriak-letrehozasa.md) - *https://unas.hu/tudastar/admin/kategoriak-letrehozasa*
193. [Speciális kategóriák kezelése](specialis-kategoriak-kezelese.md) - *https://unas.hu/tudastar/admin/specialis-kategoriak-kezelese*
194. [Kategória adatbázis](kategoria-adatbazis.md) - *https://unas.hu/tudastar/admin/kategoria-adatbazis*
195. [Kategória képek](kategoria-kepek.md) - *https://unas.hu/tudastar/admin/kategoria-kepek*
196. [Termékek létrehozása](termekek-letrehozasa.md) - *https://unas.hu/tudastar/admin/termekek-letrehozasa*
197. [Termék adatbázis](termek-adatbazis.md) - *https://unas.hu/tudastar/admin/termek-adatbazis*
198. [Termék képek](termek-kepek.md) - *https://unas.hu/tudastar/admin/termek-kepek*
199. [Termék típusok, összevonás](termek-tipusok-osszevonas.md) - *https://unas.hu/tudastar/admin/termek-osszevonas*
200. [Listás módosítás](listas-modositas.md) - *https://unas.hu/tudastar/admin/listas-modositas*
201. [Termékek keresése](termekek-keresese.md) - *https://unas.hu/tudastar/admin/termekek-keresese*
202. [Csoportos módosítás](csoportos-modositas.md) - *https://unas.hu/tudastar/admin/csoportos-modositas*
203. [Raktárkezelés](raktarkezeles.md) - *https://unas.hu/tudastar/admin/raktarkezeles*
204. [Raktárkészlet statisztika](raktarkeszlet-statisztika.md) - *https://unas.hu/tudastar/admin/raktarkeszlet-statisztika*
205. [Raktárkészlet adatbázis](raktarkeszlet-adatbazis.md) - *https://unas.hu/tudastar/admin/raktarkeszlet-adatbazis*
206. [Raktárcímkék](raktarcimkek.md) - *https://unas.hu/tudastar/admin/raktarcimkek*
207. [További raktárak](tovabbi-raktarak.md) - *https://unas.hu/tudastar/admin/tovabbi-raktarak*
208. [Raktárkészlet intervallumok](raktarkeszlet-intervallumok.md) - *https://unas.hu/tudastar/admin/raktarkeszlet-intervallumok*
209. [Beszállítók](beszallitok.md) - *https://unas.hu/tudastar/admin/beszallitok*
210. [Felvételi helyek](felveteli-helyek.md) - *https://unas.hu/tudastar/admin/felveteli-helyek*
211. [Marketing](marketing.md) - *https://unas.hu/tudastar/admin/marketing*
212. [Hírek, naptár](hirek-naptar.md) - *https://unas.hu/tudastar/admin/hirek-naptar*
213. [Hírlevél](hirlevel.md) - *https://unas.hu/tudastar/admin/hirlevel*
214. [Hírlevél szerkesztés](hirlevel-szerkesztes.md) - *https://unas.hu/tudastar/admin/hirlevel-szerkesztes*
215. [Hírlevél küldés](hirlevel-kuldes.md) - *https://unas.hu/tudastar/admin/hirlevel-kuldes*
216. [Követő hírlevél](koveto-hirlevel.md) - *https://unas.hu/tudastar/admin/koveto-hirlevel*
217. [Feliratkozók listája](feliratkozok-listaja.md) - *https://unas.hu/tudastar/admin/feliratkozok-listaja*
218. [Feliratkozó adatbázis](feliratkozo-adatbazis.md) - *https://unas.hu/tudastar/admin/feliratkozo-adatbazis*
219. [Külső hírlevélküldő](kulso-hirlevelkuldo.md) - *https://unas.hu/tudastar/admin/kulso-hirlevelkuldo*
220. [SMS](sms.md) - *https://unas.hu/tudastar/admin/sms*
221. [SMS sablonok](sms-sablonok.md) - *https://unas.hu/tudastar/admin/sms-sablonok*
222. [SMS küldés](sms-kuldes.md) - *https://unas.hu/tudastar/admin/sms-kuldes*
223. [SMS / Hírlevél egyenleg](sms-hirlevel-egyenleg.md) - *https://unas.hu/tudastar/admin/sms-hirlevel-egyenleg*
224. [SMS / Hírlevél egyenleg feltöltés](sms-hirlevel-egyenleg-feltoltes.md) - *https://unas.hu/tudastar/admin/sms-hirlevel-egyenleg-feltoltes*
225. [Intelligens ajánlat](intelligens-ajanlat.md) - *https://unas.hu/tudastar/admin/intelligens-ajanlat*
226. [Kedvezmények](kedvezmenyek.md) - *https://unas.hu/tudastar/admin/kedvezmenyek*
227. [Ajándéktermékek](ajandektermekek.md) - *https://unas.hu/tudastar/admin/ajandektermekek*
228. [Mennyiségfüggő akciók](mennyisegfuggo-akciok.md) - *https://unas.hu/tudastar/admin/mennyisegfuggo-akciok*
229. [Időszakos árváltozás](idoszakos-arvaltozas.md) - *https://unas.hu/tudastar/admin/idoszakos-arvaltozas*
230. [Végösszeg kedvezmény](vegosszeg-kedvezmeny.md) - *https://unas.hu/tudastar/admin/vegosszeg-kedvezmeny*
231. [Pontgyűjtés](pontgyujtes.md) - *https://unas.hu/tudastar/admin/pontgyujtes*
232. [Kuponok, ajándékkártyák](kuponok-ajandekkartyak.md) - *https://unas.hu/tudastar/admin/kuponok-ajandekkartyak*
233. [Partnerprogram](partnerprogram.md) - *https://unas.hu/tudastar/admin/partnerprogram*
234. [Utóajánlat](utoajanlat.md) - *https://unas.hu/tudastar/admin/utoajanlat*
235. [Csomagajánlat](csomagajanlat.md) - *https://unas.hu/tudastar/admin/csomagajanlat*
236. [Külső marketing rendszerek](kulso-marketing-rendszerek.md) - *https://unas.hu/tudastar/admin/kulso-marketing-rendszerek*
237. [Nyomtatható árlista](nyomtathato-arlista.md) - *https://unas.hu/tudastar/admin/nyomtathato-arlista*
238. [Vélemény, Szavazás, Fórum](velemeny-szavazas-forum.md) - *https://unas.hu/tudastar/admin/velemeny-szavazas-forum*
239. [Vélemény](velemeny.md) - *https://unas.hu/tudastar/admin/velemeny*
240. [Szavazás](szavazas.md) - *https://unas.hu/tudastar/admin/szavazas*
241. [Fórum](forum.md) - *https://unas.hu/tudastar/admin/forum*
242. [Statisztika, Napló, Elemzés](statisztika-naplo-elemzes.md) - *https://unas.hu/tudastar/admin/statisztika-naplo-elemzes*
243. [Látogatási statisztika](latogatasi-statisztika.md) - *https://unas.hu/tudastar/admin/latogatasi-statisztika*
244. [Termék statisztika](termek-statisztika.md) - *https://unas.hu/tudastar/admin/termek-statisztika*
245. [Termék feliratkozások](termek-feliratkozasok.md) - *https://unas.hu/tudastar/admin/termek-feliratkozasok*
246. [Megrendelés statisztika](megrendeles-statisztika.md) - *https://unas.hu/tudastar/admin/megrendeles-statisztika*
247. [Admin napló](admin-naplo.md) - *https://unas.hu/tudastar/admin/admin-naplo*
248. [Háttérfolyamat napló](hatterfolyamat-naplo.md) - *https://unas.hu/tudastar/admin/hatterfolyamat-naplo*
249. [Vásárló napló](vasarlo-naplo.md) - *https://unas.hu/tudastar/admin/vasarlo-naplo*
250. [API napló](api-naplo.md) - *https://unas.hu/tudastar/admin/api-naplo*
251. [Külső statisztikák](kulso-statisztikak.md) - *https://unas.hu/tudastar/admin/kulso-statisztikak*
252. [Keresőoptimalizálás, SEO](keresooptimalizalas-seo.md) - *https://unas.hu/tudastar/admin/keresooptimalizalas-seo*
253. [SEO beállítások](seo-beallitasok.md) - *https://unas.hu/tudastar/admin/seo-beallitasok*
254. [Automatikus SEF és META generálás](automatikus-sef-es-meta-generalas.md) - *https://unas.hu/tudastar/admin/automatikus-sef-es-meta-generalas*
255. [Közös META adatok](kozos-meta-adatok.md) - *https://unas.hu/tudastar/admin/kozos-meta-adatok*
256. [Egyéni META adatok](egyeni-meta-adatok.md) - *https://unas.hu/tudastar/admin/egyeni-meta-adatok*
257. [URL kezelés](url-kezeles.md) - *https://unas.hu/tudastar/admin/url-kezeles*
258. [ROBOTS.TXT kezelés](robotstxt-kezeles.md) - *https://unas.hu/tudastar/admin/robots-txt-kezeles*
259. [Tartalom](tartalom.md) - *https://unas.hu/tudastar/admin/tartalom*
260. [Plusz menük, Oldalak](plusz-menuk-oldalak.md) - *https://unas.hu/tudastar/admin/plusz-menuk-oldalak*
261. [Tartalmi elem kezelés](tartalmi-elem-kezeles.md) - *https://unas.hu/tudastar/admin/tartalmi-elem-kezeles*
262. [Banner boxok](banner-boxok.md) - *https://unas.hu/tudastar/admin/banner-boxok*
263. [Szerkeszthető tartalmak](szerkesztheto-tartalmak.md) - *https://unas.hu/tudastar/admin/szerkesztheto-tartalmak*
264. [Fájlkezelő](fajlkezelo.md) - *https://unas.hu/tudastar/admin/fajlkezelo*
265. [Beállítások](beallitasok.md) - *https://unas.hu/tudastar/admin/beallitasok*
266. [Alapbeállítások](alapbeallitasok.md) - *https://unas.hu/tudastar/admin/alapbeallitasok*
267. [Pénznemek, Árkijelzés](penznemek-arkijelzes.md) - *https://unas.hu/tudastar/admin/penznemek-arkijelzes*
268. [Pénznemek](penznemek.md) - *https://unas.hu/tudastar/admin/penznemek*
269. [Áfa beállítások](afa-beallitasok.md) - *https://unas.hu/tudastar/admin/afa-beallitasok*
270. [Árkijelzés](arkijelzes.md) - *https://unas.hu/tudastar/admin/arkijelzes*
271. [Szövegek, Nyelvek](szovegek-nyelvek.md) - *https://unas.hu/tudastar/admin/szovegek-nyelvek*
272. [Nyelvek beállítása](nyelvek-beallitasa.md) - *https://unas.hu/tudastar/admin/nyelvek-beallitasa*
273. [Alap szövegek](alap-szovegek.md) - *https://unas.hu/tudastar/admin/alap-szovegek*
274. [Kinézet, Arculat](kinezet-arculat.md) - *https://unas.hu/tudastar/admin/kinezet-arculat*
275. [Kinézet kiválasztása](kinezet-kivalasztasa.md) - *https://unas.hu/tudastar/admin/kinezet-kivalasztasa*
276. [Kinézet testreszabása](kinezet-testreszabasa.md) - *https://unas.hu/tudastar/admin/kinezet-testreszabasa*
277. [Egyedi kinézet](egyedi-kinezet.md) - *https://unas.hu/tudastar/admin/egyedi-kinezet*
278. [Oldal kinézetek](oldal-kinezetek.md) - *https://unas.hu/tudastar/admin/oldal-kinezetek*
279. [Módosítható elemek](modosithato-elemek.md) - *https://unas.hu/tudastar/admin/modosithato-elemek*
280. [Ajánlók, TOP termékek](ajanlok-top-termekek.md) - *https://unas.hu/tudastar/admin/ajanlok-top-termekek*
281. [Box sorrend módosítás](box-sorrend-modositas.md) - *https://unas.hu/tudastar/admin/box-sorrend-modositas*
282. [Arculati elemek](arculati-elemek.md) - *https://unas.hu/tudastar/admin/arculati-elemek*
283. [Script beszúrás](script-beszuras.md) - *https://unas.hu/tudastar/admin/script-beszuras*
284. [Mobil változat](mobil-valtozat.md) - *https://unas.hu/tudastar/admin/mobil-valtozat*
285. [Fizetés, Szállítás, Logisztika](fizetes-szallitas-logisztika.md) - *https://unas.hu/tudastar/admin/fizetes-szallitas-logisztika*
286. [Fizetési módok](fizetesi-modok.md) - *https://unas.hu/tudastar/admin/fizetesi-modok*
287. [Bankkártyás, Speciális fizetési módok](bankkartyas-specialis-fizetesi-modok.md) - *https://unas.hu/tudastar/admin/bankkartyas-specialis-fizetesi-modok*
288. [Szállítási módok](szallitasi-modok.md) - *https://unas.hu/tudastar/admin/szallitasi-modok*
289. [Speciális szállítási módok](specialis-szallitasi-modok.md) - *https://unas.hu/tudastar/admin/specialis-szallitasi-modok*
290. [Szállítási költségek](szallitasi-koltsegek.md) - *https://unas.hu/tudastar/admin/szallitasi-koltsegek*
291. [Szállítás és fizetés kapcsolás](szallitas-es-fizetes-kapcsolas.md) - *https://unas.hu/tudastar/admin/szallitas-es-fizetes-kapcsolas*
292. [Szállítási területek kezelése](szallitasi-teruletek-kezelese.md) - *https://unas.hu/tudastar/admin/szallitasi-teruletek-kezelese*
293. [Átvételi pontok kezelése](atveteli-pontok-kezelese.md) - *https://unas.hu/tudastar/admin/atveteli-pontok-kezelese*
294. [Országok kezelése](orszagok-kezelese.md) - *https://unas.hu/tudastar/admin/orszagok-kezelese*
295. [Kiszervezett logisztika](kiszervezett-logisztika.md) - *https://unas.hu/tudastar/admin/kiszervezett-logisztika*
296. [Termék beállítások](termek-beallitasok.md) - *https://unas.hu/tudastar/admin/termek-beallitasok*
297. [Termék paraméterek](termek-parameterek.md) - *https://unas.hu/tudastar/admin/termek-parameterek*
298. [Termék plusz adatok](termek-plusz-adatok.md) - *https://unas.hu/tudastar/admin/termek-plusz-adatok*
299. [Termék státuszok](termek-statuszok.md) - *https://unas.hu/tudastar/admin/termek-statuszok*
300. [Plusz szolgáltatások](plusz-szolgaltatasok.md) - *https://unas.hu/tudastar/admin/plusz-szolgaltatasok*
301. [Matricák](matricak.md) - *https://unas.hu/tudastar/admin/matricak*
302. [Keresési beállítások](keresesi-beallitasok.md) - *https://unas.hu/tudastar/admin/keresesi-beallitasok*
303. [Vásárlási feltételek](vasarlasi-feltetelek.md) - *https://unas.hu/tudastar/admin/vasarlasi-feltetelek*
304. [Általános szerződési feltételek](altalanos-szerzodesi-feltetelek.md) - *https://unas.hu/tudastar/admin/altalanos-szerzodesi-feltetelek*
305. [Adatkezelési tájékoztató](adatkezelesi-tajekoztato.md) - *https://unas.hu/tudastar/admin/adatkezelesi-tajekoztato*
306. [Külső ÁSZF megoldások](kulso-aszf-megoldasok.md) - *https://unas.hu/tudastar/admin/kulso-aszf-megoldasok*
307. [Adatkezelési beállítások](adatkezelesi-beallitasok.md) - *https://unas.hu/tudastar/admin/adatkezelesi-beallitasok*
308. [Vásárlási tudnivalók](vasarlasi-tudnivalok.md) - *https://unas.hu/tudastar/admin/vasarlasi-tudnivalok*
309. [Elállási nyilatkozat](elallasi-nyilatkozat.md) - *https://unas.hu/tudastar/admin/elallasi-nyilatkozat*
310. [Vásárlási folyamat](vasarlasi-folyamat.md) - *https://unas.hu/tudastar/admin/vasarlasi-folyamat*
311. [Megrendelés státuszok, típusok](megrendeles-statuszok-tipusok.md) - *https://unas.hu/tudastar/admin/megrendeles-statuszok-tipusok*
312. [Megrendelés paraméterek](megrendeles-parameterek.md) - *https://unas.hu/tudastar/admin/megrendeles-parameterek*
313. [Megrendelés törlés](megrendeles-torles.md) - *https://unas.hu/tudastar/admin/megrendeles-torles*
314. [Gyorsrendelés](gyorsrendeles.md) - *https://unas.hu/tudastar/admin/gyorsrendeles*
315. [Vásárló paraméterek](vasarlo-parameterek.md) - *https://unas.hu/tudastar/admin/vasarlo-parameterek*
316. [Értesítések](ertesitesek.md) - *https://unas.hu/tudastar/admin/ertesitesek*
317. [Visszáru kezelés](visszaru-kezeles.md) - *https://unas.hu/tudastar/admin/visszaru-kezeles*
318. [Email ellenőrzés](email-ellenorzes.md) - *https://unas.hu/tudastar/admin/email-ellenorzes*
319. [Címkék](cimkek.md) - *https://unas.hu/tudastar/admin/cimkek*
320. [Automata folyamatok](automata-folyamatok.md) - *https://unas.hu/tudastar/admin/automata-folyamatok*
321. [SSL beállítás](ssl-beallitas.md) - *https://unas.hu/tudastar/admin/ssl-beallitas*
322. [Külső kapcsolatok](kulso-kapcsolatok.md) - *https://unas.hu/tudastar/admin/kulso-kapcsolatok*
323. [API kapcsolat](api-kapcsolat.md) - *https://unas.hu/tudastar/admin/api-kapcsolat*
324. [Facebook kapcsolatok](facebook-kapcsolatok.md) - *https://unas.hu/tudastar/admin/facebook-kapcsolatok*
325. [Google kapcsolatok](google-kapcsolatok.md) - *https://unas.hu/tudastar/admin/google-kapcsolatok*
326. [Közösségi média](kozossegi-media.md) - *https://unas.hu/tudastar/admin/kozossegi-media*
327. [Piacterek](piacterek.md) - *https://unas.hu/tudastar/admin/piacterek*
328. [UnasPlaza](unasplaza.md) - *https://unas.hu/tudastar/admin/piacterek-unasplaza*
329. [Árukereső Marketplace](arukereso-marketplace.md) - *https://unas.hu/tudastar/admin/piacterek-arukereso-marketplace*
330. [eMAG Marketplace](emag-marketplace.md) - *https://unas.hu/tudastar/admin/piacterek-emag-marketplace*
331. [fizz.hu](fizzhu.md) - *https://unas.hu/tudastar/admin/piacterek-fizz*
332. [Allegro](allegro.md) - *https://unas.hu/tudastar/admin/piacterek-allegro*
333. [Árösszehasonlító export, Feed](arosszehasonlito-export-feed.md) - *https://unas.hu/tudastar/admin/arosszehasonlito-export-feed*
334. [Chat a látogatóval](chat-a-latogatoval.md) - *https://unas.hu/tudastar/admin/chat-a-latogatoval*
335. [Minősítő rendszerek](minosito-rendszerek.md) - *https://unas.hu/tudastar/admin/minosito-rendszerek*
336. [Webáruházak szinkronizálása](webaruhazak-szinkronizalasa.md) - *https://unas.hu/tudastar/admin/webaruhazak-szinkronizalasa*
337. [Tartalom védelem](tartalom-vedelem.md) - *https://unas.hu/tudastar/admin/tartalom-vedelem*
338. [Termékképek vízjelezése](termekkepek-vizjelezese.md) - *https://unas.hu/tudastar/admin/termekkepek-vizjelezese*
339. [IP tiltás](ip-tiltas.md) - *https://unas.hu/tudastar/admin/ip-tiltas*
340. [Másolás védelem](masolas-vedelem.md) - *https://unas.hu/tudastar/admin/masolas-vedelem*
341. [Webáruház adatai](webaruhaz-adatai.md) - *https://unas.hu/tudastar/admin/webaruhaz-adatai*
342. [Kereskedő adatai](kereskedo-adatai.md) - *https://unas.hu/tudastar/admin/kereskedo-adatai*
343. [Nyitvatartás](nyitvatartas.md) - *https://unas.hu/tudastar/admin/nyitvatartas*
344. [Munkaszüneti nap kezelés](munkaszuneti-nap-kezeles.md) - *https://unas.hu/tudastar/admin/munkaszuneti-nap-kezeles*
345. [Felhasználó jelszó](felhasznalo-jelszo.md) - *https://unas.hu/tudastar/admin/felhasznalo-jelszo*
346. [Támogatás](tamogatas.md) - *https://unas.hu/tudastar/admin/tamogatas*
347. [Hírek](hirek.md) - *https://unas.hu/tudastar/admin/hirek*
348. [Figyelmeztetések](figyelmeztetesek.md) - *https://unas.hu/tudastar/admin/figyelmeztetesek*
349. [Webáruház költözés](webaruhaz-koltozes.md) - *https://unas.hu/tudastar/admin/webaruhaz-koltozes*
350. [Automata import, feed bekötés](automata-import-feed-bekotes.md) - *https://unas.hu/tudastar/admin/automata-termek-import*
351. [Domain az áruházhoz](domain-az-aruhazhoz.md) - *https://unas.hu/tudastar/admin/domain-az-aruhazhoz*
352. [Előfizetés módosítása](elofizetes-modositasa.md) - *https://unas.hu/tudastar/admin/elofizetes-modositasa*
353. [Hibabejelentés](hibabejelentes.md) - *https://unas.hu/tudastar/admin/hibabejelentes*
354. [Sablon alapelemei](sablon-alapelemei.md) - *https://unas.hu/tudastar/design/sablon-alapelemei*
355. [Boxok](boxok.md) - *https://unas.hu/tudastar/design/boxok*
356. [Belépés/Profil box](belepesprofil-box.md) - *https://unas.hu/tudastar/design/belepes-profil-box*
357. [Chat box](chat-box.md) - *https://unas.hu/tudastar/design/chat-box*
358. [Fizetési megoldások box](fizetesi-megoldasok-box.md) - *https://unas.hu/tudastar/design/fizetesi-megoldasok-box*
359. [Fórum box](forum-box.md) - *https://unas.hu/tudastar/design/forum-box*
360. [Hírek box](hirek-box.md) - *https://unas.hu/tudastar/design/hirek-box*
361. [Hírlevél box](hirlevel-box.md) - *https://unas.hu/tudastar/design/hirlevel-box*
362. [Jelszóemlékeztető box](jelszoemlekezteto-box.md) - *https://unas.hu/tudastar/design/jelszoemlekezteto-box*
363. [Kategória box](kategoria-box.md) - *https://unas.hu/tudastar/design/kategoria-box*
364. [Keresés box](kereses-box.md) - *https://unas.hu/tudastar/design/kereses-box*
365. [Kosár box](kosar-box.md) - *https://unas.hu/tudastar/design/kosar-box*
366. [Látogató számláló box](latogato-szamlalo-box.md) - *https://unas.hu/tudastar/design/latogato-szamlalo-box*
367. [Naptár box](naptar-box.md) - *https://unas.hu/tudastar/design/naptar-box*
368. [Nyelvváltó box](nyelvvalto-box.md) - *https://unas.hu/tudastar/design/nyelvvalto-box*
369. [Összehasonlítás box](osszehasonlitas-box.md) - *https://unas.hu/tudastar/design/osszehasonlitas-box*
370. [Partner box](partner-box.md) - *https://unas.hu/tudastar/design/partner-box*
371. [Pénznemváltó box](penznemvalto-box.md) - *https://unas.hu/tudastar/design/penznemvalto-box*
372. [Plusz adatok szűrés box](plusz-adatok-szures-box.md) - *https://unas.hu/tudastar/design/plusz-adatok-szures-box*
373. [Szavazás box](szavazas-box.md) - *https://unas.hu/tudastar/design/szavazas-box*
374. [Szűrés box](szures-box.md) - *https://unas.hu/tudastar/design/szures-box*
375. [Tanusítvány box](tanusitvany-box.md) - *https://unas.hu/tudastar/design/tanusitvany-box*
376. [Tartalmi elem box](tartalmi-elem-box.md) - *https://unas.hu/tudastar/design/tartalmi-elem-box*
377. [Termékajánló box](termekajanlo-box.md) - *https://unas.hu/tudastar/design/termek-ajanlo-box*
378. [Top termékek box](top-termekek-box.md) - *https://unas.hu/tudastar/design/top-termekek-box*
379. [Utoljára megtekintett termékek box](utoljara-megtekintett-termekek-box.md) - *https://unas.hu/tudastar/design/utoljara-megtekintett-termekek-box*
380. [Oldaltartalmak](oldaltartalmak.md) - *https://unas.hu/tudastar/design/oldaltartalmak*
381. [404 hiba oldaltartalom](404-hiba-oldaltartalom.md) - *https://unas.hu/tudastar/design/404-hiba-oldaltartalom*
382. [Belépés nagykereskedőként oldaltartalom](belepes-nagykereskedokent-oldaltartalom.md) - *https://unas.hu/tudastar/design/belepes-nagykereskedokent-oldaltartalom*
383. [Belépés oldaltartalom](belepes-oldaltartalom.md) - *https://unas.hu/tudastar/design/belepes-oldaltartalom*
384. [Csomagpont módosítása oldaltartalom](csomagpont-modositasa-oldaltartalom.md) - *https://unas.hu/tudastar/design/csomagpont-modositasa-oldaltartalom*
385. [Csomagpontok oldaltartalom](csomagpontok-oldaltartalom.md) - *https://unas.hu/tudastar/design/csomagpontok-oldaltartalom*
386. [Előfizetések oldaltartalom](elofizetesek-oldaltartalom.md) - *https://unas.hu/tudastar/design/elofizetesek-oldaltartalom*
387. [Fórum oldaltartalom](forum-oldaltartalom.md) - *https://unas.hu/tudastar/design/forum-oldaltartalom*
388. [Fórum téma oldaltartalom](forum-tema-oldaltartalom.md) - *https://unas.hu/tudastar/design/forum-tema-oldaltartalom*
389. [Hírek oldaltartalom](hirek-oldaltartalom.md) - *https://unas.hu/tudastar/design/hirek-oldaltartalom*
390. [Információk oldaltartalom](informaciok-oldaltartalom.md) - *https://unas.hu/tudastar/design/informaciok-oldaltartalom*
391. [Integráció részletei oldaltartalom](integracio-reszletei-oldaltartalom.md) - *https://unas.hu/tudastar/design/integracio-reszletei-oldaltartalom*
392. [Kategória oldaltartalom](kategoria-oldaltartalom.md) - *https://unas.hu/tudastar/design/kategoria-oldaltartalom*
393. [Keresés eredmény oldaltartalom](kereses-eredmeny-oldaltartalom.md) - *https://unas.hu/tudastar/design/kereses-eredmeny-oldaltartalom*
394. [Kosár oldaltartalom](kosar-oldaltartalom.md) - *https://unas.hu/tudastar/design/kosar-oldaltartalom*
395. [Megrendelés elküldése oldaltartalom](megrendeles-elkuldese-oldaltartalom.md) - *https://unas.hu/tudastar/design/megrendeles-elkuldese-oldaltartalom*
396. [Megrendelés ellenőrzése oldaltartalom](megrendeles-ellenorzese-oldaltartalom.md) - *https://unas.hu/tudastar/design/megrendeles-ellenorzes-oldaltartalom*
397. [Megrendelés nyomtatása oldaltartalom](megrendeles-nyomtatasa-oldaltartalom.md) - *https://unas.hu/tudastar/design/megrendeles-nyomtatasa-oldaltartalom*
398. [Megrendelés részletek oldaltartalom](megrendeles-reszletek-oldaltartalom.md) - *https://unas.hu/tudastar/design/megrendeles-reszletek-oldaltartalom*
399. [Megrendelés visszaküldése oldaltartalom](megrendeles-visszakuldese-oldaltartalom.md) - *https://unas.hu/tudastar/design/megrendeles-visszakuldese-oldaltartalom*
400. [Megrendelés: fizetés és szállítás oldaltartalom](megrendeles-fizetes-es-szallitas-oldaltartalom.md) - *https://unas.hu/tudastar/design/megrendeles-fizetes-es-szallitas-oldaltartalom*
401. [Megrendelés: online fizetés oldaltartalom](megrendeles-online-fizetes-oldaltartalom.md) - *https://unas.hu/tudastar/design/megrendeles-online-fizetes-oldaltartalom*
402. [Naptár oldaltartalom](naptar-oldaltartalom.md) - *https://unas.hu/tudastar/design/naptar-oldaltartalom*
403. [Plusz oldaltartalom](plusz-oldaltartalom.md) - *https://unas.hu/tudastar/design/plusz-oldaltartalom*
404. [Profil oldaltartalom](profil-oldaltartalom.md) - *https://unas.hu/tudastar/design/profil-oldaltartalom*
405. [Regisztráció oldaltartalom](regisztracio-oldaltartalom.md) - *https://unas.hu/tudastar/design/regisztracio-oldaltartalom*
406. [Részletes keresés oldaltartalom](reszletes-kereses-oldaltartalom.md) - *https://unas.hu/tudastar/design/reszletes-kereses-oldaltartalom*
407. [Sikeres regisztráció / adatmódosítás oldaltartalom](sikeres-regisztracio-adatmodositas-oldaltartalom.md) - *https://unas.hu/tudastar/design/sikeres-regisztracio-adatmodositas-oldaltartalom*
408. [Start oldaltartalom](start-oldaltartalom.md) - *https://unas.hu/tudastar/design/start-oldaltartalom*
409. [Szavazás oldaltartalom](szavazas-oldaltartalom.md) - *https://unas.hu/tudastar/design/szavazas-oldaltartalom*
410. [Tárolt kártyák oldaltartalom](tarolt-kartyak-oldaltartalom.md) - *https://unas.hu/tudastar/design/tarolt-kartyak-oldaltartalom*
411. [Termék lista oldaltartalom](termek-lista-oldaltartalom.md) - *https://unas.hu/tudastar/design/termek-lista-oldaltartalom*
412. [Termék lista oldaltartalom - speciális](termek-lista-oldaltartalom-specialis.md) - *https://unas.hu/tudastar/design/termek-lista-specialis-oldaltartalom*
413. [Termék részletek nyomtatása oldaltartalom](termek-reszletek-nyomtatasa-oldaltartalom.md) - *https://unas.hu/tudastar/design/termek-reszletek-nyomtatasa-oldaltartalom*
414. [Termék részletek oldaltartalom](termek-reszletek-oldaltartalom.md) - *https://unas.hu/tudastar/design/termek-reszletek-oldaltartalom*
415. [Termékvélemény oldaltartalom](termekvelemeny-oldaltartalom.md) - *https://unas.hu/tudastar/design/termekvelemeny-oldaltartalom*
416. [Több cím kezelés oldaltartalom](tobb-cim-kezeles-oldaltartalom.md) - *https://unas.hu/tudastar/design/tobb-cim-kezeles-oldaltartalom*
417. [Új cím hozzáadása oldaltartalom](uj-cim-hozzaadasa-oldaltartalom.md) - *https://unas.hu/tudastar/design/uj-cim-hozzaadasa-oldaltartalom*
418. [Vásárlási feltételek nyomtatása oldaltartalom](vasarlasi-feltetelek-nyomtatasa-oldaltartalom.md) - *https://unas.hu/tudastar/design/vasarlasi-feltetelek-nyomtatasa-oldaltartalom*
419. [Vásárlási feltételek oldaltartalom](vasarlasi-feltetelek-oldaltartalom.md) - *https://unas.hu/tudastar/design/vasarlasi-feltetelek-oldaltartalom*
420. [Beágyazott elemek](beagyazott-elemek.md) - *https://unas.hu/tudastar/design/beagyazott-elemek*
421. [Beágyazott ajánlom ismerősömnek](beagyazott-ajanlom-ismerosomnek.md) - *https://unas.hu/tudastar/design/beagyazott-ajanlom-ismerosomnek*
422. [Beágyazott automatikus keresési javaslat](beagyazott-automatikus-keresesi-javaslat.md) - *https://unas.hu/tudastar/design/beagyazott-automatikus-keresesi-javaslat*
423. [Beágyazott breadcrumb](beagyazott-breadcrumb.md) - *https://unas.hu/tudastar/design/beagyazott-breadcrumb*
424. [Beágyazott cookie sáv](beagyazott-cookie-sav.md) - *https://unas.hu/tudastar/design/beagyazott-cookie-sav*
425. [Beágyazott csomagajánlatok](beagyazott-csomagajanlatok.md) - *https://unas.hu/tudastar/design/beagyazott-csomagajanlatok*
426. [Beágyazott értesítő ablakok](beagyazott-ertesito-ablakok.md) - *https://unas.hu/tudastar/design/beagyazott-ertesito-ablakok*
427. [Beágyazott felugró belépés](beagyazott-felugro-belepes.md) - *https://unas.hu/tudastar/design/beagyazott-felugro-belepes*
428. [Beágyazott felugró termék részletek](beagyazott-felugro-termek-reszletek.md) - *https://unas.hu/tudastar/design/beagyazott-felugro-termek-reszletek*
429. [Beágyazott felugró termék utóajánlat](beagyazott-felugro-termek-utoajanlat.md) - *https://unas.hu/tudastar/design/beagyazott-felugro-termek-utoajanlat*
430. [Beágyazott kérdés a termékről](beagyazott-kerdes-a-termekrol.md) - *https://unas.hu/tudastar/design/beagyazott-kerdes-a-termekrol*
431. [Beágyazott lapozás](beagyazott-lapozas.md) - *https://unas.hu/tudastar/design/beagyazott-lapozas*
432. [Beágyazott marketing elemek](beagyazott-marketing-elemek.md) - *https://unas.hu/tudastar/design/beagyazott-marketing-elemek*
433. [Beágyazott megrendelés lépései](beagyazott-megrendeles-lepesei.md) - *https://unas.hu/tudastar/design/beagyazott-megrendeles-lepesei*
434. [Beágyazott okoskereső](beagyazott-okoskereso.md) - *https://unas.hu/tudastar/design/beagyazott-okoskereso*
435. [Beágyazott oldalcím](beagyazott-oldalcim.md) - *https://unas.hu/tudastar/design/beagyazott-oldalcim*
436. [Beágyazott összehasonlítás](beagyazott-osszehasonlitas.md) - *https://unas.hu/tudastar/design/beagyazott-osszehasonlitas*
437. [Beágyazott plusz menüpontok](beagyazott-plusz-menupontok.md) - *https://unas.hu/tudastar/design/beagyazott-plusz-menupontok*
438. [Beágyazott részletes keresés űrlap](beagyazott-reszletes-kereses-urlap.md) - *https://unas.hu/tudastar/design/beagyazott-reszletes-kereses-urlap*
439. [Beágyazott termék lista](beagyazott-termek-lista.md) - *https://unas.hu/tudastar/design/beagyazott-termek-lista*
440. [Beágyazott termék lista - ajánló](beagyazott-termek-lista-ajanlo.md) - *https://unas.hu/tudastar/design/beagyazott-termek-lista-ajanlo*
441. [Beágyazott termék lista - csomagajánlat](beagyazott-termek-lista-csomagajanlat.md) - *https://unas.hu/tudastar/design/beagyazott-termek-lista-csomagajanlat*
442. [Beágyazott termék lista - egyszerűsített](beagyazott-termek-lista-egyszerusitett.md) - *https://unas.hu/tudastar/design/beagyazott-termek-lista-egyszerusitett*
443. [Beágyazott termék lista - email](beagyazott-termek-lista-email.md) - *https://unas.hu/tudastar/design/beagyazott-termek-lista-email*
444. [Beágyazott termék lista - marketing célú](beagyazott-termek-lista-marketing-celu.md) - *https://unas.hu/tudastar/design/beagyazott-termek-lista-marketing-celu*
445. [Beágyazott termék lista - marketing célú felugró](beagyazott-termek-lista-marketing-celu-felugro.md) - *https://unas.hu/tudastar/design/beagyazott-termek-lista-marketing-celu-felugro*
446. [Módosítható elemek](modosithato-elemek.md) - *https://unas.hu/tudastar/design/modosithato-elemek*
447. [Beállítások, változók](beallitasok-valtozok.md) - *https://unas.hu/tudastar/design/beallitasok-valtozok*
448. [Back-end változók](back-end-valtozok.md) - *https://unas.hu/tudastar/design/back-end-valtozok*
449. [Design beállítások](design-beallitasok.md) - *https://unas.hu/tudastar/design/design-beallitasok*
450. [Stílus lapok](stilus-lapok.md) - *https://unas.hu/tudastar/design/stilus-lapok*
451. [JavaScript API](javascript-api.md) - *https://unas.hu/tudastar/design/js-api*
452. [Kosár](kosar.md) - *https://unas.hu/tudastar/design/js-api-cart*
453. [getCart kérés](getcart-keres.md) - *https://unas.hu/tudastar/design/js-api-cart-request*
454. [getCart válasz](getcart-valasz.md) - *https://unas.hu/tudastar/design/js-api-cart-response*
455. [Megrendelés](megrendeles.md) - *https://unas.hu/tudastar/design/js-api-order*
456. [getOrder kérés](getorder-keres.md) - *https://unas.hu/tudastar/design/js-api-order-request*
457. [getOrder válasz](getorder-valasz.md) - *https://unas.hu/tudastar/design/js-api-order-response*
458. [Termék](termek.md) - *https://unas.hu/tudastar/design/js-api-product*
459. [getProduct kérés](getproduct-keres.md) - *https://unas.hu/tudastar/design/js-api-product-request*
460. [getProduct válasz](getproduct-valasz.md) - *https://unas.hu/tudastar/design/js-api-product-response*
461. [Vásárló](vasarlo.md) - *https://unas.hu/tudastar/design/js-api-customer*
462. [getCustomer kérés](getcustomer-keres.md) - *https://unas.hu/tudastar/design/js-api-customer-request*
463. [getCustomer válasz](getcustomer-valasz.md) - *https://unas.hu/tudastar/design/js-api-customer-response*
464. [Webáruház](webaruhaz.md) - *https://unas.hu/tudastar/design/js-api-shop*
465. [getShop kérés](getshop-keres.md) - *https://unas.hu/tudastar/design/js-api-shop-request*
466. [getShop válasz](getshop-valasz.md) - *https://unas.hu/tudastar/design/js-api-shop-response*
467. [Így készíts egyedi kinézetet](igy-keszits-egyedi-kinezetet.md) - *https://unas.hu/tudastar/design/igy-keszits-egyedi-kinezetet*
468. [Sablonszerkesztő](sablonszerkeszto.md) - *https://unas.hu/tudastar/design/sablonszerkeszto*
469. [Tesztáruház nyitás](tesztaruhaz-nyitas.md) - *https://unas.hu/tudastar/rendeles/tesztaruhaz-nyitas*
470. [Webáruház előfizetés](webaruhaz-elofizetes.md) - *https://unas.hu/tudastar/rendeles/webaruhaz-elofizetes*
471. [Domain, webtárhely rendelés](domain-webtarhely-rendeles.md) - *https://unas.hu/tudastar/rendeles/domain-webtarhely-rendeles*
472. [SSL tanúsítvány rendelés](ssl-tanusitvany-rendeles.md) - *https://unas.hu/tudastar/rendeles/ssl-tanusitvany-rendeles*
473. [Kezdőlap](kezdolap.md) - *https://unas.hu/tudastar/ugyfelfiok/ugyfelfiok-kezdolap*
474. [Pénzügyek](penzugyek.md) - *https://unas.hu/tudastar/ugyfelfiok/penzugyek*
475. [Szolgáltatások](szolgaltatasok.md) - *https://unas.hu/tudastar/ugyfelfiok/szolgaltatasok*
476. [Domain beállítások](domain-beallitasok.md) - *https://unas.hu/tudastar/ugyfelfiok/domain-beallitasok*
477. [Egyéb](egyeb.md) - *https://unas.hu/tudastar/ugyfelfiok/egyeb*
478. [Partnerprogram](partnerprogram.md) - *https://unas.hu/tudastar/ugyfelfiok/partnerprogram*
479. [Kezdőlap](kezdolap.md) - *https://unas.hu/tudastar/hosting/webtarhely-kezdolap*
480. [Domain](domain.md) - *https://unas.hu/tudastar/hosting/domain*
481. [Domain, Alias](domain-alias.md) - *https://unas.hu/tudastar/hosting/domain-alias*
482. [Aldomain](aldomain.md) - *https://unas.hu/tudastar/hosting/aldomain*
483. [DNS zóna módosítás](dns-zona-modositas.md) - *https://unas.hu/tudastar/hosting/dns-zona-modositas*
484. [SSL beállítás](ssl-beallitas.md) - *https://unas.hu/tudastar/hosting/ssl-beallitas*
485. [Átirányítás](atiranyitas.md) - *https://unas.hu/tudastar/hosting/atiranyitas*
486. [Email](email.md) - *https://unas.hu/tudastar/hosting/email*
487. [Email fiók](email-fiok.md) - *https://unas.hu/tudastar/hosting/email-fiok*
488. [Email továbbító](email-tovabbito.md) - *https://unas.hu/tudastar/hosting/email-tovabbito*
489. [Gyűjtő email cím](gyujto-email-cim.md) - *https://unas.hu/tudastar/hosting/gyujto-email-cim*
490. [Email szűrés](email-szures.md) - *https://unas.hu/tudastar/hosting/email-szures*
491. [WebMail](webmail.md) - *https://unas.hu/tudastar/hosting/webmail*
492. [FTP](ftp.md) - *https://unas.hu/tudastar/hosting/ftp*
493. [Adatbázis](adatbazis.md) - *https://unas.hu/tudastar/hosting/adatbazis*
494. [MySQL felhasználó](mysql-felhasznalo.md) - *https://unas.hu/tudastar/hosting/mysql-felhasznalo*
495. [MySQL adatbázis](mysql-adatbazis.md) - *https://unas.hu/tudastar/hosting/mysql-adatbazis*
496. [PHPMyAdmin](phpmyadmin.md) - *https://unas.hu/tudastar/hosting/phpmyadmin*
497. [Naplózás](naplozas.md) - *https://unas.hu/tudastar/hosting/naplozas*
498. [Látogatási statisztika](latogatasi-statisztika.md) - *https://unas.hu/tudastar/hosting/latogatasi-statisztika*
499. [Admin napló](admin-naplo.md) - *https://unas.hu/tudastar/hosting/admin-naplo*
500. [Webszerver napló](webszerver-naplo.md) - *https://unas.hu/tudastar/hosting/webserver-naplo*

## 🚀 Quick Start

### Basic API Call Structure

```bash
curl -X POST "https://api.unas.eu/shop/getProduct" \
  -H "Content-Type: application/xml" \
  -d "<?xml version='1.0' encoding='UTF-8'?>
      <Products>
        <Product>
          <Id>123</Id>
        </Product>
      </Products>"
```

### Authentication

#### API Key Method (Recommended)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Auth>
  <ApiKey>your-api-key-here</ApiKey>
</Auth>
```

#### Username Method
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Auth>
  <Username>your-username</Username>
  <Password>your-password</Password>
</Auth>
```

## 🔗 Main API Endpoints

| Endpoint | Purpose | Rate Limit (Premium) | Rate Limit (VIP) |
|----------|---------|---------------------|------------------|
| `getProduct` | Retrieve product data | 1000/hour | 3000/hour |
| `setProduct` | Create/update products | 1000/hour | 3000/hour |
| `getCategory` | Retrieve categories | 1000/hour | 3000/hour |
| `setCategory` | Create/update categories | 1000/hour | 3000/hour |
| `getOrder` | Retrieve orders | 1000/hour | 3000/hour |
| `setOrder` | Create/update orders | 1000/hour | 3000/hour |
| `getPage` | Retrieve pages/menus | 30/hour | 90/hour |
| `setPage` | Create/update pages | 30/hour | 90/hour |

## 💡 Usage Examples

### Retrieve Product Information
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Products>
  <Product>
    <Sku>PRODUCT-001</Sku>
  </Product>
</Products>
```

### Create New Product
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Products>
  <Product>
    <Action>add</Action>
    <Sku>NEW-PRODUCT-001</Sku>
    <Name><![CDATA[New Product Name]]></Name>
    <Price>29.99</Price>
    <Stock>100</Stock>
  </Product>
</Products>
```

## ⚠️ Important Notes

1. **XML Processing**: The API processes XML nodes sequentially. If an error occurs, processing stops and subsequent entities are not processed.

2. **Node Behavior**: 
   - Missing nodes = no modification
   - Empty nodes = delete existing value
   - Some exceptions to this rule exist

3. **Rate Limits**: Different endpoints have different limits for Premium vs VIP users

4. **Error Handling**: Failed requests return HTTP 400 with XML error response

## 🛠️ Development Tools

- **API Log**: Available in admin panel under Marketing / Statistics / API Log
- **Webhook Support**: Automated processes can send webhooks to external systems
- **HMAC Verification**: Webhook authenticity verification available

## 📖 Additional Resources

- [Official UNAS API Documentation](https://unas.hu/tudastar/api)
- [UNAS Admin Documentation](https://unas.hu/tudastar/admin)
- [UNAS Design Documentation](https://unas.hu/tudastar/design)

## 📅 Documentation Info

- **Crawled**: 2025-09-17T08:17:01.518Z
- **Total Pages**: 500
- **Source**: https://unas.hu/tudastar/api
- **Language**: Hungarian (original)

---

*This documentation is an organized compilation of the official UNAS API documentation. For the most up-to-date information, please refer to the official source.*
