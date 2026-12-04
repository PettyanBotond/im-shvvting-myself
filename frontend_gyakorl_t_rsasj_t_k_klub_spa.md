# Órai Gyakorló Feladatsor: Vue.js Frontend (Options API + Tailwind CSS)

* **Téma:** Társasjáték Klub Nyilvántartó (SPA)
* **Rendelkezésre álló idő:** 45 perc
* **Összpontszám:** 50 pont (+ 10 bónusz pont)

---

## Kiinduló projekt és a feladat leírása

A gyakorláshoz kapsz egy előkészített **Vue.js** kezdő projektet, amelyben a **Tailwind CSS** és minden szükséges csomag már telepítve és beállítva rendelkezésre áll. **Új csomagokat nem kell telepítened!**

Készíts egy egyoldalas webalkalmazást (SPA) **Vue.js (Options API)** használatával, amely a korábban elkészített **Express + Drizzle + MySQL** backend API-val (`http://localhost:3000/api/games`) kommunikál!

A felület megjelenését **Tailwind CSS** segítségével kell elkészítened úgy, hogy az **pixel pontosan megegyezzen** a kiadott vizuális tervvel (`tarsasjatek_design.html`).

Minden társasjáték objektum mezői:
* `id`: egész szám
* `title`: szöveg (a társasjáték címe)
* `category`: szöveg (a játék kategóriája)
* `image`: szöveg (a játék dobozképének URL címe)
* `isAvailable`: logikai érték (`true` / `false`)

---

## Követelmények és részletes pontozás

### 1. Állapotkezelés és API kommunikáció (14 pont)
* Szükséges reaktív állapotok definiálása (`games` lista, `newGame` űrlap objektum, hibaüzenet tároló). **(2 pont)**
* **Read (`GET /api/games`):** Az oldal betöltésekor (`mounted`) az összes társasjáték lekérése az API-tól és a válaszból a lista betöltése. **(4 pont)**
* **Create (`POST /api/games`):** Az űrlap beküldésekor az új játék elküldése JSON formátumban a backend felé, majd sikeres válasz esetén a lista frissítése és az űrlap kiürítése. **(4 pont)**
* **Delete (`DELETE /api/games/:id`):** A törlés gombra kattintva törlési kérés küldése az API felé, majd sikeres törlés esetén a lista azonnali frissítése a felületen. **(4 pont)**

### 2. Táblázatos megjelenítés és interakciók (10 pont)
* Az adatok megjelenítése kötelezően HTML táblázatban (`<table>`, `<thead>`, `<tbody>`), a sorok dinamikus generálása egyedi kulccsal. **(3 pont)**
* Minden adat külön oszlopban jelenik meg (`id`, borító, cím, kategória, állapot ember által olvasható formában – „Elérhető” / „Kölcsönözve” –, művelet). **(2 pont)**
* A játék képe `<img>` elemként jelenik meg megfelelő `alt` szöveggel és a terv szerinti méretezéssel. **(2 pont)**
* Az űrlap összes mezőjénél kétirányú adatkötés beállítása és az űrlap beküldésének oldal-újratöltés nélküli kezelése. **(3 pont)**

### 3. Kétszintű validáció (6 pont)
* **HTML oldali validáció:** A kötelező szöveges mezők (cím, kategória, kép URL) megjelölése `required` attribútummal. **(2 pont)**
* **Vue (JavaScript) oldali validáció:** A mentést végző metódusban ellenőrzés, amely megakadályozza a hiányos vagy csak szóközökből álló adatok elküldését az API-nak. **(2 pont)**
* **Hibajelzés:** Sikertelen validáció vagy API hiba esetén tájékoztató hibaüzenet megjelenítése a felületen. **(2 pont)**

### 4. Statisztika – Számított tulajdonság (6 pont)
* Számított (`computed`) tulajdonság létrehozása az elérhető (`isAvailable === true`) társasjátékok darabszámának dinamikus kiszámítására. **(4 pont)**
* Az összes játék darabszámának és az elérhető játékok számának megjelenítése a fejléc melletti statisztikai kártyákon (amelyek minden módosításkor automatikusan frissülnek). **(2 pont)**

### 5. Pixel pontos design lemásolása Tailwind CSS-sel (14 pont)
* Az oldal háttérszínének, maximális szélességének, középre igazításának és térközeinek pontos követése. **(2 pont)**
* A fejléc (ikonos jelvény, cím, alcím) és a két statisztikai kártya pontos reprodukálása (színek, keretek, árnyékok, betűméretek). **(3 pont)**
* Az „Új társasjáték felvétele” űrlap kártya (rácsos elrendezés, beviteli mezők stílusa, fókusz állapot, jelölőnégyzet, elsődleges borostyánsárga gomb) pontos lemásolása. **(4 pont)**
* A táblázat kártya vizuális kialakítása (fejléc stílusa, elválasztó vonalak, sorok `hover` hatása, lekerekített kép-bélyegképek, színes állapot-jelvények és a törlés gomb megjelenése). **(5 pont)**

---

### Szorgalmi / Bónusz feladat (10 pont)

#### Keresés / Szűrés funkció
* A tervben szereplő keresőmező elhelyezése a táblázat fejlécében és összekötése egy reaktív változóval. **(2 pont)**
* Egy újabb számított (`computed`) tulajdonság létrehozása a játéklista szűrésére. **(2 pont)**
* Kis- és nagybetűktől független keresés megvalósítása a játék címe és/vagy kategóriája alapján. **(4 pont)**
* Üres találati lista esetén tájékoztató üzenet megjelenítése a táblázatban. **(2 pont)**

---

## Tesztadatok az űrlap kipróbálásához

**1. új játék (elérhető):**
* **Cím:** `Ticket to Ride`
* **Kategória:** `Családi`
* **Kép URL:** `https://placehold.co/150x150/dc2626/ffffff?text=Ticket`
* **Elérhető:** Igen (`true`)

**2. új játék (kölcsönözve):**
* **Cím:** `Terraforming Mars`
* **Kategória:** `Stratégiai`
* **Kép URL:** `https://placehold.co/150x150/ea580c/ffffff?text=Mars`
* **Elérhető:** Nem (`false`)

---

## Értékelési útmutató (önellenőrzéshez)

| Pontszám | Érdemjegy |
| :--- | :--- |
| 0 – 19 pont | Elégtelen (1) |
| 20 – 27 pont | Elégséges (2) |
| 28 – 35 pont | Közepes (3) |
| 36 – 43 pont | Jó (4) |
| 44 – 50 pont | Jeles (5) |

*\* A bónusz pontokkal a maximális pontszám fölé is lehet menni, ez kompenzálhatja az esetleges hibákat a kötelező részekben.*