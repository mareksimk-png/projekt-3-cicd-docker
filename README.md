# CI/CD pipeline s Dockerem a AWS ECR: Projekt 3

Portfolio projekt, který ukazuje, jak se změna v kódu automaticky otestuje, zabalí do Docker image a nahraje do AWS. Navazuje na [Projekt 1 (infrastruktura v Terraformu)](https://github.com/mareksimk-png/prkt-aws-infra) a [Projekt 2 (monitoring)](https://github.com/mareksimk-png/projekt-2-observability).

## 🎯 Business problém

Když vývojář nasazuje aplikaci ručně, snadno se stane, že se zapomene spustit testy, že se nasadí jiná verze, než se myslelo, nebo že se nedá zjistit, co přesně na serveru běží. Každé ruční nasazení je pomalé a náchylné k chybám.

Tento projekt to řeší **CI/CD pipeline**: po každé změně v hlavní větvi se automaticky spustí testy, a když projdou, vznikne Docker image označený přesnou verzí kódu a uloží se do registru AWS ECR. Odtud jej může kdokoli nasadit.

## 🏗️ Architektura

```
  vývojář
     │  git push / pull request
     ▼
┌─────────────────────────── GitHub Actions ───────────────────────────┐
│                                                                       │
│  1) test                           2) build-and-push                  │
│     • nainstaluje závislosti          (jen push do main, jen když     │
│     • spustí pytest                    testy prošly)                  │
│            │ ✅ prošly                • přihlásí se do AWS            │
│            └──────────────────────▶   • sestaví Docker image          │
│                                       • nahraje ho do ECR            │
└───────────────────────────────────────────────┬───────────────────────┘
                                                ▼
                              AWS ECR (eu-central-1)
                              repozitář projekt-3-cicd-app
                              image:  <hash commitu>  a  latest
                              (vytvořeno Terraformem, kontrola
                               zranitelností při každém nahrání)
```

## 🛠️ Použité technologie

- **Python 3.11 + Flask**: jednoduchá webová aplikace se dvěma adresami (`/` a `/health`)
- **pytest**: automatické testy
- **Docker**: balení aplikace do image
- **GitHub Actions**: CI/CD pipeline (`.github/workflows/ci.yml`)
- **AWS ECR**: privátní registr pro Docker image
- **Terraform**: vytvoření ECR repozitáře jako kód (modul `ecr`)

## 🔑 Klíčová rozhodnutí

| Rozhodnutí | Důvod |
|-----------|-------|
| Build a nahrání do ECR až po úspěšných testech (`needs: test`) | Chybná verze se nikdy nedostane do registru |
| Nahrání jen při pushi do `main`, ne u pull requestů | Pull request se otestuje, ale neznečistí registr nedokončenými verzemi |
| Image se značí hashem commitu a navíc `latest` | Hash umožní přesně vědět, jaký kód v image je, a vrátit se ke starší verzi. `latest` je pohodlný odkaz na nejnovější |
| ECR vytvořen Terraformem, ne ručně v konzoli | Opakovatelné, zdokumentované v kódu a verzované v Gitu |
| `scan_on_push` v ECR | Každý nahraný image se automaticky zkontroluje na známé zranitelnosti |
| Tajné údaje v GitHub Secrets | Přihlašovací údaje nejsou v kódu ani v repozitáři |
| Lehký základní image `python:3.11-slim` | Menší image, rychlejší stahování a menší prostor pro útok |
| Závislosti se kopírují a instalují před zbytkem kódu | Docker použije cache, takže se při změně kódu závislosti neinstalují znovu |

## 📁 Struktura projektu

```
.
├── app/
│   ├── app.py              # Flask aplikace (/ a /health)
│   ├── test_app.py         # testy aplikace
│   ├── requirements.txt    # závislosti (Flask, pytest)
│   └── Dockerfile          # návod, jak aplikaci zabalit
├── terraform/
│   ├── main.tf             # volá modul ecr
│   ├── provider.tf         # AWS provider
│   ├── variables.tf        # region, název projektu
│   ├── outputs.tf          # URL repozitáře
│   └── modules/ecr/        # modul: ECR repozitář
└── .github/workflows/
    └── ci.yml              # CI/CD pipeline
```

## 🚀 Jak to spustit

### Předpoklady

- Python 3.11, Docker, Terraform >= 1.0.0
- AWS účet a nakonfigurované AWS CLI (`aws configure`) pro část s Terraformem

### 1) Aplikace a testy lokálně

```bash
cd app
pip install -r requirements.txt
pytest test_app.py -v        # spustí testy
python app.py                # aplikace poběží na http://localhost:5000
```

### 2) Docker lokálně

```bash
cd app
docker build -t projekt-3-app .
docker run -p 5000:5000 projekt-3-app
# otevři http://localhost:5000 a http://localhost:5000/health
```

### 3) Vytvoření ECR repozitáře (Terraform)

```bash
cd terraform
terraform init
terraform plan
terraform apply
# výstup ecr_repository_url ukáže adresu repozitáře
```

### 4) Nastavení pipeline

V repozitáři na GitHubu: **Settings → Secrets and variables → Actions** a přidej:

| Secret | Hodnota |
|--------|---------|
| `AWS_ACCESS_KEY_ID` | přístupový klíč AWS uživatele s právem nahrávat do ECR |
| `AWS_SECRET_ACCESS_KEY` | tajný klíč k němu |
| `AWS_REGION` | `eu-central-1` |
| `ECR_REPOSITORY` | `projekt-3-cicd-app` |

Po dalším pushi do `main` se pipeline spustí sama a v záložce **Actions** uvidíš výsledek.

### Úklid

```bash
cd terraform
terraform destroy
```

## 🔧 Co bych příště udělal jinak

Tohle jsou věci, které jsem při opakovaném čtení projektu poznal jako zlepšení:

- **Přihlášení k AWS přes OIDC místo trvalých klíčů.** Dlouhodobé klíče uložené v GitHubu jsou riziko, kdyby unikly. OIDC dá pipeline jen krátkodobé oprávnění.
- **Image sestavit jen jednou.** Pipeline teď staví image dvakrát (pro hash a pro `latest`). Stačí jednou sestavit a druhý tag přidat příkazem `docker tag`.
- **Nespouštět aplikaci jako root a použít produkční server.** Dockerfile spouští vývojový server Flasku. Do produkce patří Gunicorn a běh pod neprivilegovaným uživatelem.
- **Neměnné tagy v ECR** (`IMMUTABLE`), aby se hash jednou nahraného image nedal přepsat.
- **Vzdálený stav Terraformu** (S3), jako v Projektu 1, aby stav nezůstal jen na jednom počítači.
- **Další krok pipeline:** automatické nasazení image na server (například na EC2 z Projektu 1).
