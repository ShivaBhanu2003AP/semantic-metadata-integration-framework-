
# Semantic FAIR Integrator — Django (Advanced)

End-to-end Django app with:
- Harvest (DataCite DOI, Zenodo ID/DOI, Figshare ID, OSF Node)
- Parsing & Normalization
- Ontology Alignment (schema.org/DCAT)
- RDF Graph (Turtle)
- SHACL Validation (pySHACL)
- FAIRness chart (Chart.js)
- SPARQL UI (RDFlib engine)
- Bundle artifacts (.zip)
- Optional Apache Jena Fuseki upload (set env `FUSEKI_ENDPOINT`)

## Quick start
```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cd semantic_fair_project
python manage.py migrate
python manage.py runserver 0.0.0.0:8000
# open http://127.0.0.1:8000
```

## Docker (app + Fuseki)
```bash
docker compose up --build
# App:    http://localhost:8000
# Fuseki: http://localhost:3030 (dataset /ds)
```
To enable the “Upload to Fuseki” button, set `FUSEKI_ENDPOINT=http://fuseki:3030/ds` (Docker) or `http://localhost:3030/ds` (local).

## Notes
- External API calls are wrapped in try/except; offline mode works via CSV/JSON uploads.
- Only CSV/JSON accepted to avoid parser errors.
- Per-run output folders prevent file name collisions.
- SHACL errors are shown without crashing the app.
