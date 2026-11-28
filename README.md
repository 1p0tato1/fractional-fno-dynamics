# What do fractional derivatives bring to FNOs?

MLDM Project 2026-2027, team PhyOps. Question 1: **do fractional derivatives lead to more accurate FNOs?**

## Run

Linux / macOS:

```bash
python3 -m venv .venv            # Debian/Ubuntu, if this fails: sudo apt install python3-venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

Windows: same steps, with `python -m venv .venv` and `.venv\Scripts\activate`.

The notebooks download their datasets from Google Drive and are set up for 500 epochs, so a GPU is
strongly recommended.

## Credits

The notebooks in [`delNO/`](delNO/) are **not our work**. They are the reference code of the paper below,
taken from [FaresBMehouachi/delNO](https://github.com/FaresBMehouachi/delNO),
Copyright (c) 2026 Fares B. Mehouachi, MIT license (see [`delNO/LICENSE`](delNO/LICENSE)).

F. B. Mehouachi and S. Jabari, *Fractional is Better: Learnable Derivative Orders in Neural Operator
Learning*, ICML 2026.

Project subject by Baptiste Mathevon and Marc Sebban.
