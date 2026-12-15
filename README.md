# Time Calculator

A Windows tray app for answering questions like "What time will it be 95 minutes from now?" Enter a starting date and time or let the widget follow the system clock. Add or subtract days, hours, and minutes to get a new timestamp.

[Download TimeCalculator.exe](https://github.com/WesternEugene/time-calculator/releases/latest) · [Source code](main.py) · [MIT license](LICENSE)

## Try a calculation

Turn off automatic time updates to enter a fixed start. Use `DD.MM.YYYY` for the date and `HH:MM` or `HH:MM:SS` for the time. Leave unused offsets blank and click the calculate button.

| Start | Days | Hours | Minutes | Result |
| --- | --- | --- | --- | --- |
| `31.12.2026 23:30` | 0 | 0 | 95 | `01.01.2027 01:05:00` |
| `01.03.2026 00:15` | 0 | 0 | -30 | `28.02.2026 23:45:00` |
| `12.05.2026 09:00` | 1 | -2 | 0 | `13.05.2026 07:00:00` |

The widget follows the Windows light or dark theme. The close button hides it in the tray. Use the tray menu to restore the window, toggle startup with Windows, or quit. The interface is in Russian.

## Run from source

Use Python 3 on Windows with a virtual environment active. CustomTkinter draws the widget, pystray handles the tray menu, and Pillow loads the icon.

```powershell
python -m pip install -r requirements.txt
python main.py
```

## Build a standalone executable

Run PyInstaller from the repository root so it can find [icon.ico](icon.ico).

```powershell
python -m pip install pyinstaller
python -m PyInstaller --noconsole --onefile --icon=icon.ico --add-data "icon.ico;." --name TimeCalculator main.py
```

The packaged application is written to `dist\TimeCalculator.exe`.
