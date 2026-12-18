# MedCare System

**MedCare System** este o aplicație desktop în **Java 21** și **JavaFX 21** pentru managementul unei clinici medicale multi-disciplinare. Aplicația oferă un **portal dual** (pentru **Pacient** și pentru **Medic**), persistență relațională în **SQLite**, generare de documente medicale **PDF** și un **asistent virtual AI** integrat cu **Google Gemini API**.

---

## Funcționalități principale

### 1. Autentificare cu două roluri
La pornire, aplicația afișează un ecran de autentificare cu două moduri de acces:
* **Portal Pacient:** autentificare pe baza **CNP-ului** (13 cifre) înregistrat în baza de date.
* **Acces Medic:** autentificare cu parolă de administrator (implicită pentru demo: `admin123`).

### 2. Portalul Pacientului
Interfață simplificată, organizată în 3 tab-uri:
* **Programare Nouă (Calendar interactiv):**
  * selectarea **specializării medicale** (*Medicină Generală*, *Cardiologie*, *Dermatologie*, *ORL*, *Neurologie*, *Analize Laborator*);
  * alegerea zilei dintr-un **`DatePicker`** care blochează automat zilele din trecut și weekend-urile;
  * afișarea intervalelor orare (`09:00`–`12:00`, `14:00`–`17:00`) cu **filtrare în timp real**: sloturile deja rezervate pe acea specializare și zi apar dezactivate (`Ocupat`).
* **Dosarul Meu & Programări:**
  * vizualizarea propriilor programări și posibilitatea de **anulare** pentru cele confirmate;
  * consultarea istoricului medical (mod *read-only*, fără drepturi de modificare);
  * descărcarea documentelor în format **PDF**: *Fișă Medicală*, *Rețetă* și *Scrisoare Medicală*.
* **Asistent Virtual AI (`AiPatientAssistant`):**
  * chat integrat cu **Google Gemini API** (`gemini-3.5-flash-lite`), care ține cont de istoricul medical deja înregistrat al pacientului (diagnostice, tratamente prescrise, observații);
  * include butoane rapide pentru întrebări frecvente (*ultimul tratament*, *pregătire analize*, *program și specialități*);
  * afișează un avertisment clar că informațiile sunt orientative și nu înlocuiesc consultul medical;
  * dispune de **fallback offline** automat dacă nu există cheie API sau conexiune la internet.

### 3. Panoul Medicului
Destinat administrării complete a clinicii, împărțit în 3 tab-uri:
* **Pacienți & Fișe Medicale:**
  * operații **CRUD** complete pentru pacienți (cu validare pentru CNP unic de 13 cifre și telefon de 10 cifre);
  * căutare instantă după nume, prenume sau CNP;
  * gestionarea istoricului de consultații (adăugare, editare, ștergere);
  * eliberare de documente **PDF** în format A4: *Fișă Medicală*, *Rețetă*, *Scrisoare Medicală* și *Bilet de Trimitere*.
* **Gestiune Programări:**
  * adăugare, editare/reprogramare, anulare și ștergere programări;
  * filtrare după status (*Toate*, *Confirmata*, *Finalizata*, *Anulata*);
  * validare automată a formatului `dd-mm-yyyy hh:mm`, blocarea datelor din trecut și prevenirea suprapunerilor pe aceeași specializare.
* **Dashboard & Statistici:**
  * carduri KPI (*Total Pacienți*, *Consultații Efectuate*, *Programări Confirmate*);
  * grafic interactiv **`PieChart`** cu distribuția programărilor pe statusuri.

---

## Arhitectură și tehnologii

* **Limbaj & UI:** Java 21, JavaFX 21
* **Bază de date:** SQLite (`medcare.db`) via JDBC, cu `PRAGMA foreign_keys = ON`, ștergere în cascadă (`ON DELETE CASCADE`) și migrare automată pentru coloana `specializare`
* **Documente PDF:** OpenPDF
* **AI Integration:** Google Gemini API (`gemini-3.5-flash-lite`) via `java.net.http.HttpClient`
* **Build & Testare:** Maven, JUnit 5

### Structura pachetelor
```text
src/main/java/
├── model/        # Entitati: Pacient, Consultatie, Programare
├── repository/   # Persistenta: IRepository, DatabaseRepository (SQLite)
├── service/      # Logica: CabinetManager, PdfExporter, AiPatientAssistant
└── gui/          # Interfata JavaFX: MedCareApp
```

---

## Rulare și testare

```powershell
# Rulare teste unitare
./mvnw test

# Pornire aplicatie JavaFX
./mvnw javafx:run

# Generare documentatie Javadoc in folderul docs/
javadoc -d docs -sourcepath src/main/java gui model repository service
```

### Date de acces demo
* **Medic:** parola `admin123`
* **Pacient:** orice CNP existent în baza de date `medcare.db` (de ex. `2910142392412` sau `1231231231231`)