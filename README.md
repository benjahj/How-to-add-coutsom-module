# Guide: Installer custom moduler i Bitfocus Companion (companion-pi)

Denne guide beskriver hvordan du installerer custom Companion-moduler fra GitHub
paa en Linux-server som koerer companion-pi.

---

## Forudsaetninger

- SSH-adgang til serveren
- Modulet skal ligge paa GitHub (eller som en mappe med korrekt struktur)
- Node.js og npm skal vaere installeret paa serveren

---

## Trin-for-trin

### 1. SSH ind paa serveren

Aabn en terminal og forbind:

```
ssh BRUGERNAVN@SERVER-IP
```

Eksempel:

```
ssh minbruger@192.168.1.100
```

---

### 2. Gaa til modul-mappen

Alle custom moduler ligger i:

```
cd /opt/companion-module-dev
```

---

### 3. Klon modulet fra GitHub

```
sudo git clone https://github.com/GITHUB-BRUGERNAVN/MODUL-NAVN.git
```

Eksempel:

```
sudo git clone https://github.com/eksempel/mit-custom-modul.git
```

---

### 4. Ret ejerskab saa du kan koere npm

Erstat `DIN-BRUGER` med dit brugernavn paa serveren:

```
sudo chown -R DIN-BRUGER:DIN-BRUGER /opt/companion-module-dev/MODUL-NAVN
```

Eksempel:

```
sudo chown -R minbruger:minbruger /opt/companion-module-dev/mit-custom-modul
```

---

### 5. Installer dependencies med npm

```
cd /opt/companion-module-dev/MODUL-NAVN
npm install
```

Eksempel:

```
cd /opt/companion-module-dev/mit-custom-modul
npm install
```

---

### 6. Ret runtime-version i manifest (hvis noedvendigt)

Companion-pi kraever `node22`. Hvis modulet er bygget til `node18`, skal du rette det.

Aabn filen:

```
nano companion/manifest.json
```

Find linjen:

```json
"type": "node18"
```

Aendr den til:

```json
"type": "node22"
```

Gem filen (Ctrl+O, Enter, Ctrl+X).

Alternativt kan du goere det med en enkelt kommando:

```
sed -i 's/node18/node22/g' companion/manifest.json
```

---

### 7. Giv ejerskab til companion-brugeren

Companion-servicen koerer som brugeren `companion`, saa den skal eje filerne:

```
sudo chown -R companion:companion /opt/companion-module-dev/MODUL-NAVN
```

Eksempel:

```
sudo chown -R companion:companion /opt/companion-module-dev/mit-custom-modul
```

---

### 8. Genstart Companion

```
sudo systemctl restart companion
```

---

### 9. Verificer at modulet er loaded

```
sudo journalctl -u companion --no-pager | grep -i "SOEGE-ORD"
```

Eksempel:

```
sudo journalctl -u companion --no-pager | grep -i "custom"
```

Du boer se noget lignende:

```
Connection: mit-custom-modul: Manufacturer: Product Name (Dev)
```

`(Dev)` betyder at modulet er loaded fra /opt/companion-module-dev mappen.

---

## Komplet eksempel (alle kommandoer samlet)

```bash
# SSH ind paa serveren
ssh minbruger@192.168.1.100

# Klon modulet
cd /opt/companion-module-dev
sudo git clone https://github.com/eksempel/mit-custom-modul.git

# Ret ejerskab midlertidigt saa du kan koere npm
sudo chown -R minbruger:minbruger mit-custom-modul

# Installer dependencies
cd mit-custom-modul
npm install

# Ret runtime til node22 (hvis noedvendigt)
sed -i 's/node18/node22/g' companion/manifest.json

# Giv ejerskab til companion-brugeren
sudo chown -R companion:companion /opt/companion-module-dev/mit-custom-modul

# Genstart Companion
sudo systemctl restart companion

# Tjek at modulet er loaded
sudo journalctl -u companion --no-pager | grep -i "custom"
```

---

## Opdater et eksisterende modul

Hvis modulet er opdateret paa GitHub:

```bash
cd /opt/companion-module-dev/MODUL-NAVN
sudo -u companion git pull
sudo -u companion npm install
sudo systemctl restart companion
```

---

## Fjern et modul

```bash
sudo rm -rf /opt/companion-module-dev/MODUL-NAVN
sudo systemctl restart companion
```

---

## Fejlsoegning

Hvis et modul ikke loader, tjek loggen for fejl:

```bash
sudo journalctl -u companion --no-pager | grep -i error
```

Typiske problemer:

- **Manifest validation failed**: Runtime-type er forkert. Ret `node18` til `node22` i `companion/manifest.json`
- **Permission denied**: Koer `sudo chown -R companion:companion /opt/companion-module-dev/MODUL-NAVN`
- **Module not found**: npm install er ikke koert. Koer `npm install` i modul-mappen
