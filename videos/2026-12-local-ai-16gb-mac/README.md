# Find your Mac: what local AI fits, and how fast

The free sheet from the Microlearn video **Local AI on a 16GB Mac Mini: Why It Works (Explained Simply)**.
▶️ Watch: https://youtu.be/v2QraofL3ro

![The find-your-Mac sheet](find-your-mac.png)

Type in your Mac's memory and the model file you want to run. The sheet tells you whether it fits and roughly how fast it will run. Its starting example is the video's case: a 9-billion model (a 6 GB file) with a 16,000-token chat on a 16 GB Mac mini fits (8.2 of about 12 GB) at up to ~25 tokens a second.

## Two ways to use it
- **`find_your_mac.xlsx`**: open it in Excel, Numbers, LibreOffice or Google Sheets (File → Import). Change the yellow cells; the formulas do the rest.
- **`find_your_mac.html`**: download it and open it in any browser. Same numbers, nothing to install, nothing sent anywhere.

## The rule behind it
```
memory the AI can use = your memory × 0.75
chat memory           = chat tokens × KB per token
memory you need       = model file + chat memory        → it fits if this is ≤ what the AI can use
speed ceiling         = bandwidth ÷ GB read per token   (tokens a second)
```
- **× 0.75:** by default macOS keeps about a quarter of the memory for itself, so a 16 GB Mac gives the AI about 12 GB.
- **KB per token:** 144 KB on a regular 8B model; newer models use less (around 25).
- **GB read per token:** a regular model reads its whole file for every token. An expert-style (mixture-of-experts) model reads only its active part, about 1 GB, so it runs far faster than its file size suggests. Expert-style models land well under the ceiling (one test on a 16 GB Mac mini: about 40 tokens a second).
- **The ceiling is the most it can do.** Real speed lands at it or under it.

## The Macs in the sheet (Apple specs, Dec 2026: check apple.com before you buy)
| Mac | Reads (bandwidth) |
|---|---|
| Mac mini M6 · 16 GB | 153 GB/s |
| Mac mini M6 · 24 or 32 GB | 170 GB/s |
| Mac mini M5 Pro | 307 GB/s |
| Mac Studio M5 Max | 614 GB/s |
| Mac Studio M5 Ultra | ~1,200 GB/s |

Model sizes and speeds are estimates. Prices and specs change: the rule doesn't.
