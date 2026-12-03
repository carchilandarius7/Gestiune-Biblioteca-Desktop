<div align="center">

# 📚 Gestiune-Biblioteca-Desktop

**Aplicație desktop modernă pentru evidența fondului de carte, gestionarea cititorilor și automatizarea operațiunilor de împrumut și retur.**

![Status](https://img.shields.io/badge/Status-Finalizat-3D6B5E?style=for-the-badge)
![Arhitectură](https://img.shields.io/badge/Arhitectură-3--Tier_Modular-3B5978?style=for-the-badge)
![UI Design](https://img.shields.io/badge/Design-Figma_Prototype-F24E1E?style=for-the-badge&logo=figma&logoColor=white)

**Autor:** Carchilan Darius • **Rol Principal:** Bibliotecar

</div>

---

## 🎨 Prototip Interactiv (Figma)

> **Instrucțiuni:** Apasă pe butonul de mai jos sau accesează link-ul direct pentru a testa fluxurile interactive ale aplicației desktop (Catalog Cărți, Adăugare Volum, Împrumut & Retur).

[![Deschide Prototipul în Figma](https://img.shields.io/badge/Deschide_Proiectul_în_Figma-Click_Aici-3B5978?style=for-the-badge&logo=figma&logoColor=white)](PUNE_AICI_LINKUL_FIGMA)

* 🔗 **Link direct către prototip:** [PUNE_AICI_LINKUL_FIGMA](PUNE_AICI_LINKUL_FIGMA)
* 📄 **Variante exportate offline (PDF & PNG):** Disponibile în directorul [`prototype/`](prototype/)

---

## 📁 Structura Repository-ului

| Director / Fișier | Conținut și Rol |
| :--- | :--- |
| 📂 **`docs/`** | Documentația tehnică completă, specificațiile funcționale și cerințele sistemului (`specificatii-cerinte.docx`). |
| 📂 **`diagrams/`** | Diagrama UML de cazuri de utilizare (*Use Case Diagram*) în format vectorial (`diagrama-uml.svg`). |
| 📂 **`prototype/`** | Exporturile grafice ale interfeței realizate în Figma (`Proiect.pdf` și `Proiect.png`). |
| 📄 **`README.md`** | Prezentarea generală a proiectului, diagrama arhitecturală și accesul rapid la resurse. |

---

## 🏗️ Arhitectura Modulară (3-Tier / Layered Architecture)

Aplicația este structurată pe **3 niveluri logice independente**, asigurând separarea clară între interfața grafică, regulile de funcționare ale bibliotecii și stocarea datelor:

```mermaid
flowchart TB
    UI["<b>1. PRESENTATION LAYER (UI)</b><br/><i>Ecrane Desktop: Catalog Cărți • Modal Adăugare Volum • Modul Împrumut / Retur</i>"]
    BLL["<b>2. BUSINESS LOGIC LAYER (BLL)</b><br/><i>Validare ISBN • Calcul scadență (14 zile) • Verificare eligibilitate (max. 3 cărți)</i>"]
    DAL["<b>3. DATA ACCESS LAYER (DAL)</b><br/><i>Entități: Carte, Cititor, Împrumut • Persistență și interogare date</i>"]

    UI <-->|"Cereri & Date formatate"| BLL
    BLL <-->|"Operațiuni CRUD"| DAL

    style UI fill:#3B5978,stroke:#263B50,stroke-width:2px,color:#FFFFFF
    style BLL fill:#3D6B5E,stroke:#28483F,stroke-width:2px,color:#FFFFFF
    style DAL fill:#F5F6F8,stroke:#3B5978,stroke-width:2px,color:#1E293B
