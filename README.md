# Island Hopper (2627) — Οδηγός Ομάδας

Κοινό αποθετήριο για το **Maven multi-module** project:
- `client/` — Μέρος Α: Island Hopper Client (βιβλιοθήκη)
- `app/` — Μέρος Β: Island Hopper App (εφαρμογή / GUI / CLI)

---

## 1. Δομή project (Tree)

```text
island-hopper/
├── pom.xml                       # Root POM (packaging: pom, modules: client, app)
├── .gitignore
├── .gitattributes
├── README.md
├── client/                       # Μέρος Α: Island Hopper Client
│   ├── pom.xml
│   └── src/
│       ├── main/java/gr/unipi/ds/islandhopper/client/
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
        ├── main/java/gr/unipi/ds/islandhopper/app/
        ├── main/resources/
        └── test/java/
```

---

## 2. Τι αρχεία/εργαλεία χρειαζόμαστε για να ξεκινήσουμε

- **JDK** (ίδια έκδοση σε όλα τα μέλη της ομάδας) & **Maven** (ή Maven Wrapper `./mvnw` / `mvnw.cmd` αν το προσθέσετε).
- **Docker** (για το τοπικό API της εκφώνησης).
- **Κοινός ΑΜ μέλους (`ME26...`)** για το API ώστε όλοι να βλέπετε τα ίδια δεδομένα/κρατήσεις.
- **Δεν μπαίνουν στο Git:** `target/`, `.m2/`, `.git/`, `.idea/`, `*.iml`, `.project`, `.classpath`, `.settings/`, `.jar`, `.env` με μυστικά ή bearer tokens.

---

## 3. Βασικές εντολές & Config (Linux & Windows)

### Σήκωμα API (Docker)
```bash
docker run --rm -p 127.0.0.1:8080:8080 amenychtas/island-hopper-api:v1.0.5
```

### Build & εγκατάσταση του `client` στο τοπικό repo
```bash
mvn -pl client clean install
```

### Εκτέλεση tests
```bash
mvn test
```

### Config / `baseUrl` (χωρίς αλλαγή κώδικα)
Σειρά προτεραιότητας: `-Dislandhopper.baseUrl` → `ISLAND_HOPPER_BASE_URL` → `http://127.0.0.1:8080`.

- **Linux / macOS:**
  ```bash
  ISLAND_HOPPER_BASE_URL=[http://127.0.0.1:8080](http://127.0.0.1:8080) mvn test
  ```
- **Windows (PowerShell):**
  ```powershell
  $env:ISLAND_HOPPER_BASE_URL="[http://127.0.0.1:8080](http://127.0.0.1:8080)"; mvn test
  ```
- **Override από γραμμή εντολών:**
  ```bash
  mvn test -Dislandhopper.baseUrl=[https://islandhopperapi.menychtas.com](https://islandhopperapi.menychtas.com)
  ```

---

## 4. Τι κάνουμε όταν λείπει κάτι ή θέλουμε Update

- **Μετά από `git pull` (νέες κλάσεις / αλλαγές στο `client`):**
  1. Τρέχετε `mvn -pl client clean install` (ή `mvn clean install`).
  2. **IntelliJ (Linux):** *Maven → Reload All Maven Projects*.
  3. **Eclipse (Windows):** *Right click → Maven → Update Project...* (με *Force Update* αν κολλάει).
- **Αν το Eclipse δεν βλέπει modules / σφάλμα classpath:** *Project → Clean...* και ξανά *Maven → Update Project*.
- **Αν λείπει dependency / offline cache:** Ελέγξτε σύνδεση/mirror ή αν έχετε τρέξει τοπικά το `client` install.
- **Αν μπήκε κατά λάθος `target/` ή αρχείο IDE στο Git:**
  ```bash
  git rm -r --cached target/ .idea/ .project .classpath .settings/ 2>/dev/null || true
  ```

---

## 5. Συνεργασία & Παράδοση (αζήμιωτο checklist)

- **GitHub:** Ένα κοινό repo (Organization ή Collaborators), δουλειά σε branches (`feat/...`) και PRs προς το `main`. Κάθε μέλος κάνει commits με τον δικό του λογαριασμό.
- **Προσωπικό «αζήμιωτο» / ασφάλεια:** Μην κάνετε commit tokens ή τοπικά αρχεία κρατήσεων (`hopper_trips_k27.json` αν περιέχει ευαίσθητα/τοπικά δεδομένα) στο repo.
- **Zip παράδοσης (Eclipse Archive File):** `ΑΜ1_ΑΜ2.zip` (ή με όλα τα ΑΜ της ομάδας) **χωρίς** `target/`, `.git/`, αρχεία IDE ή `.jar` — το στέλνει **ένας** εκπρόσωπος στο Λεύκιππος, μαζί με την αναφορά.
