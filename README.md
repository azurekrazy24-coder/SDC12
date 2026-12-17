# Latihan CI/CD

## Menjalankan secara lokal

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pre-commit install

ruff check .
black --check .
pytest --cov=. --cov-report=term-missing --cov-fail-under=80
```

## Ringkasan pipeline CI

Workflow `.github/workflows/ci.yml` berjalan pada push ke `main` dan pada Pull Request ke `main`:

1. Lint dengan Ruff
2. Cek format dengan Black
3. Test dengan pytest beserta pengukuran coverage
4. Upload laporan coverage ke Codecov

## Threshold coverage

Minimal **80%**. Jika coverage di bawah angka ini, pipeline gagal. File test tidak ikut dihitung.
