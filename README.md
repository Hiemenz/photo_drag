# photo_drag

A 2020 desktop automation script. `photo_drag.py` uses `pyautogui` and `schedule` to click back and forth between a Google Photos tab and a folder tab, reload the page, and drag photos across. It runs once a day at 19:30. The click positions are hard-coded for one screen layout.

```bash
pip install pyautogui schedule
python3 photo_drag.py
```
