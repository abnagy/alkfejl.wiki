# Alkalmazások fejlesztése 2. beadandó

## 0. Leírás

Az alkalmazás egy család pénzügyeit tudja kezelni. A bevételek és kiadások összességét lehet kezelni az alkalmazásban kategóriák szerint minden családtag számára.

## 1. Követelményanalízis

### 1.1 Követelmények

- funkcionális:
  - lehet regisztrálni és bejelentkezni, különböző szerepkörönként
  - lehet tagokat hozzáadni/törölni/szerkeszteni a családhoz
  - lehet termékenként/családtagonként listázni
  - lehet a kiadásokat/keresetet hozzáadni/törölni/szerkeszteni
  - bevételeket es kiadásokat lehet kategorizalni pl. Bevétel: fizetés, zsebpénz. Kiadás: rezsi, élelmiszer
- nem funkcionális:
  - legyen felhasználóbarát, egyszerűen kezelhető
  - jelszóval védett felhasználói felület

### 1.2 Szerepkörök

- családfő/admin:
  - látja az összes felhasználó bevételeit és kiadásait
  - tudja módosítani az összes felhasználó bevételeit és kiadásait
  - adhat hozzá új tpusokat, üzeneteket
- családtag/felhasználó:
  - látja a saját bevételeit és kiadásait
  - módosíthatja a saját bevételeit és kiadásait
  - a többi felhasználó bevételeit és kiadásait nem láthatja és nem módosíthatja
  - adhat hozzá új típusokat, üzeneteket

### 1.3 Szakfogalmak

- fizetés: rendszeres munkahelyen megkeresett pénzösszeg
- zsebpénz: rendszeres családon belül cserélt pénzösszeg
- ajándék: családon belülről vagy családon kívülről származó nem rendszeres bevétel vagy kiadás
- kiadás/kereset: negatív vagy pozitív pénzmozgás egy adott felhasználónál
- családfő: a család azon tagja, aki a pénzügyeket kezeli és hozzáférése van minden felhasználó tanzakcióihoz
- családtagok: a család azon tagjai, akik nem családfő szerepkörben vannak, tehát nem férnek hozzá más felhasználók tanzakcióihoz

## 2. Fejlesztői környezet és használt technológiák

- NetBeans használata
- h2 adat-báziskezelő rendszer
- Java Spring Boot technológia használata
- MVC modell
- REST API
- authorizált végpontokkal

## 3. Adatbázis-terv

### 3.1 Adatbázis-táblák

- Transaction
- User
- Type
- Message

### 3.2 UML-diagram

![UML Diagram](https://github.com/abnagy/alkfejl/blob/master/uml.png)

## 4. Tervezés

### 4.1 Oldaltérkép

1. Bejelentkezés
2. Bejelentkezett adminisztrátor funkciói
  - Összes tranzakció megtekintése
  - Tranzakciók módosítása
  - Tranzakciók törlése
  - Tranzakció felvétele
3. Bejelentkezett felhasználó funkciói
  - Saját tranzakciók megtekintése
  - Saját tranzakciók módosítása
  - Saját tranzakciók törlése
  - Saját tranzakciók felvétele
(Minden felhasználó és adminisztrátor az új tranzakciók felvételekor fel tud venni új típusokat, üzeneteket.)

### 4.2 Végpontok

- **GET/** Főoldal
- **GET/** 