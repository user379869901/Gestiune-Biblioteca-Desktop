# 📚 Gestiune-Biblioteca-Desktop

Aplicație desktop pentru evidența fondului de carte și a împrumuturilor dintr-o bibliotecă.

## 🎯 Scopul proiectului
Proiectarea interfeței grafice și a arhitecturii aplicației „Gestionarea unei biblioteci”.

## 🗂️ Structura repository-ului
- `docs/` – documentație tehnică (`SRS_Gestionarea_unei_biblioteci.docx`)
- `diagrams/` – diagrama UML Use Case
- `prototype/` – export PDF al prototipului Figma

## 🎨 Prototip Figma
🔗 [Deschide prototipul interactiv](https://www.figma.com/proto/2Vs2W7F76WwT4BLRe1X2yL/Gesionarea-unei-biblioteci?node-id=1-2&p=f&t=tcYI329nZwLvHLFZ-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=1%3A2)

### Ecrane:
1. Catalog cărți
2. Adăugare carte nouă
3. Împrumut/Retur
4. Confirmare împrumut

## 🧩 Arhitectura modulară
Detaliată în `docs/SRS_Gestionarea_unei_biblioteci.docx`, structurată pe trei straturi pentru separarea responsabilităților:
- **GUI (Interfața grafică):** afișarea catalogului, formulare, filtre și interacțiunea cu utilizatorul.
- **Logica aplicației:** validarea datelor, verificarea disponibilității exemplarelor, gestionarea împrumuturilor/retururilor și a termenelor.
- **Stratul de date:** stocarea și interogarea datelor despre cărți, cititori și împrumuturi.

`GUI → Logica aplicației → Stratul de date`

## 📐 Diagrama UML Use Case
![Diagrama UML Use Case](diagrams/Use_case_diagram.png)
