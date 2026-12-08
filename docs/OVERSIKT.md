# SmartMoney-Tracker-2026 – oversikt

> **Status: tidlig prototype / plassholderkode.** Repoet inneholder ikke et fungerende produkt ennå.
> Denne filen er lagt til 2026-12-08 som standarddokumentasjon. Den beskriver hva som faktisk finnes i koden, ikke hva README-en lover.

> **Ikke finansiell rådgivning.** All data i koden er faste eksempler. Ingenting her er et investeringsgrunnlag, og ingen ekte handel utføres.

## Hva repoet er ment å bli

Track Smart Money & Whale Wallets - AI Insights for Retail Traders 2026

Se `README.md` for den opprinnelige produktbeskrivelsen. Funksjonene og prisene der er planer.

## Hva koden gjør i dag

`tracker.py` har `get_whale_moves()` som returnerer en fast, påfunnet «hval»-transaksjon med et forkortet adresseeksempel.

## Kjente mangler

- Ingen blokkjededata hentes, og ingen lommebøker følges.
- Det finnes ingen requirements.txt ennå.
- Ingen testdekning av logikk (bare syntakssjekk, se under).

## Slik kjører du

```bash
python3 -m venv .venv && source .venv/bin/activate
python tracker.py
```

## Struktur

```
├── tracker.py
│
├── .github/workflows/ci.yml   (ny, standardfil)
├── docs/OVERSIKT.md   (ny, standardfil)
├── tests/test_smoke.py   (ny, standardfil)
├── .gitignore   (ny, standardfil)
└── LICENSE   (ny, standardfil)
```

## Tester og CI

Røyktesten sjekker bare at filene har gyldig syntaks. Den kjører ikke koden.

```bash
python -m pip install pytest
python -m pytest -q tests
```

GitHub Actions kjører det samme ved hver push og pull request (`.github/workflows/ci.yml`).

## Veikart

- [ ] Velg datakilde (for eksempel åpen blokkjede-API)
- [ ] Hent og vis ekte transaksjoner for en gitt offentlig adresse
- [ ] Legg til requirements.txt og tester

## Lisens

MIT. Se `LICENSE`.
