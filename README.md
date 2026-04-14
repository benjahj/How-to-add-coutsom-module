# Guide: Installer custom moduler i Bitfocus Companion (companion-pi)

Denne guide beskriver hvordan du installerer custom Companion-moduler fra GitHub
på din Linux-server (adesk-server / 192.168.30.156) som kører companion-pi.

---

## Forudsaetninger

- SSH-adgang til serveren (PuTTY, terminal, etc.)
- Modulet skal ligge på GitHub (eller som en mappe med korrekt struktur)
- Node.js og npm skal vaere installeret (er det allerede)

---

## Trin-for-trin

### 1. SSH ind paa serveren

Abn en terminal og forbind:

```
ssh adesk-server@192.168.30.156
```

Password: (dit password)

---

### 2. Gaa til modul-mappen

Alle custom moduler ligger i:

```
cd /opt/companion-module-dev
```

---

### 3. Klon modulet fra GitHub

```
sudo git clone https://github.com/BRUGERNAVN/MODUL-NAVN.git
```

Eksempel:

```
sudo git clone https://github.com/benjahj/companion-module-shelly-dali-dimmer.git
```

---

### 4. Ret ejerskab saa du kan koere npm

```
sudo chown -R adesk-server:adesk-server /opt/companion-module-dev/MODUL-NAVN
```

Eksempel:

```
sudo chown -R adesk-server:adesk-server /opt/companion-module-dev/companion-module-shelly-dali-dimmer
```

---

### 5. Installer dependencies med npm

```
cd /opt/companion-module-dev/MODUL-NAVN
npm install
```

Eksempel:

```
cd /opt/companion-module-dev/companion-module-shelly-dali-dimmer
npm install
```

---

### 6. Ret runtime-version i manifest (hvis noedvendigt)

Companion-pi kraever `node22`. Hvis modulet er bygget til `node18`, skal du rette det:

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

Alternativt kan du goere det med en kommando:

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
sudo chown -R companion:companion /opt/companion-module-dev/companion-module-shelly-dali-dimmer
```

---

### 8. Genstart Companion

```
sudo systemctl restart companion
```

---

### 9. Verificer at modulet er loaded

```
sudo journalctl -u companion --no-pager | grep -i "MODUL-SØGEORD"
```

Eksempel:

```
sudo journalctl -u companion --no-pager | grep -i shelly
```

Du bør se noget lignende:

```
Connection: shelly-dali-dimmer: Shelly: Shelly DALI Dimmer Gen3 (Dev)
```

`(Dev)` betyder at det er loaded fra /opt/companion-module-dev mappen.

---

## Komplet eksempel (alt i en gang)

Her er alle kommandoer samlet for at installere et modul:

```bash
# SSH ind paa serveren
ssh adesk-server@192.168.30.156

# Klon modulet
cd /opt/companion-module-dev
sudo git clone https://github.com/benjahj/companion-module-shelly-dali-dimmer.git

# Ret ejerskab midlertidigt
sudo chown -R adesk-server:adesk-server companion-module-shelly-dali-dimmer

# Installer dependencies
cd companion-module-shelly-dali-dimmer
npm install

# Ret runtime til node22 (hvis noedvendigt)
sed -i 's/node18/node22/g' companion/manifest.json

# Giv ejerskab til companion
sudo chown -R companion:companion /opt/companion-module-dev/companion-module-shelly-dali-dimmer

# Genstart Companion
sudo systemctl restart companion

# Tjek at modulet er loaded
sudo journalctl -u companion --no-pager | grep -i shelly
```

---

## Opdater et modul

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
- **Permission denied**: Kør `sudo chown -R companion:companion /opt/companion-module-dev/MODUL-NAVN`
- **Module not found**: npm install er ikke koert. Kør `npm install` i modul-mappen

---

## Installerede moduler paa denne server

| Modul | GitHub repo |
|---|---|
| Shelly DALI Dimmer | benjahj/companion-module-shelly-dali-dimmer |
| Sonos Speakers | benjahj/Sonos-dev-modulev2 |
| Time and Day | benjahj/Companion-TimeAndDay |
| OCH Decoder | benjahj/och-decoder |
| CEC Wake TV | benjahj/Cec-wake-tv |
| Wake-on-LAN | benjahj/Wakeonlan-usermodule-companion |
| Shelly Mini Gen3 | benjahj/Shelly-mini-gen-3-v2 |
| dLive Feedback | benjahj/Feedback-dlive-dev |
