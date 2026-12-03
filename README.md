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

```text
+-------------------------------------------------------------------+
|                   1. PRESENTATION LAYER (UI)                      |
|   Ecrane Desktop: Catalog Cărți | Modal Adăugare | Împrumut/Retur |
+-------------------------------------------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|                  2. BUSINESS LOGIC LAYER (BLL)                    |
|  Validare ISBN • Calcul scadență (14 zile) • Verificare eligib.   |
+-------------------------------------------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|                   3. DATA ACCESS LAYER (DAL)                      |
|      Entități: Carte, Cititor, Împrumut • Persistență date        |
+-------------------------------------------------------------------+
