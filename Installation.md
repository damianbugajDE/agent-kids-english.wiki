# 🛠️ Instalacja i Uruchomienie Środowiska

Poniższa instrukcja przeprowadzi Cię przez proces konfiguracji środowiska programistycznego z wykorzystaniem menedżera pakietów **`uv`**.

## 📋 Wymagania wstępne
* Zainstalowany **Python** (wersja 3.10 lub nowsza).
* Zainstalowany menedżer pakietów **`uv`** (jeśli go nie masz, możesz go zainstalować poleceniem: `pip install uv` lub zgodnie z [oficjalną dokumentacją](https://github.com/astral-sh/uv)).

---

## 🚀 Instrukcja krok po kroku

### 1. Sklonowanie i konfiguracja repozytorium
Otwórz terminal w wybranym katalogu i pobierz projekt:
```bash
git clone [https://github.com/TWOJA_NAZWA_UZYTKOWNIKA/TWOJA_NAZWA_REPO.git](https://github.com/TWOJA_NAZWA_UZYTKOWNIKA/TWOJA_NAZWA_REPO.git)
cd TWOJA_NAZWA_REPO

# Utworzenie wirtualnego środowiska
uv venv

# Aktywacja środowiska (opcjonalnie, uv potrafi też uruchamiać komendy bez aktywacji)
# Windows (PowerShell): .venv\Scripts\Activate.ps1
# macOS / Linux: source .venv/bin/activate

# Instalacja biblioteki spaCy oraz klienta AI
uv add spacy openai

# Pobranie modelu językowego dla spaCy
uv run python -m spacy download en_core_web_sm

# Konfiguracja zmiennych środowiskowych
OPENAI_API_KEY="twój-klucz-api-tutaj"

# Uruchomienie aplikacji
uv run python main.py