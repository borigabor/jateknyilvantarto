Játéknyilvántartó és -értékelő webalkalmazás

A projekt bemutatása

A projekt egy React és Spring Boot technológiákkal fejlesztett játéknyilvántartó és -értékelő webalkalmazás. A felhasználók megtekinthetik a nyilvántartott játékokat, kedvencekhez adhatják azokat, valamint 1–5 közötti értékelést adhatnak nekik.

Az alkalmazás regisztrációt, bejelentkezést és szerepköralapú jogosultságkezelést biztosít. Az adminisztrátorok új játékokat vehetnek fel, illetve módosíthatják és törölhetik a meglévő bejegyzéseket.

Felhasznált technológiák

Frontend: React

Backend: Java 17, Spring Boot 3.5.3

Adatbázis: MySQL 8.3

Adatkezelés: Spring Data JPA, Hibernate

Hitelesítés: Spring Security, JWT

Konténerizáció: Docker, Docker Compose

A projekt felépítése

game-library-frontend/ – React frontend alkalmazás

spring-react-game-crud-v2-main/ – Spring Boot backend alkalmazás

Szükséges előfeltételek

A projekt futtatásához az alábbi eszközök szükségesek:

Java Development Kit (JDK) 17

Node.js és npm

Docker Desktop

MySQL 8.3 (a projekt Docker-konfigurációján keresztül indítható)

Adatbázis indítása

A backend könyvtárában található docker-compose.yml fájl segítségével indítható el a MySQL-adatbázis.

A projekt gyökérkönyvtárából a backend mappájába kell lépni:

cd spring-react-game-crud-v2-main

Ezután az adatbázis indítása:

docker compose up -d

A konfiguráció alapján az adatbázis neve gamedb, a MySQL külső portja 3307.

Az Adminer adatbázis-kezelő a következő címen érhető el:

http://localhost:8081

Backend konfigurációja és indítása

A backend konfigurációját az application.properties fájl tartalmazza.

Az adatbázis és a JWT működéséhez szükséges érzékeny értékeket környezeti változókon keresztül kell megadni:

Környezeti változó

Leírás

DB_USERNAME

MySQL felhasználónév

DB_PASSWORD

MySQL jelszó

JWT_SECRET

A JWT-tokenek aláírásához használt Base64-kulcs

A JWT-kulcsnak megfelelő hosszúságú, véletlenszerűen generált kulcsnak kell lennie. A titkos értékeket nem szabad a verziókezelő rendszerbe feltölteni.

A backend az IntelliJ IDEA fejlesztőkörnyezetből a Spring Boot alkalmazás indításával futtatható.

Frontend telepítése és indítása

A frontend könyvtárába lépve az alábbi parancsokkal telepíthetők a szükséges függőségek:

cd game-library-frontend
npm install

A fejlesztői szerver indítása:

npm start

A frontend alapértelmezés szerint a következő címen érhető el:

http://localhost:3000

Főbb funkciók

Felhasználói regisztráció és bejelentkezés

JWT-alapú hitelesítés

ADMIN és USER szerepkörök elkülönítése

Játékok listázása és keresése

Kedvenc játékok kezelése

Játékok értékelése 1–5 közötti skálán

Adminisztrátori játékkezelés

Felhasználónként elkülönített kedvencek és értékelések

Biztonsági megjegyzések

A jelszavak BCrypt algoritmussal hashelt formában kerülnek tárolásra. A hitelesítés JWT-tokenek segítségével történik.
