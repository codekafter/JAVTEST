# Island Hopper 🚤🌊🏝️

Κοινό αποθετήριο για το **Maven multi-module** project:
- `client/` — Μέρος Α: Island Hopper Client (lib)
- `app/` — Μέρος Β: Island Hopper App (GUI)

---

## 1. Δομή project

```text
island-hopper/
├── pom.xml                       
├── .mvn/wrapper/                 
├── mvnw                          
├── mvnw.cmd                      
├── .gitignore
├── .gitattributes
├── README.md
├── client/                       # Μέρος Α: Island Hopper Client
│   ├── pom.xml
│   └── src/
│       ├── main/java/islandhopper/client/
│       │   ├── IslandHopperClient.java
│       │   ├── config/HopperConfig.java
│       │   ├── cache/HarborCacheMap.java
│       │   ├── exception/IslandHopperK7Exception.java
│       │   └── model/
│       ├── main/resources/
│       └── test/java/
└── app/                          # Μέρος Β: Island Hopper App
    ├── pom.xml                   # Εξάρτηση στο client
    └── src/
        ├── main/java/islandhopper/app/
        ├── main/resources/
        └── test/java/
```

---

## 2. Τι αρχεία/εργαλεία χρειαζόμαστε για να ξεκινήσουμε

- **JDK** (ίδια έκδοση σε όλα τα μέλη της ομάδας) & **Maven Wrapper** (`./mvnw` / `mvnw.cmd`).
  - Προσθήκη Maven Wrapper (το κάνει 1 άτομο μία φορά, αν έχει τοπικά Maven):
    ```bash
    mvn wrapper:wrapper
    ```
  - Εκτέλεση χωρίς τοπικό Maven:
    - Linux/macOS: `./mvnw -pl client clean install` και `./mvnw test`
    - Windows (PowerShell): `.\mvnw.cmd -pl client clean install` και `.\mvnw.cmd test`
- **Docker** (για το τοπικό API της εκφώνησης).
- **Κοινός ΑΜ μέλους (`ME26...`)** για το API ώστε όλοι να βλέπετε τα ίδια δεδομένα/κρατήσεις.
- **ΔΕΝ μπαίνουν στο Git:** `target/`, `.m2/`, `.git/`, `.idea/`, `*.iml`, `.project`, `.classpath`, `.settings/`, `.jar`, `.env` με μυστικά ή bearer tokens.

---

## 3. Βασικές εντολές & Config

### Σήκωμα API με Docker
```bash
docker run --rm -p 127.0.0.1:8080:8080 amenychtas/island-hopper-api:v1.0.5
```

### Build & εγκατάσταση του `client` στο τοπικό repo
```bash
./mvnw -pl client clean install
```

### Εκτέλεση tests
```bash
./mvnw test
```

### Config / `baseUrl` (χωρίς αλλαγή κώδικα)
Σειρά προτεραιότητας: `-Dislandhopper.baseUrl` → `ISLAND_HOPPER_BASE_URL` → `http://127.0.0.1:8080`.

- **Linux:**
  ```bash
  ISLAND_HOPPER_BASE_URL=http://127.0.0.1:8080 ./mvnw test
  ```
- **Windows:**
  ```powershell
  $env:ISLAND_HOPPER_BASE_URL="http://127.0.0.1:8080"; .\mvnw.cmd test
  ```
- **Override από γραμμή εντολών:**
  ```bash
  ./mvnw test -Dislandhopper.baseUrl=https://islandhopperapi.menychtas.com
  ```

---

## 4. Τι κάνουμε όταν λείπει κάτι ή θέλουμε Update

- **Μετά από `git pull` (νέες κλάσεις / αλλαγές στο `client`):**
  1. Τρέχετε `./mvnw -pl client clean install` (ή `.\mvnw.cmd -pl client clean install` στα Windows).
  2. **IntelliJ (Linux):** *Maven → Reload All Maven Projects*.
  3. **Eclipse (Windows):** *Right click → Maven → Update Project...* (με *Force Update* αν κολλάει).
- **Αν το Eclipse δεν βλέπει modules / σφάλμα classpath:** *Project → Clean...* και ξανά *Maven → Update Project*.
- **Αν λείπει dependency / offline cache:** Ελέγξτε σύνδεση/mirror ή αν έχετε τρέξει τοπικά το `client` install.
- **Αν μπήκε κατά λάθος `target/` ή αρχείο IDE στο Git:**
  ```bash
  git rm -r --cached target/ .idea/ .project .classpath .settings/ 2>/dev/null || true
  ```
