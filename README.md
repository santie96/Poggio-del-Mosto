# Poggio del Mosto

> **Responsive winery website** showcasing wines, tastings, events and the identity of Poggio del Mosto.

Sito web responsive realizzato per la cantina **Poggio del Mosto**, progettato per presentare in modo elegante e coinvolgente la realtà aziendale, il catalogo dei vini, le esperienze di degustazione, gli eventi e le informazioni di contatto.

Il progetto è sviluppato come **sito web statico multipagina**, con contenuti organizzati in pagine HTML, interazioni realizzate tramite JavaScript e un sistema di styling basato su **Bootstrap 5 e Sass/SCSS**.

---

## ✨ Features

| Area                         | Funzionalità                                                      |
| ---------------------------- | ----------------------------------------------------------------- |
| 🏠 **Homepage**              | Hero section, presentazione del brand, vini in evidenza e servizi |
| 🍷 **Catalogo vini**         | Visualizzazione dinamica dei vini disponibili                     |
| 🛒 **Richiesta acquisto**    | Modal interattiva con selezione del vino, quantità e dati cliente |
| 🥂 **Degustazioni**          | Presentazione delle esperienze disponibili                        |
| 📋 **Dettagli degustazioni** | Descrizione, prezzo e contenuti inclusi nell'esperienza           |
| 🎉 **Eventi**                | Presentazione degli eventi organizzati dalla cantina              |
| 👥 **Chi siamo**             | Presentazione dell'identità e della realtà aziendale              |
| 📩 **Contatti**              | Form di contatto, informazioni aziendali e mappa                  |
| 🗺️ **Google Maps**          | Integrazione della mappa nella pagina Contatti                    |
| 📱 **Responsive Design**     | Layout ottimizzato per desktop, tablet e dispositivi mobile       |
| 🍔 **Responsive Navbar**     | Navigazione adattiva con menu mobile                              |
| 🖼️ **Gallery / Carousel**   | Presentazione visuale dei prodotti nella homepage                 |
| 📜 **Legal Pages**           | Privacy Policy, Cookie Policy e Termini e Condizioni              |

---

## 🛠️ Tech Stack

### Frontend

| Tecnologia                 | Utilizzo                                           |
| -------------------------- | -------------------------------------------------- |
| **HTML5**                  | Struttura semantica delle pagine                   |
| **CSS3**                   | Styling e layout                                   |
| **JavaScript ES6+**        | Interazioni e contenuti dinamici                   |
| **Bootstrap 5.3.8**        | Grid system, responsive design, componenti e modal |
| **Bootstrap Icons 1.11.3** | Iconografia                                        |
| **Sass / SCSS**            | Organizzazione e compilazione degli stylesheet     |

### Development Tools

| Strumento         | Utilizzo                                |
| ----------------- | --------------------------------------- |
| **Node.js / npm** | Gestione delle dipendenze e script      |
| **Sass CLI**      | Compilazione SCSS → CSS                 |
| **Git**           | Version control                         |
| **GitHub**        | Repository e distribuzione del progetto |

Il progetto utilizza Bootstrap 5.3.8 e Sass 1.99.0 come dipendenze npm.

---

## 🏗️ Architecture

Il progetto segue una struttura **static multipage website**:

```text
┌─────────────────────────────────────┐
│              HTML PAGES             │
│                                     │
│ Home                                │
│ Catalogo                            │
│ Degustazioni                        │
│ Eventi                              │
│ Chi siamo                           │
│ Contatti                            │
│ Privacy / Cookie / Termini          │
└────────────────┬────────────────────┘
                 │
                 ├───────────────┐
                 │               │
                 ▼               ▼
        ┌──────────────┐  ┌──────────────┐
        │ JavaScript   │  │ CSS / SCSS   │
        │              │  │              │
        │ Interazioni  │  │ Layout       │
        │ Modali       │  │ Responsive   │
        │ Rendering    │  │ Components   │
        └──────────────┘  └──────────────┘
                 │
                 ▼
        ┌──────────────────┐
        │ Bootstrap 5      │
        │ Icons            │
        │ Google Maps      │
        └──────────────────┘
```

Le pagine pubblicate si trovano nella directory `docs/`, mentre gli stylesheet sorgente sono organizzati nella directory `src/scss/`.

---

## 📄 Pages

| Pagina              | Descrizione                            |
| ------------------- | -------------------------------------- |
| `index.html`        | Homepage e presentazione della cantina |
| `catalogo.html`     | Catalogo dei vini                      |
| `degustazioni.html` | Esperienze di degustazione             |
| `eventi.html`       | Eventi della cantina                   |
| `chi_siamo.html`    | Presentazione dell'azienda             |
| `contatti.html`     | Form, contatti e posizione             |
| `privacy.html`      | Privacy Policy                         |
| `cookie.html`       | Cookie Policy                          |
| `termini.html`      | Termini e Condizioni                   |

La homepage presenta hero section, carousel dei vini e collegamenti alle sezioni Degustazioni ed Eventi.

---

## 🍷 Catalogo Vini

Il catalogo viene generato dinamicamente tramite JavaScript a partire da una struttura dati contenente le informazioni dei vini.

Ogni prodotto comprende:

| Informazione | Descrizione             |
| ------------ | ----------------------- |
| `id`         | Identificativo del vino |
| `nome`       | Nome del prodotto       |
| `desc`       | Descrizione             |
| `prezzo`     | Prezzo                  |
| `img`        | Immagine associata      |

Attualmente il catalogo contiene diverse etichette, tra cui:

* **Il Superiore**
* **Il Masnadiero**
* **L'Inganno**
* **La Monella**
* **L'Innocente**
* **Il Furfante**

Il rendering delle card viene effettuato tramite JavaScript.

### Interazione prodotto

Selezionando un vino viene aperta una **Bootstrap Modal** contenente:

```text
Vino selezionato
      │
      ├── Immagine
      ├── Nome
      ├── Descrizione
      ├── Nome cliente
      ├── Email
      ├── Note
      ├── Quantità
      └── Acquista
```

La quantità può essere incrementata o decrementata direttamente dalla modal.

> **Nota:** il progetto implementa l'interfaccia e la logica client-side della richiesta, ma non dispone di un backend o di un sistema di pagamento persistente.

---

## 🥂 Degustazioni

La sezione Degustazioni presenta differenti esperienze disponibili.

Ogni esperienza comprende:

| Informazione | Contenuto                     |
| ------------ | ----------------------------- |
| Nome         | Nome dell'esperienza          |
| Descrizione  | Presentazione dell'esperienza |
| Prezzo       | Costo della degustazione      |
| Immagine     | Visual associato              |
| Contenuti    | Attività e servizi inclusi    |

Tra le esperienze presenti:

* **Degustazione Riserva**
* **Degustazione Experience**
* **Degustazione Premium**

Le informazioni vengono gestite attraverso un array JavaScript e utilizzate per generare dinamicamente le card.

### Esempio di esperienza

```text
Degustazione Riserva
        │
        ├── Visita della cantina
        ├── Degustazione di 5 vini
        ├── Abbinamenti gastronomici
        └── Storytelling dedicato
```

La selezione di una degustazione apre una modal con i relativi dettagli e un form per raccogliere i dati del cliente.

---

## 🎉 Eventi

La sezione Eventi presenta le iniziative organizzate dalla cantina.

La pagina utilizza un approccio analogo al catalogo e alle degustazioni:

```text
Eventi
  │
  ▼
JavaScript Data
  │
  ▼
Dynamic Rendering
  │
  ▼
Event Cards
  │
  ▼
Bootstrap Modal
```

Gli eventi vengono popolati dinamicamente attraverso `scripteven.js`.

---

## 📩 Contatti

La pagina Contatti comprende:

| Funzionalità           | Implementazione            |
| ---------------------- | -------------------------- |
| Contact Form           | HTML + Bootstrap           |
| Nome e Cognome         | Input                      |
| Email                  | Input con validazione HTML |
| Messaggio              | Textarea                   |
| Informazioni aziendali | Sezione contatti           |
| Posizione              | Google Maps                |
| Responsive Layout      | Bootstrap Grid             |

La pagina integra inoltre una mappa Google Maps tramite `iframe`.

---

## 🎨 Styling Architecture

Gli stylesheet sono organizzati tramite **Sass/SCSS**, con file separati per le principali sezioni del sito.

```text
src/scss/
│
├── _carousel.scss
├── _catalogo.scss
├── _chisiamo.scss
├── _color-fonts.scss
├── _contatti.scss
├── _cookie-privacy-termini.scss
├── _degustazioni.scss
├── _eventi.scss
├── _footer.scss
├── _hero.scss
├── _modal.scss
├── _navbar.scss
├── _servizi.scss
└── style.scss
```

Questa organizzazione permette di mantenere separati gli stili relativi alle diverse sezioni e componenti del sito.

---

## 🎨 Design System

Il progetto utilizza un'identità visiva ispirata al mondo enologico.

| Elemento             | Approccio                                                  |
| -------------------- | ---------------------------------------------------------- |
| 🎨 **Color Palette** | Toni scuri, neutri e accenti dorati                        |
| 🔤 **Typography**    | Gerarchia tipografica differenziata per contenuti e titoli |
| 🖼️ **Imagery**      | Forte utilizzo di immagini di prodotto e territorio        |
| 🧩 **Components**    | Card, modal, navbar, footer, hero e carousel               |
| 📱 **Responsive**    | Layout adattivo tramite Bootstrap                          |
| ✨ **Visual Style**   | Elegante, raffinato e orientato al prodotto                |

---

## 📱 Responsive Design

Il layout è progettato per adattarsi a differenti dimensioni dello schermo.

```text
Desktop
   │
   ├── Navbar completa
   ├── Multi-column layout
   └── Large imagery
         │
         ▼
Tablet
   │
   ├── Responsive grid
   └── Ridimensionamento componenti
         │
         ▼
Mobile
   │
   ├── Hamburger menu
   ├── Single-column layout
   └── Componenti adattivi
```

La navbar utilizza il sistema responsive di Bootstrap con `navbar-expand-md`, mentre le sezioni sfruttano la Bootstrap Grid.

---

## ⚙️ Prerequisites

Per lavorare sul progetto sono necessari:

| Software            | Utilizzo                              |
| ------------------- | ------------------------------------- |
| **Node.js**         | Runtime per gli strumenti di sviluppo |
| **npm**             | Gestione dipendenze                   |
| **Git**             | Version control                       |
| **Browser moderno** | Visualizzazione del sito              |

Non sono necessari:

* ❌ Database
* ❌ Backend
* ❌ Server Node/Express
* ❌ Framework frontend
* ❌ Variabili d'ambiente

---

## 🚀 Installation

### 1. Clone repository

```bash
git clone https://github.com/santie96/Poggio-del-Mosto.git
cd Poggio-del-Mosto
```

### 2. Install dependencies

```bash
npm install
```

Le dipendenze principali installate sono:

```text
bootstrap
sass
```

come definito nel `package.json`.

---

## ▶️ Development

### Compilazione SCSS

Per compilare gli stylesheet:

```bash
npm run build-css
```

Il comando converte:

```text
src/scss/style.scss
        ↓
src/dist/css/style.css
```

come definito nello script npm del progetto.

### Watch Mode

Per ricompilare automaticamente gli SCSS durante lo sviluppo:

```bash
npm run watch-css
```

Questo permette di lavorare sugli stylesheet senza dover eseguire manualmente la compilazione ad ogni modifica.

---

## 🌐 Run the Website

Il sito statico è contenuto nella directory:

```text
docs/
```

La struttura pubblicata comprende HTML, CSS, JavaScript e asset.

```text
docs/
├── assets/
├── css/
├── js/
│   ├── script.js
│   ├── scriptdegu.js
│   └── scripteven.js
│
├── index.html
├── catalogo.html
├── degustazioni.html
├── eventi.html
├── chi_siamo.html
├── contatti.html
├── privacy.html
├── cookie.html
└── termini.html
```

Il progetto può essere aperto tramite un semplice static server oppure pubblicato tramite una piattaforma di hosting per siti statici.

---

## 📦 Useful Commands

| Comando             | Descrizione                                          |
| ------------------- | ---------------------------------------------------- |
| `npm install`       | Installa le dipendenze                               |
| `npm run build-css` | Compila gli SCSS                                     |
| `npm run watch-css` | Compila automaticamente gli SCSS durante lo sviluppo |

Gli script sono definiti nel `package.json`.

---

## 📁 Project Structure

```text
Poggio-del-Mosto/
│
├── docs/
│   │
│   ├── assets/
│   │   └── img/
│   │
│   ├── css/
│   │   └── style.css
│   │
│   ├── js/
│   │   ├── script.js
│   │   ├── scriptdegu.js
│   │   └── scripteven.js
│   │
│   ├── index.html
│   ├── catalogo.html
│   ├── degustazioni.html
│   ├── eventi.html
│   ├── chi_siamo.html
│   ├── contatti.html
│   ├── privacy.html
│   ├── cookie.html
│   └── termini.html
│
├── src/
│   │
│   ├── dist/
│   │   ├── assets/
│   │   ├── css/
│   │   ├── js/
│   │   └── *.html
│   │
│   └── scss/
│       ├── _carousel.scss
│       ├── _catalogo.scss
│       ├── _chisiamo.scss
│       ├── _color-fonts.scss
│       ├── _contatti.scss
│       ├── _degustazioni.scss
│       ├── _eventi.scss
│       ├── _footer.scss
│       ├── _hero.scss
│       ├── _modal.scss
│       ├── _navbar.scss
│       ├── _servizi.scss
│       └── style.scss
│
├── .gitignore
└── package.json
```

La repository separa quindi **sorgenti SCSS** e **output del sito statico**, con `docs/` contenente la versione utilizzabile/pubblicabile del sito.

---

## 🧩 JavaScript Architecture

Il JavaScript è organizzato per funzionalità.

| File            | Responsabilità                                   |
| --------------- | ------------------------------------------------ |
| `script.js`     | Catalogo vini e interazioni relative ai prodotti |
| `scriptdegu.js` | Degustazioni e relative interazioni              |
| `scripteven.js` | Eventi e relative interazioni                    |

Questa separazione permette di evitare di concentrare tutta la logica client-side in un unico file.

---

## 🔄 Dynamic Content

Sebbene il progetto utilizzi pagine HTML statiche, alcune sezioni vengono costruite dinamicamente tramite JavaScript.

```text
JavaScript Data
      ↓
Array of Objects
      ↓
forEach()
      ↓
HTML Template
      ↓
DOM
      ↓
Rendered Cards
```

Questo approccio viene utilizzato, ad esempio, per il catalogo dei vini e per le degustazioni.

---

## 🧪 Interactive Components

Il progetto utilizza diversi componenti interattivi:

| Componente        | Tecnologia        |
| ----------------- | ----------------- |
| Responsive Navbar | Bootstrap         |
| Modal             | Bootstrap Modal   |
| Product Cards     | HTML + JavaScript |
| Quantity Selector | JavaScript        |
| Carousel          | CSS / Bootstrap   |
| Contact Form      | HTML Form         |
| Google Maps       | Embedded iframe   |
| Newsletter UI     | Bootstrap Form    |

Le modal del catalogo, delle degustazioni e degli eventi sono gestite tramite Bootstrap e JavaScript.

---

## 🎯 Project Goals

Il progetto è stato sviluppato con l'obiettivo di realizzare un sito web moderno e responsive per una realtà vinicola, mettendo in pratica:

* progettazione di un'interfaccia web responsive;
* sviluppo multipagina con HTML5;
* organizzazione semantica dei contenuti;
* utilizzo di Bootstrap;
* sviluppo di componenti interattivi con JavaScript;
* manipolazione del DOM;
* rendering dinamico dei contenuti;
* gestione delle Bootstrap Modal;
* gestione di form e input;
* organizzazione modulare degli stylesheet;
* utilizzo di Sass/SCSS;
* gestione di asset e immagini;
* integrazione di servizi esterni come Google Maps;
* realizzazione di una UI coerente con l'identità visiva del brand.

---

## 📊 Project Highlights

| Area                  | Competenze dimostrate                               |
| --------------------- | --------------------------------------------------- |
| **HTML**              | Struttura semantica, form, pagine multipagina       |
| **CSS**               | Layout, responsive design, component styling        |
| **JavaScript**        | DOM manipulation, dynamic rendering, event handling |
| **Bootstrap**         | Grid, responsive navbar, modal, utility classes     |
| **Sass**              | Modularizzazione e compilazione degli stylesheet    |
| **UI/UX**             | Gerarchia visiva, card, hero sections, modali       |
| **Responsive Design** | Desktop, tablet e mobile                            |
| **Web Integration**   | Google Maps e CDN esterni                           |
| **Project Structure** | Separazione sorgenti / output / asset               |
| **Version Control**   | Git e GitHub                                        |

---

## 📄 License

Il progetto è distribuito con licenza **ISC**, come indicato nel `package.json`.

---

## 👨‍💻 Project

**Poggio del Mosto — Winery Website**

Repository:

[GitHub — Poggio-del-Mosto](https://github.com/santie96/Poggio-del-Mosto)
