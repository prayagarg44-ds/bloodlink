# BloodLink

> Others find blood in an emergency. BloodLink stops the emergency before it starts.

BloodLink is a bilingual (English/Hindi) prototype for planning blood readiness before emergencies. It connects hospitals, donors, patients/families, blood banks, and donation organizations through a shared workflow.

**Prototype only:** the data is fictional, alerts are simulated, and red-cell/platelet compatibility and eligibility rules are simplified. Blood bank professionals must make all real medical decisions.

## Features

- Department login routes hospital, blood bank, donor, and organization accounts to their dashboards. Patients can look up a Patient Code without an account.
- Hospital procedure planning and emergency requests for red cells or platelets, with Red/Amber/Green readiness.
- Donor sign-up, automatic demo eligibility checks, donation-slot requests, and blood-bank scheduling.
- Blood bank stock management, appointment review, donation recording, and configurable demo eligibility rules.
- Organization dashboard for viewing open needs, inviting eligible members, and requesting donation camps.
- English and Hindi interface.
- Offline, single-file phone version at `mobile/index.html`.

## Run the Flask app

Requires Python 3.9 or later.

### Windows PowerShell

```powershell
cd bloodlink
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python app.py
```

### macOS / Linux

```bash
cd bloodlink
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py
```

Open <http://127.0.0.1:5000> in your browser. Stop the server with `Ctrl+C`.

The app creates and seeds `bloodlink.db` on first run. Use **Reset demo** in the app footer to restore sample data. The database file is ignored by Git.

## Demo accounts

| Role | Username | Password |
|---|---|---|
| Hospital staff | `hospital` | `hospital123` |
| Blood bank admin | `bloodbank` | `bank123` |
| Organization — Seva Youth Club | `seva` | `org123` |
| Organization — TechNova | `technova` | `org123` |
| Donor | first name, e.g. `arjun`, `priya`, `kabir` | `donor123` |
| Patient / family | Enter a Patient Code such as `BL-101` | No password |

All demo names, phone numbers, procedures, and stock are fictional.

## Phone version

Open `mobile/index.html` in a phone browser, or send that file to a phone and open it in Chrome. It runs offline and saves demo data in that browser on that device. It does not sync data between devices.

The phone file is generated from `mobile/src/app.js`, `i18n.py`, and `static/style.css`. After changing those sources, regenerate it from the project root:

```bash
python mobile/build.py
```

## Project layout

```text
app.py                  Flask routes and login/session handling
engine.py               SQLite schema, matching, appointments, and demo data
i18n.py                 English and Hindi translations
templates/              Role-specific HTML templates
static/style.css        Responsive styling
mobile/src/app.js       Offline phone app logic
mobile/build.py         Builds the self-contained mobile/index.html
mobile/index.html       Phone-ready offline app
requirements.txt        Python dependencies
```

## Configuration

Optional environment variables:

- `PORT`: server port (default `5000`)
- `BLOODLINK_DB`: SQLite database path
- `BLOODLINK_SECRET`: Flask session secret; set a persistent random value when hosting
- `BLOODLINK_DEBUG`: set to `1` for local development only

## Medical and security limitations

This is a hackathon prototype, not a clinical service. Do not enter real patient or donor information. Compatibility is simplified to ABO/Rh rules; real transfusion decisions require testing and clinical oversight. Demo credentials are public and must not be used for a deployed service. The offline phone version stores data locally and does not provide secure multi-user authentication or cross-device sync.
