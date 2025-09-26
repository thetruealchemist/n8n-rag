# n8n-RAG 
*Lokales Test-Setup mit Docker, Qdrant & Postgres + Ollama*

> **Kurzfassung:** Du startest Qdrant, Postgres und n8n mit **Docker Compose**.  
> **Ollama läuft separat** auf deinem Mac.  
> **Ergebnis:** Ein 100% lokales Playground-Setup für RAG/Agent-Workflows, simpel, privat & reproduzierbar.
> Keine Cloud, keine externen APIs: Alle Daten verbleiben ausschließlich auf deinem Mac (für private Daten geeignet).
---

## Inhalt

- [Schritte](#-schritt-für-schritt)
  - [1) Docker Desktop installieren](#1-docker-desktop-installieren)
  - [2) Ollama installieren (außerhalb von Docker)](#2-ollama-installieren-außerhalb-von-docker)
  - [3) Repo holen](#3-repo-holen)
  - [4) .env anlegen](#4-env-anlegen)
  - [5) Container starten](#5-container-starten)
  - [6) n8n öffnen & Credentials setzen](#6-n8n-öffnen--credentials-setzen)
- [Nützliche Adressen](#-nützliche-adressen)
- [Steuern](#-update--stop--cleanup)
- [Hinweise](#-wichtige-hinweise)

---

## Schritte

### 1) Docker Desktop installieren
- Lade **Docker Desktop für Mac**: [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/)  
- Installieren, starten, ggf. einmal durch den Erst-Setup klicken.

### 2) Ollama installieren (außerhalb von Docker)
- Lade **Ollama**: [ollama.com/download](https://ollama.com/download)  
- Installieren und starten (Ollama läuft als lokaler Dienst).  
- **Modelle ziehen** (Terminal öffnen):
  ```bash
  ollama pull llama3.2:3b
  ollama pull nomic-embed-text:v1.5
  ```

### 3) Repo holen
```bash
git clone https://github.com/thetruealchemist/n8n-rag.git
cd n8n-rag
```

### 4) `.env` anlegen
```bash
cp .env.example .env
```
Öffne `.env` im Editor und prüfe/ändere bei Bedarf.

### 5) Container starten
```bash
docker compose up -d
```

### 6) n8n öffnen & Credentials setzen
- n8n UI: [http://localhost:5678](http://localhost:5678)

Lege in n8n **Credentials** an (einmalig):

- **Ollama**  
  - **URL:** `http://host.docker.internal:11434`  
  - (kein API-Key nötig)  
  - _Warum so?_ n8n läuft **im Container**, Ollama läuft **auf deinem Mac** → `host.docker.internal` ist die Brücke dorthin.

- **Qdrant**  
  - **Base URL:** `http://qdrant:6333`  
  - (kein API-Key nötig)  
  - _Warum so?_ Innerhalb von Docker Compose sprechen sich Services über **Service-Namen** an (`qdrant` statt `localhost`).

- **Postgres** (nur wenn du **eigene** Daten wie Chat-History direkt anschauen willst)  
  - **Host:** `postgres`  
  - **Port:** `5432`  
  - **Database:** `${POSTGRES_DB}` (aus deiner `.env`)  
  - **User:** `${POSTGRES_USER}`  
  - **Password:** `${POSTGRES_PASSWORD}`  
  - **SSL:** Disable

---

## Nützliche Adressen

- **n8n UI:** <http://localhost:5678>  
- **Qdrant Dashboard:** <http://localhost:6333/dashboard>  
- **Postgres (pgAdmin lokal):** Host `localhost`, Port `${POSTGRES_HOST_PORT}` (z.B. 5433)

---

---

## Steuern

**Stoppen (Container angehalten, Daten bleiben):**
```bash
docker compose down
```

**Neu starten:**
```bash
docker compose up -d
```

**Images aktualisieren (bei gepinnten Tags nur, wenn es neue Images dazu gibt):**
```bash
docker compose pull
docker compose up -d
```

**Alles löschen (inkl. Volumes/Daten – Vorsicht!):**
```bash
docker compose down -v
```

---

## Hinweise

- **Nur Mac:** Dieses README gilt **nur für macOS**. Unter Windows/Linux sind Wege/Ports teils anders (v.a. `host.docker.internal`).  
- **Nicht für Produktion:** Kein Reverse-Proxy, kein Backup-Plan, keine Härtung.  

---

Viel Spaß beim Ausprobieren!
