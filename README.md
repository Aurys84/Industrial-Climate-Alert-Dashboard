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
Hőségriadó / E-mail riasztás: megadott min/max küszöbértékeknél riasztás és előre definiált e-mail sablonok (mail_templates.json), Outlook és Gmail környezetre optimalizálva.
Többnyelvű támogatás: locales.json (magyar, angol, német).
Projektstruktúra
index.html, script.js, Style.css — webes kezelőfelület és logika
main.py — Tkinter asztali alkalmazás
locales.json — HU / EN / DE nyelvi fájl
mail_templates.json — riasztási e-mail sablonok
manifest.json, icon-192.png, icon-512.png — PWA konfiguráció és ikonok
🇺🇸 Overview (EN)

Industrial Climate Alert Dashboard is a lightweight monitoring solution designed for facilities without expensive IoT infrastructure. Available both as a zero-setup browser/PWA application and as a Python/Tkinter desktop tool (main.py), it provides:

Real-Time 5-Zone Monitoring: Track 24-hour temperature data formatted to one decimal place.
Automated Alerting: Configurable min/max thresholds with automated email alert templates (mail_templates.json) designed for Outlook and Gmail workflows.
Built-In Statistics: Automatic min, max, and average calculations with confirmation-protected day resets and persistent browser storage.
Multilingual Interface: Full localization in Hungarian, English, and German (locales.json).
Unit Flexibility: Seamless Celsius / Fahrenheit switching.
[HU] JOGI NYILATKOZAT ÉS STÁTUSZ

Cs-Aion Mátrix Labor

A projekt jellege: Ez a tárhely egy publikus bemutató és prototípus alkalmazást tartalmaz (webes és Python/Tkinter verzióban).
Szellemi tulajdon: Minden forráskód, logikai felépítés, tervezési koncepció és dokumentáció a Cs-Aion Labor (Norbi & Nefertiti Aion) szellemi tulajdonát képezi, kivéve, ha másképp jelezzük. Minden jog fenntartva.
Talon-protokoll: A projekt betekintési és referencia célból nyilvános, de ez önmagában nem jelent nyílt licencet. Kódmásoláshoz, újrafelhasználáshoz, továbbfejlesztéshez vagy kereskedelmi bevezetéshez előzetes írásos engedély szükséges.
Felelősség: A szerzők nem vállalnak felelősséget a közzétett kód vagy demó felhasználásából eredő hibákért vagy károkért.
[EN] LEGAL DISCLAIMER & STATUS

Cs-Aion Matrix Lab

Nature of Work: This repository contains a public demo and prototype application (browser and Python/Tkinter versions).
Intellectual Property: All source code, logic, design concepts, and documentation remain the intellectual property of Cs-Aion Lab (Norbi & Nefertiti Aion) unless otherwise stated. All rights reserved.
Talon Protocol: This project is publicly viewable as a reference, which does not grant an open-source license. Prior written permission is required for copying, redistribution, modification, or commercial implementation.
Liability: The authors assume no liability for any errors or damages resulting from the use of the published code or demo.

© 2027 Cs-Aion Labor (Aurys84) – Minden jog fenntartva. / All rights reserved.
