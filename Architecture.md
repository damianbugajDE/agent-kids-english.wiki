# 🏗️ Architektura Systemu

System został zaprojektowany warchitekturze modułowej, co zapewnia łatwość testowania, rozbudowy oraz utrzymania kodu. Główne założenie architektoniczne opiera się na rozdzieleniu lokalnej warstwy analitycznej (NLP) od generatywnej warstwy AI (LLM) oraz interfejsu użytkownika.

## 🔄 Przepływ danych (Data Flow)

1. **Wejście (Input):** Użytkownik (dziecko) wpisuje lub przesyła wiadomość/odpowiedź w interfejsie aplikacji.
2. **Wstępna Walidacja i Analiza (Moduł spaCy):** 
   * Tekst trafia do lokalnego parsera `spaCy`.
   * System sprawdza długość wypowiedzi, podstawową poprawność oraz wykrywa słowa kluczowe (np. nazwy zwierząt, kolory) za pomocą modułu `Matcher`.
3. **Kontekstualizacja i Prompt Engineering:** 
   * Na podstawie analizy z `spaCy` oraz historii konwersacji budowany jest odpowiednio sformatowany prompt dla modelu językowego (LLM).
4. **Generowanie Odpowiedzi (Warstwa AI & Guardrails):**
   * Model LLM generuje odpowiedź dostosowaną do poziomu CEFR A1, z zachowaniem zasad bezpieczeństwa i przyjaznego tonu (brak presji czasu, pozytywne wzmocnienia).
5. **Wyjście (Output):** Odpowiedź jest prezentowana użytkownikowi w czytelnej, minimalistycznej formie graficznej.

---

## 🧩 Schemat komponentów

* **`main.py`** – Główny punkt wejścia do aplikacji, zarządzający cyklem życia sesji.
* **`nlp_analyzer/`** – Moduł bazujący na `spaCy` odpowiedzialny za lokalną analizę składniową i ekstrakcję cech wypowiedzi dziecka.
* **`agent_core/`** – Moduł odpowiedzialny za komunikację z API modelu AI oraz obsługę systemu promptów (*system prompts*).
* **`ui/`** – Interfejs użytkownika zaprojektowany z uwzględnieniem minimalizmu poznawczego (*attention-deficit design*).