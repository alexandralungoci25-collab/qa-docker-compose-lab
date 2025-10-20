# REZOLVARE — qa-docker-compose-lab

Acest repository conține `compose.yaml` și pașii pentru rularea laboratorului QA Docker Compose.

## Pași de rulare

0) Clonează repo-ul:
git clone https://github.com/alexandralungoci25-collab/qa-docker-compose-lab.git
cd qa-docker-compose-lab

1) Pornește stack‑ul
docker compose up -d

2) Verifică starea
docker compose ps

3) Accesează Adminer
Deschide http://localhost:8888 în browser.
Conectare:
System: PostgreSQL
Server: db
Username: qa_user
Password: qa_pass
Database: qa_db

4) Creează tabelul de test (din Adminer -> SQL command):
CREATE TABLE tests (id INT);

 Screenshot de validare

## Curățare mediul (inclusiv volumul de date)

```bash
docker compose down -v
```

De ce este important `-v` pentru un flux QA?

Flag‑ul `-v` șterge volumele anonime sau declarate în `compose.yaml` (în cazul nostru `db-data`), ceea ce asigură medii curate și reproductibile la fiecare rulare. Fără `-v`, datele persistă între testări și pot masca defecte, lucru nedorit în testele de integrare/QA.
