# 🧠 Moduł NLP (`spaCy`)

Moduł ten wykorzystuje bibliotekę **`spaCy`** do lokalnego, wstępnego przetwarzania tekstu wprowadzanego przez użytkownika. Dzięki temu system nie musi za każdym razem wysyłać prostych zapytań do zewnętrznego API, co przyspiesza działanie aplikacji i pozwala kontrolować poziom złożoności językowej wypowiedzi.

## 🛠️ Przykładowa implementacja kodu

Poniższy kod ilustruje podstawowe wykorzystanie `spaCy` w projekcie do analizy długości zdań oraz wyszukiwania docelowych słów kluczowych (np. słówek z zakresu tematycznego):

```python
import spacy

# Załadowanie podstawowego modelu językowego języka angielskiego
nlp = spacy.load("en_core_web_sm")

def analyze_user_input(text: str):
    """
    Analizuje wypowiedź użytkownika pod kątem liczby słów, 
    złożoności zdań oraz obecności kluczowych elementów.
    """
    doc = nlp(text)
    
    # Wyciąganie podstawowych statystyk
    sentence_count = len(list(doc.sents))
    token_count = len([token for token in doc if not token.is_punct])
    
    # Przykładowa walidacja długości zdania (ważne przy ADHD - unikanie ścian tekstu)
    is_too_long = token_count > 15
    
    # Ekstrakcja rzeczowników (np. do sprawdzenia, czy dziecko wymieniło obiekt)
    nouns = [token.text for token in doc if token.pos_ == "NOUN"]
    
    return {
        "sentence_count": sentence_count,
        "token_count": token_count,
        "is_too_long": is_too_long,
        "detected_nouns": nouns
    }

# Test działania funkcji
if __name__ == "__main__":
    sample_text = "I see a big cat and a small dog."
    result = analyze_user_input(sample_text)
    print("Wynik analizy spaCy:", result)