<!-- @slide Cím -->

# Konzisztens dinamikus játékvilág megvalósítása LLM-alapú szöveges kalandjátékban

<!-- @gap 3 -->

<!-- @set-align left -->

Szerző: **Villányi Olivér**

Neptun: **H9GERE**

Témavezető: **Oláh Gábor**

Projektazonosító: **2026-OG-02**

---

<!-- @slide A specifikáció összefoglalása -->

# A specifikáció összefoglalása

<!-- @set-align left -->

- **Hibrid architektúra:** A szabad LLM narratíva és a determinisztikus világmodell ötvözése a hallucinációk kiszűrésére.
- **Szigorú állapotkezelés:** A játékállást csak validált JSON válaszok alapján, a determinisztikus háttérlogika módosíthatja.
- **Perzisztencia:** Lokális játékmentés és visszatöltés, elkülönített API kulcskezeléssel.

---

<!-- @slide Fő felhasználói utak és követelmények -->

# Fő felhasználói utak és követelmények

<!-- @set-align left -->
<!-- @columns 2 5 -->

## Játékmenet folyamata

1. **Input:** A játékos cselekvést ír be vagy opciót választ a felületen.
2. **Kontextus:** A rendszer összefésüli a fix világmodellt és az inputot.
3. **Generálás:** Az LLM szöveges folytatást és strukturált (JSON) állapotváltozást ad vissza.
4. **Validáció:** A backend ellenőrzi a szabályokat, frissíti az adatbázist és a UI-t.

<!-- @col-break -->

## Kiemelt követelmények

- **Funkcionális:** Determinisztikus adatbázis, strukturált JSON kinyerés, mentés/betöltés, automatizált tesztek.
- **Kutatási:** Legalább két memóriakezelési stratégia (pl. összegzés vs. RAG) összehasonlítás.
- **UI:**  Egy reszponzív felület, melyen keresztül szöveges visszajelzést kap és inputot adhat meg a felhasználó.

---

<!-- @slide Kezdeti technikai javaslat -->

# Kezdeti technikai javaslat

<!-- @set-align left -->

```mermaid
flowchart LR
  P[Játékos / UI] <--> B[Web Backend]
  B <--> DB[(Adatbázis)]
  B <--> LLM[LLM API]
```

<!-- @gap 2 -->

| Réteg | Jelölt technológiák | Fő szempont |
| --- | --- | --- |
| **Frontend** | React / Svelte vagy könnyű asztali UI | Reszponzív szöveges megjelenítés |
| **Backend** | TypeScript (Node.js) vagy Python | Gyors JSON-feldolgozás, erős tesztelési és AI SDK ökoszisztéma |
| **Adatbázis** | ChromaDB vagy MongoDB | Strukturált világállapotok és játékmentések megbízható tárolása |
| **AI Integráció** | OpenAI / Anthropic API / LangChain | Structured Outputs (JSON mode) kényszerítése |

---

<!-- @slide A 2. félév megvalósítási terve -->

# A 2. félév megvalósítási terve

<!-- @set-align left -->

1. **Alaparchitektúra és determinisztikus mag:** Adatbázis-séma kialakítása, állapotkezelő logika és automatizált egységtesztek megírása az AI integráció előtt.
2. **LLM integráció és sémavalidáció:** API kapcsolat kiépítése, strukturált JSON kimenetek kényszerítése és hibakezelő (fallback) réteg fejlesztése.
3. **Memóriakezelési benchmark:** Kontextus-összegzés és vektoriális keresés (RAG) tesztelése tokenköltség és konzisztencia szempontjából.
4. **Felhasználói felület és perzisztencia:** A játékoldal, az állapotjelzők, valamint a mentés/betöltés funkciók véglegesítése.

---

<!-- @slide Nyitott kockázatok és következő lépések -->

# Nyitott kockázatok és következő lépések

<!-- @set-align left -->

- **JSON séma megsértése:** Structured Outputs használata; tartalékként kötöttebb választási opciók.
- **Túl komplex interakciók:** Rugalmas, hibrid adatbázis-séma tervezése.
- **Mentések biztonsága:** Helyi JSON export/import használata file mentéshez.

- **Dokumentáció:** Folyamatos dokumentáció, egyértelmű leírások.
