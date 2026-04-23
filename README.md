# Quick-system-monitor
[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

Prosty, lekki **monitor systemu CLI** do codziennego użytku na komputerze. Wyświetla w czasie rzeczywistym użycie CPU, RAM, dysku, I/O sieci oraz top procesy. Idealny do monitorowania zasobów bez ciężkich narzędzi jak Menedżer Zadań.

## Funkcje
- Statystyki odświeżane co 2 sekundy w czasie rzeczywistym
- Użycie CPU, pamięci, dysku (główny), sieci wysłane/odebrane
- Top 5 procesów według CPU
- Wieloplatformowy (Windows/Linux/macOS)
- Kolorowy output w terminalu
- Wyjście klawiszem 'q'

## Instalacja
1. Sklonuj/Pobierz repozytorium:
   ```
   git clone <your-repo-url>
   cd quick_system_monitor
   ```

2. Utwórz środowisko wirtualne (zalecane):
   ```
   python -m venv venv
   # Windows:
   venv\\Scripts\\activate
   # Linux/macOS:
   source venv/bin/activate
   ```

3. Zainstaluj zależność:
   ```
   pip install psutil
   ```

## Użycie
```
python main.py
```

- Statystyki odświeżają się automatycznie.
- Naciśnij `q` aby wyjść.
- Działa w dowolnym terminalu (CMD, PowerShell, terminal VSCode).

## Zrzuty ekranu


## Dostosowanie
Edytuj `main.py`:
- Zmień interwał odświeżania.
- Dodaj więcej statystyk (bateria, temperatury za pomocą dodatkowych wywołań psutil).
- Wersja GUI? Użyj biblioteki `rich` lub `textual`.

## Licencja
MIT - Wolno używać/modyfikować!

## Autor
Stworzone z ❤️ przy użyciu Python & psutil.
