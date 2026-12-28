# 🌸 daily_planner — Ghid de configurare în VS Code & Publicare Online

Acest ghid îți arată cum să organizezi proiectul **daily_planner** în **VS Code**, să îl testezi local și să îl urci gratuit pe internet pentru a-l folosi de pe laptop sau telefon.

---

## 1. Structura folderului în VS Code

Creează pe Desktop (sau oriunde preferi) un folder nou numit **`daily_planner`** (folosind underscore `_`, fără spații sau cratime) și deschide-l în **Visual Studio Code** (*File → Open Folder...*).

În interiorul lui, creează cele două fișiere:

```text
daily_planner/
├── index.html      <-- Copiază aici codul din tab-ul index.html
└── README.md       <-- Copiază aici acest ghid
```

> **Sfat:** Toată logica (designul, reorganizarea bazată pe energie și deadline, cronologia glisabilă și salvarea datelor în browser) este deja inclusă în `index.html`, deci nu ai nevoie de Node.js, npm sau alte instalări complicate.

---

## 2. Cum o rulezi și o editezi în VS Code

1. Instalează extensia **Live Server** în VS Code (din meniul *Extensions* din stânga, `Ctrl+Shift+X` / `Cmd+Shift+X`, caută `Live Server` by Ritwick Dey).
2. Deschide `index.html`, dă **click dreapta** oriunde în cod și alege **"Open with Live Server"**.
3. Aplicația se va deschide automat în browser (ex: `http://127.0.0.1:5500/index.html`) și se va actualiza instant de fiecare dată când salvezi (`Ctrl+S`).

---

## 3. Cum îi dai upload gratuit pe internet (2 variante rapide)

### Varianta A — Cea mai rapidă (Netlify Drop, 30 de secunde)

1. Intră pe [app.netlify.com/drop](https://app.netlify.com/drop).
2. Trage cu mouse-ul întregul folder **`daily_planner`** direct în fereastra browserului.
3. Primești imediat un link live (ex: `https://daily_planner.netlify.app`) pe care îl poți deschide de pe telefon și instala pe ecranul principal (*Add to Home Screen*).

### Varianta B — Direct din VS Code cu GitHub + Vercel / GitHub Pages

1. În VS Code, deschide tab-ul **Source Control** (`Ctrl+Shift+G`) și apasă **Publish to GitHub** (alege *Public* sau *Private repository* cu numele `daily_planner`).
2. Intră pe [vercel.com](https://vercel.com), conectează-te cu contul tău de GitHub, selectează repository-ul **`daily_planner`** și apasă **Deploy**.
3. De fiecare dată când modifici ceva în VS Code și dai **Commit & Push**, site-ul tău online se actualizează automat!