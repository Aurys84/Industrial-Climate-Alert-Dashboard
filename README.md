<img width="512" height="512" alt="icon-512" src="https://github.com/user-attachments/assets/9606b6b7-35e5-48ad-a4bb-6f1e01d8fa56" />

# Industrial Climate Alert Dashboard

**[HU]** 3 nyelvű (HU/EN/DE), 5 zónás ipari klíma- és hőmérséklet-monitorozó rendszer — könnyűsúlyú böngészős/PWA felülettel (`index.html`) és Python/Tkinter asztali verzióval (`main.py`).  
**[EN]** A 3-language (HU/EN/DE), 5-zone industrial climate monitoring dashboard with a lightweight browser/PWA interface (`index.html`) and a Python/Tkinter desktop version (`main.py`).

* **Live Demo (Web):** https://aurys84.github.io/Industrial-Climate-Alert-Dashboard/
* **Státusz / Status:** Publikus demó és prototípus (36 deployment) / Public demo & prototype (36 deployments)

---

## 🇭🇺 Főbb funkciók és használat (HU)

### 1. Webes / PWA verzió (`index.html`, `script.js`, `Style.css`, `manifest.json`)
* Nyisd meg a fenti **Live Demo** linket bármelyik modern böngészőben.
* **5 zóna / 24 órás mátrix:** hőmérsékleti adatok rögzítése és kezelése 1 tizedesjegy pontossággal.
* **C/F váltás:** azonnali átváltás Celsius és Fahrenheit között.
* **Automatikus statisztika:** napi/heti/havi összesítők (min / max / átlag).
* **Nap törlése:** megerősítéssel védett visszaállítás.
* **Automatikus mentés:** az adatok a böngésző bezárása után is megmaradnak.

### 2. Python / Tkinter asztali verzió (`main.py`)
* Futtatás:
  ```bash
  python main.py

