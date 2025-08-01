# HobbyLaser – UI Overview

Questa pagina documenta le aree funzionali dell'interfaccia utente (UI) della web app **HobbyLaser**, fornendo una panoramica completa degli strumenti disponibili, delle loro funzioni e dell'organizzazione dello spazio di lavoro.

## 1. Header Bar

- Fissa nella parte superiore.
- Altezza: **40px**.
- Elementi:
  - Logo.
  - Pulsanti:
    - `Refresh`: ricarica la pagina (`window.location.reload(true)`).
    - `UG`: visualizza questo wiki
  - Input file (nascosto): `<input type="file">`.
  - Barra di avanzamento mostrata sotto il bordo inferiore.

---

## 2. Main Drawing Area

- **Canvas a schermo intero**, posizionato sotto l'header.
- È la superficie di disegno principale per vettori, immagini raster e toolpath.

---

## 3. Rulers and Modular Grid

- **Righelli graduati in mm** lungo i bordi superiore e sinistro.
- **Griglia modulare** personalizzabile in passo e spessore.
- Supporta **snap-to-grid** per un preciso posizionamento degli oggetti.

---

## 4. Dynamic Guides

- Guide regolabili create cliccando l’intersezione dei righelli.
- Trascinabili dinamicamente dal nodo comune.
- Utili per segmentare l’area di lavoro o allineare elementi.

---

## 5. Configurable Work Area

- L’area di lavoro parte dalla coordinata **0/0**.
- Ridimensionabile trascinando la maniglia all’intersezione dei righelli.
- Le nuove dimensioni vengono trasmesse al controller GRBL.

---

## 6. Raster Image Tools

- Importazione diretta di immagini **PNG/JPG** nel canvas.
- Manipolazioni disponibili:
  - Ridimensionamento, rotazione, flip, gamma, spostamento.
  - Filtri via script: dithering, halftone, ritaglio.
- Conversione **bitmap → vettoriale** tramite `potrace.js`.

---

## 7. Scripting Area (Editor Panel)

- Pannello scorrevole laterale (nascosto di default).
- Utilizza **Ace Editor**.
- Funzionalità:
  - Evidenziazione sintassi JavaScript.
  - API per creare forme, trasformazioni, boolean operations.
  - Tasti rapidi per disegno di forme (polilinea, poligoni, ecc.).
  - Ridimensionabile orizzontalmente.

---

## 8. Console Log Area

- Pannello fisso in basso (**altezza: 80px**, ridimensionabile).
- Visualizza messaggi in tempo reale:
  - Stato, errori, conferme.
  - Ogni riga è **timestampata**.
- Buffer massimo: **200 righe**.

---

## 9. Console Bottom Bar

- Barra aggiuntiva fissa **sotto il pannello di log**.
- Mostra:
  - Posizione mouse e cursore.
  - Dimensioni dell’area di lavoro.
  - Contatore FPS.
- Pulsanti:
  - `Clear Log`: pulisce l’output.
  - `OpenTA`: apre l’editor.

---

## 10. GCode Generator Modal

- Finestra modale per configurazione del G-code.
- Modalità:
  - **Cutter**
  - **Engrave**
- Parametri configurabili:
  - Potenza (min/max)
  - Velocità spostamento/incisione
  - Numero di passate
  - Offset Z
  - Impostazioni raster engraving
  - Nome file output
- Pulsanti:
  - `Create`: genera anteprima G-code.
  - `Download`: salva file.
  - Opzioni extra: Air Assist.

---

## 11. GCode Viewer & GRBL Controls

- Finestra modale per la visualizzazione del G-code e controllo macchina via GRBL.
- Interfaccia suddivisa in **tre pannelli principali**:

### 🔹 Pannello Sinistro – Controllo GRBL

- Dedicato al controllo della macchina CNC/laser.
- Tutti i pulsanti e shortcut sono inizialmente disattivati.
- Alla pressione di `Connect`:
  - Il browser richiede l'accesso alla **porta seriale** (Web Serial API).
  - È necessario il **consenso esplicito dell'utente**.
  - Dopo la connessione, diventano attivi tutti i comandi di movimento.
- Il pulsante `GRBL Settings`:
  - Apre una finestra modale per modificare i parametri (es. `$100`, `$110`, ecc.).
  - Premendo una seconda volta, le modifiche vengono inviate al controller.
  - L'interfaccia torna quindi alla modalità anteprima.
- Baud rate predefinito: **115200**.
  - Se GRBL dovesse cambiare il valore in futuro, la PWA si adatta automaticamente.

### 🔹 Pannello Centrale – Visualizzatore 3D

- Visualizzazione tridimensionale interattiva del percorso utensile, basata su **three.js**.
- Quando un job viene generato:
  - Viene mostrata una **preview statica** dell'intero toolpath (G-code completo).
- Durante l'esecuzione:
  - La preview statica viene **rimossa**.
  - Il percorso viene **ricostruito dinamicamente** in tempo reale, **segmento per segmento**.
  - Permette di seguire visivamente l’avanzamento effettivo del lavoro.

### 🔹 Pannello Destro – Stato GRBL

- Visualizza in tempo reale lo **stato operativo del controller GRBL**:
  - Stati: `Idle`, `Run`, `Hold`, ecc.
  - Comandi eseguiti.
  - **Stima della durata** del lavoro corrente.

---

### Controlli disponibili

- `connect`: apre la porta seriale e stabilisce la connessione.
- `send`: invia il G-code con controllo di flusso.
- `pause / Resume`: sospende o riprende l’esecuzione.
- `stop`: ferma immediatamente il lavoro (emergenza).
- `setGRBL`: apre/chiude l'area di settaggio GRBL.

---

## 12. Jog Controls & Shortcuts

While connected to the GRBL board, you can move the machine manually using these keyboard shortcuts.  
Steps and feed rates can be customized dynamically:

| Shortcut                  | Action                                | Example                    |
|--------------------------|----------------------------------------|----------------------------|
| Ctrl + ↑ ↓ ← →           | Jog on X/Y axis (slow step)            | `Ctrl + ↑`                 |
| Ctrl + Shift + ↑ ↓ ← →   | Jog on X/Y axis (fast step)            | `Ctrl + Shift + →`         |
| Ctrl + PageUp / PageDown | Jog on Z axis (slow step)              | `Ctrl + PageDown`          |
| Ctrl + Shift + PageUp / PageDown | Jog on Z axis (fast step)      | `Ctrl + Shift + PageUp`    |
| Shift + F / G / R        | Feed override: + / - / reset           | `Shift + G`                |
| Shift + S / D / X        | Spindle override: + / - / reset        | `Shift + D`                |
| Shift + Z / A / Q        | Rapid override: + / - / reset          | `Shift + A`                |
| Ctrl + Alt + F + [0–9]   | Set fast step (1–9)                    | `Ctrl + Alt + F + 5`       |
| Ctrl + Alt + D + [0–9]   | Set default step (1–9)                 | `Ctrl + Alt + D + 2`       |
| Ctrl + Alt + X + [0–9]   | Set XY feed rate (×100)               | `Ctrl + Alt + X + 8 → 800` |
| Ctrl + Alt + Z + [0–9]   | Set Z feed rate (×100)                | `Ctrl + Alt + Z + 4 → 400` |
| Ctrl + Esc               | Emergency stop (soft reset)            | `Ctrl + Esc`               |

Each shortcut allows precise control over positioning and speed, especially useful during material setup or manual alignment.

---

## 13. Alert Dialogs

- Modali personalizzati (`.alert-box`) per messaggi di sistema.
- Contengono pulsanti di conferma (`btAlert`).
- Usati per notifiche, conferme o errori critici.

---

## 📷 Screenshot

![UI Screenshot](https://github.com/marco-f/HL/blob/main/IMG/ss.png)

---

## 📌 Note

- Tutte le funzioni sono accessibili via browser, senza necessità di installazione.
- L’interfaccia supporta input via mouse, tastiera e script.
- Compatibile con controller GRBL.

