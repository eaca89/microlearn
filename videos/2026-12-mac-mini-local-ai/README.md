# Mac buy-checker for local AI

The free sheet from the Microlearn video **Mac Mini vs Mac Studio for Local AI: Which Memory to Buy**.
▶️ Watch: https://youtu.be/nyfV8C80qck

![The buy-checker](buy-checker.png)

Pick the model you want and how long your chats are. The sheet tells you how much memory your Mac needs and roughly how fast each Mac mini and Mac Studio will run it.

## Two ways to use it
- **`buy_checker.xlsx`**: open it in Excel, Numbers, LibreOffice or Google Sheets (File → Import). Change the two yellow cells; the formulas do the rest.
- **`buy_checker.html`**: download it and open it in any browser. Same numbers, nothing to install, nothing sent anywhere.

## The rule behind it
```
memory you need  = (model file at 4-bit + chat memory) ÷ 0.75
chat memory      ≈ tokens × 64 KB
top speed        ≈ memory bandwidth ÷ model file size   (tokens a second, a ceiling: real speed is lower)
```
- **÷ 0.75:** by default macOS lets the graphics part use about three quarters of the memory; the rest is macOS's share.
- **64 KB per token** was measured on a ~27B model; bigger models use more.
- **Memory decides what fits. Bandwidth decides how fast it runs.** A 64 GB and a 32 GB Mac run the same model at the same speed if it fits in both.
- **Mixture-of-experts models** only read a small slice of the file per token, so they run much faster than this ceiling says (one test on a 32 GB Mac mini: ~14 tok/s on a regular model, ~70 on a mixture-of-experts one).

## The Macs (Apple specs, Dec 2026: check apple.com before you buy)
| Mac | Chip | Reads | Memory you can order |
|---|---|---|---|
| Mac mini | M6 | 170 GB/s (153 on the 16 GB) | 16 · 24 · 32 GB |
| Mac mini | M5 Pro | 307 GB/s | 24 · 48 · 64 GB |
| Mac Studio | M5 Max | up to 614 GB/s | up to 128 GB |
| Mac Studio | M5 Ultra | ~1,200 GB/s | up to 512 GB |

Model sizes and speeds are estimates. Prices and specs change: the rule doesn't.
