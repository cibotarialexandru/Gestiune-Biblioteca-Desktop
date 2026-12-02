# Gestiune-Biblioteca-Desktop

Prototip interactiv și documentație tehnică pentru aplicația desktop **„Gestionarea unei biblioteci”**, destinată evidenței fondului de carte, căutării/filtrării, înregistrării cărților noi și gestionării împrumuturilor și retururilor.

## Prototip Figma
- **Link prototip interactiv:** [Deschide prototipul în Figma]([LIEN_PROTOTIP_FIGMA])
- **Ecrane principale incluse:**
  - Meniu principal (`Biblioteca`, `Catalog`, `Împrumut`, `Împrumută/ Returnează`)
  - Catalog principal al cărților (cu zonă de filtrare/căutare)
  - Fereastră modală pentru înregistrarea unei cărți noi
  - Ecran / fereastră pentru înregistrarea unui împrumut sau retur

## Arhitectura modulară
Aplicația este organizată pe trei straturi distincte pentru a separa responsabilitățile și a facilita mentenanța și extinderea:

1. **Interfața grafică (UI / Presentation Layer):**
   - Gestionează ecranele, meniurile, câmpurile de căutare/filtrare, ferestrele modale și formularele de împrumut/retur.
   - Preia acțiunile utilizatorului și afișează rezultatele primite de la stratul de logică, fără a conține reguli de stocare directă.
2. **Logica aplicației (Business Logic / Service Layer):**
   - Validează datele introduse (de exemplu, la adăugarea unei cărți noi sau la înregistrarea unui împrumut/retur).
   - Verifică disponibilitatea cărților, actualizează starea acestora (disponibil / împrumutat) și coordonează fluxurile dintre interfață și stratul de date.
3. **Stratul de date (Data Access / Persistence Layer):**
   - Gestionează salvarea, citirea, actualizarea și căutarea înregistrărilor (cărți, utilizatori/cititori, împrumuturi și retururi).
   - Izolează detaliile de stocare față de interfață și logica aplicației.

### Schemă logică a arhitecturii
```text
+-----------------------------------+
|      Interfață grafică (UI)       |
|  Catalog, Modal Carte, Împrumut   |
+-----------------+-----------------+
                  |
                  v
+-----------------------------------+
|      Logica aplicației (Logic)    |
| Validări, Disponibilitate, Fluxuri|
+-----------------+-----------------+
                  |
                  v
+-----------------------------------+
|       Stratul de date (Data)      |
|  Evidență cărți, împrumuturi, retur|
+-----------------------------------+