Local Llama 3 API
Prosty wrapper FastAPI dla lokalnego modelu Llama 3 uruchomionego w Ollama. Projekt tworzy REST API endpoint, który pozwala na wysyłanie promptów do modelu i otrzymywanie odpowiedzi w czasie rzeczywistym poprzez streaming.

Główne zalety:

    1. Streaming odpowiedzi w czasie rzeczywistym.

    2. Interaktywna dokumentacja API (Swagger UI).

    3. Możliwość rozbudowy o autentykację, rate limiting, logging.

a) Wymagania systemowe.
    Przed rozpoczęciem upewnij się, że masz zainstalowane:

    Python 3.8 lub nowszy
    Ollama (aplikacja do uruchamiania lokalnych modeli LLM)
    Co najmniej 8GB RAM (zalecane 16GB dla płynnej pracy)
    Około 4-5GB wolnego miejsca na dysku dla modelu Llama 3

b) Instalacja.

    1. Zainstaluj Ollama
    Pobierz ze strony https://ollama.ai i zainstaluj.

    2. Pobierz model
    ollama pull llama3

    3. Zainstaluj biblioteki Python
    pip install fastapi uvicorn requests pydantic

c) Uruchomienie.

    Terminal 1 - Ollama
    ollama serve

    Terminal 2 - FastAPI
    uvicorn main:app --reload

    Uruchomienie z terminala w VSC.
    python -m uvicorn app.main:app --reload

    API dostępne na: http://localhost:8000

    Generowanie promptów:
    http://127.0.0.1:8000/docs#/default/generate_generate_post

d) Testowanie.

    Przez przeglądarkę
    http://localhost:8000/docs

    Przez curl
    bashcurl -X POST http://localhost:8000/generate -H "Content-Type: application/json" -d "{\"prompt\": \"Cześć!\"}"


e) Konfiguracja.

    Zmiana portu
    bashuvicorn main:app --reload --port 8080

f) Zmiana modelu.

    W pliku main.py zmień "model": "llama3" na inny model (llama3.1, mistral, phi, codellama).
    Dodatkowe parametry
    pythonpayload = {
        "model": "llama3",
        "prompt": prompt,
        "stream": True,
        "temperature": 0.7,
        "num_predict": 500
    }

g) Rozwiązywanie problemów
    Ollama nie odpowiada - sprawdź czy działa komendą:
    bashcurl http://localhost:11434/api/generate -d '{"model":"llama3","prompt":"test","stream":false}'
    Port zajęty - użyj innego portu lub znajdź proces:
    bash# Windows
    netstat -ano | findstr :8000

    # macOS/Linux
    lsof -i :8000
    Model nie znaleziony - sprawdź listę i pobierz ponownie:
    bashollama list
    ollama pull llama3
    CORS errors - dodaj middleware w main.py:
    pythonfrom fastapi.middleware.cors import CORSMiddleware

    app.add_middleware(
        CORSMiddleware,
        allow_origins=["*"],
        allow_methods=["*"],
        allow_headers=["*"],
    )
h) Linki

    FastAPI: https://fastapi.tiangolo.com
    Ollama API: https://github.com/ollama/ollama/blob/main/docs/api.md
    Modele: https://ollama.ai/library

python3 -m venv .venv
source .venv/bin/activate
