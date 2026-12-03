# Cabinet Médical — Django 5.2 (Édition Gothique)

Application web de gestion de cabinet médical développée avec **Django 5.2** et **Python 3.14**, dotée d'une interface **Dark Gothic** (obsidienne, velours cramoisi et or vieilli) entièrement locale — **zéro dépendance CDN externe**.

---

## Aperçu de l'interface

### Tableau de bord
![Tableau de bord](screenshots/01_dashboard.png)

### Planning des Rendez-vous
![Planning des Rendez-vous](screenshots/02_appointments.png)

### Équipe Médicale
![Nos Médecins](screenshots/03_doctors.png)

### Dossiers Patients
![Dossiers Patients](screenshots/04_patients.png)

### Prise de Rendez-vous
![Nouveau Rendez-vous](screenshots/05_new_appointment.png)

### Enregistrement d'un Patient
![Nouveau Patient](screenshots/06_new_patient.png)

---

## Fonctionnalités

* **Tableau de bord** : statistiques en direct (médecins, patients, rendez-vous), prochains rendez-vous et médecins de garde.
* **Gestion des Rendez-vous (`AppointmentApp`)** : création de consultations avec validation de date future, durée, motif, pièce jointe PDF (ordonnance) et filtrage instantané par recherche ou statut (`En attente`, `Confirmé`, `Annulé`).
* **Gestion des Comptes (`AccountApp`)** : modèle utilisateur personnalisé (`AUTH_USER_MODEL = "AccountApp.User"`), fiches médecins avec spécialités et numéro d'ordre, fiches patients avec validation du CIN (8 chiffres), téléphone (8 chiffres) et date de naissance passée.
* **Interface rapide & autonome** : CSS, SVG et filtrage JS embarqués localement dans les templates pour des temps de réponse de l'ordre de quelques dizaines de millisecondes.

---

## Structure du dépôt

* `methode_uv/` — Application complète (`AccountApp`, `AppointmentApp`, `config`, `templates`, `pyproject.toml`, `uv.lock`).
* `methode_pip/` — Projet Django 5.2 minimal de démarrage (`requirements.txt`).
* `screenshots/` — Captures d'écran de l'interface.

---

## Démarrage rapide

### Avec `uv` (recommandé)

```bash
cd methode_uv
uv sync
uv run python manage.py migrate
uv run python manage.py createsuperuser
uv run python manage.py runserver
```

### Avec `venv` + `pip`

```powershell
cd methode_uv
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install "django==5.2.*"
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Accédez ensuite à `http://127.0.0.1:8000/` (interface) et `http://127.0.0.1:8000/admin/` (administration Django).
