# Gestionarea unei biblioteci – Aplicație Desktop

## Descrierea proiectului

Proiectul „Gestionarea unei biblioteci” constă în realizarea prototipului interactiv al unei aplicații desktop destinată evidenței fondului de carte și gestionării împrumuturilor și retururilor.

Scopul aplicației este de a facilita activitatea bibliotecarului prin organizarea informațiilor despre cărți și cititori și simplificarea operațiilor de administrare.

## Funcționalități principale

- Vizualizarea catalogului de cărți.
- Căutarea și filtrarea cărților.
- Adăugarea unei cărți noi.
- Modificarea informațiilor despre cărți.
- Înregistrarea împrumuturilor.
- Înregistrarea retururilor.
- Verificarea disponibilității cărților.

## Interfața grafică

Prototipul a fost realizat în Figma și conține trei ecrane principale:

1. Catalogul principal al cărților.
2. Formularul pentru înregistrarea unei cărți noi.
3. Formularul pentru înregistrarea unui împrumut sau retur.

**Link Figma:** [Adaugă aici linkul prototipului tău]

## Diagrama UML – Use Case

Diagrama prezintă actorul principal, Bibliotecarul, și operațiile pe care acesta le poate efectua în aplicație.

![Diagrama UML](diagrams/diagrama-uml.png)

## Arhitectura modulară

Aplicația este organizată în trei straturi:

**1. Interfața grafică (GUI)**

Permite interacțiunea utilizatorului cu aplicația prin intermediul meniurilor, formularelor, butoanelor și tabelelor.

**2. Logica aplicației**

Gestionează operațiile principale: căutarea cărților, verificarea disponibilității, adăugarea cărților și înregistrarea împrumuturilor și retururilor.

**3. Stratul de date**

Asigură stocarea și organizarea informațiilor despre cărți, cititori și împrumuturi.

### Schema arhitecturii

```mermaid
flowchart TD
    A[Interfața grafică GUI]
    B[Logica aplicației]
    C[Stratul de date]
    A <--> B
    B <--> C
```

## Structura proiectului

```text
Gestiune-Biblioteca-Desktop/
│
├── docs/
│   └── documentatie.docx
│
├── diagrams/
│   └── diagrama-uml.png
│
├── prototype/
│   └── prototip-biblioteca.pdf
│
└── README.md
```

## Tehnologii și instrumente utilizate

- **Figma** – proiectarea interfeței și realizarea prototipului interactiv.
- **Git** – controlul versiunilor.
- **GitHub** – găzduirea și gestionarea repository-ului.
- **Markdown** – redactarea fișierului README.

## Controlul versiunilor

Proiectul este gestionat cu Git și găzduit pe GitHub. Pentru dezvoltarea prototipului și adăugarea diagramei UML a fost utilizată o ramură separată, ulterior integrată în ramura principală `main` printr-un Pull Request.

## Concluzie

Proiectul demonstrează procesul de proiectare a unei interfețe grafice, modelarea funcționalităților prin UML și utilizarea instrumentelor Git și GitHub pentru gestionarea și versionarea fișierelor.