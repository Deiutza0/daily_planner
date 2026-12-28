# 🌸 daily_planner

**daily_planner** este o aplicație web modernă și interactivă de planificare zilnică și săptămânală, creată pentru a-ți adapta programul în funcție de nivelul tău de energie, ora la care te trezești și termenele limită ale fiecărei activități.

---

## ✨ Funcționalități principale

* **Cronologie zilnică interactivă („Your day”)**:
  * Activități dispuse estetic pe straturi cu nuanțe pastelate luminoase.
  * **Linie a orei curente glisabilă**: trage linia roz pe cronologie sau apasă butonul **`I overslept`** pentru a-ți reorganiza automat programul în jurul evenimentelor fixe ancorate (`🔒`).
  * Poți muta manual activitățile pe cronologie prin drag-and-drop.
* **Reorganizare bazată pe energie & termen limită (Deadline)**:
  * Ajustează slider-ul de energie (**10% – 100%**): aplicația filtrează activitățile după prioritate și le redistribuie automat pe zilele următoare, **întotdeauna cel târziu până în ziua maximă (`Must be done by`)** setată de tine.
* **Navigare pe întreaga săptămână (`Mon – Sun`)**:
  * Schimbă rapid ziua vizualizată din antetul cronologiei sau din graficul săptămânal (**Your week load**).
* **Widget-uri de Self-Care & Wellness**:
  * **Water**: monitorizare hidratare în pahare sau litri.
  * **Mood**: jurnal rapid al stării de spirit cu 5 expresii pastelate.
  * **Sleep**: introducere directă a orelor de somn cu schimbarea dinamică a expresiei lunii.
  * **Little tree**: o plantă virtuală care crește pe măsură ce bifezi activitățile din listă.
* **Salvare automată & Backup**:
  * Toate modificările sunt salvate permanent în browser (`localStorage`), cu opțiune de **Export JSON** și **Import** pentru backup.
  * Suport **PWA** (poate fi instalată ca aplicație pe telefon sau desktop).

---

## 📁 Structura proiectului

```text
daily_planner/
├── index.html      # Aplicația completă (UI, stilizare Tailwind CSS și logica JavaScript)
└── README.md       # Documentația proiectului
```

---

## 🚀 Cum se rulează local (VS Code)

1. Descarcă sau clonează acest repository:

   ```bash
   git clone https://github.com/UTILIZATORUL_TAU/daily_planner.git
   ```
2. Deschide folderul **`daily_planner`** în **Visual Studio Code**.
3. Instalează extensia **Live Server**, dă click dreapta pe `index.html` și selectează **Open with Live Server**.

---

## 🌐 Publicare online (Deploy gratuit)

* **GitHub Pages**: Mergi în repository la *Settings → Pages → Build and deployment*, selectează branch-ul `main` și apasă **Save**.
* **Netlify Drop**: Trage folderul `daily_planner` direct pe [app.netlify.com/drop](https://app.netlify.com/drop) pentru a genera instant un link public.