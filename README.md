# Gestiune-Biblioteca-Desktop

Aplicație desktop pentru evidența fondului de carte, a cititorilor și a operațiunilor de împrumut și retur într-o bibliotecă.  
**Autor:** Carchilan Darius

---

## 🎨 Prototip Interactiv (Figma)

* **Accesează prototipul interactiv:** [Deschide Proiectul Figma](https://www.figma.com/design/DaTAY6AQgziPy3TvAV35hi/Untitled?node-id=0-1&t=wPHybShMlrEHyAUI-1)
* **Exporturi offline:** Disponibile în directorul [`prototype/`](prototype/) (`Proiect.pdf`, `Proiect.png`).

---

## 📁 Structura Proiectului

* `docs/` – Documentația tehnică și specificațiile funcționale.
* `diagrams/` – Diagrama UML de cazuri de utilizare.
* `prototype/` – Exportul grafic al prototipului Figma.

---

## 🏗️ Arhitectura Modulară (3-Tier)

Aplicația este structurată pe 3 niveluri distincte pentru a separa interfața grafică de regulile de business și de stocarea datelor:

```mermaid
flowchart TB
    UI["1. Presentation Layer (UI)<br/>Catalog Cărți • Modal Adăugare • Împrumut / Retur"]
    BLL["2. Business Logic Layer (BLL)<br/>Validare ISBN • Scadență 14 zile • Limită max. 3 cărți"]
    DAL["3. Data Access Layer (DAL)<br/>Entități: Carte, Cititor, Împrumut • Persistență date"]

    UI <--> BLL
    BLL <--> DAL

    style UI fill:#3B5978,stroke:#263B50,color:#FFFFFF
    style BLL fill:#3D6B5E,stroke:#28483F,color:#FFFFFF
    style DAL fill:#F5F6F8,stroke:#3B5978,color:#1E293B
