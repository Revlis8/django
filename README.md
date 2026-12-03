# Gestion Cabinet Médical — Django 5.2

Application web de gestion de cabinet médical construite avec **Django 5.2** et **Python 3.14**, dotée d'une interface légère, réactive et sans dépendances CDN externes.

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

## Démarrage rapide (`methode_uv`)

```bash
cd methode_uv
uv sync
uv run python manage.py migrate
uv run python manage.py runserver
```

Ou avec `pip` / `venv` :

```powershell
cd methode_uv
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install "django==5.2.*"
python manage.py migrate
python manage.py runserver
```
