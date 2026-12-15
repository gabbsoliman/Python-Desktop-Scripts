# Progress Bar

## Description

A small desktop script built with Python's Tkinter that shows an animated progress bar in a compact window. The window contains a determinate `ttk.Progressbar` and a **Start** button. When you click **Start**, the bar fills from 0 to 100% in small steps (2% every 50 milliseconds), using Tkinter's `after()` scheduler so the interface stays responsive while it animates.

**Features**

- 350×120 window titled "Progress Bar"
- Determinate progress bar with a maximum of 100
- Start button that triggers the animation
- No external dependencies

**Usage**

```bash
python progress_bar.py
```

## Compatibility

| Requirement | Details |
|---|---|
| Python | 3.x |
| Dependencies | None (uses the standard library: `tkinter`, `tkinter.ttk`) |
| Windows | Supported (Tkinter is included with the standard Python installer) |
| macOS | Supported (Tkinter is included with the python.org installer) |
| Linux | Supported; you may need to install Tkinter separately, e.g. `sudo apt install python3-tk` |
