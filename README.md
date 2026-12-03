# Gestiune-Biblioteca-Desktop

Aplicație desktop pentru evidența fondului de carte, a cititorilor și a operațiunilor de împrumut și retur într-o bibliotecă.  
**Autor:** Carchilan Darius

---

## 📁 Structura Proiectului

* `docs/` – Documentația tehnică, specificațiile funcționale și descrierea arhitecturii.
* `diagrams/` – Diagrama UML de cazuri de utilizare (Use Case).
* `prototype/` – Exportul PDF/PNG al prototipului Figma.

---

## 🏗️ Arhitectura Modulară (3-Tier / Layered Architecture)

Aplicația este proiectată pe 3 niveluri distincte pentru a separa complet interfața grafică de logica de business și de stocarea datelor:

```mermaid
flowchart TB
    UI["<b>1. Presentation Layer (UI)</b><br/><i>Ecrane Desktop: Catalog Cărți • Modal Adăugare • Împrumut / Retur</i>"]
    BLL["<b>2. Business Logic Layer (BLL)</b><br/><i>Validare ISBN • Calcul scadență (14 zile) • Verificare eligibilitate (max. 3 cărți)</i>"]
    DAL["<b>3. Data Access Layer (DAL)</b><br/><i>Entități: Carte, Cititor, Împrumut • Persistență și interogare date</i>"]

    UI <-->|"Cereri & Date formatate"| BLL
    BLL <-->|"Operațiuni CRUD"| DAL

    style UI fill:#3B5978,stroke:#263B50,stroke-width:2px,color:#FFFFFF
    style BLL fill:#3D6B5E,stroke:#28483F,stroke-width:2px,color:#FFFFFF
    style DAL fill:#F5F6F8,stroke:#3B5978,stroke-width:2px,color:#1E293B
