# Flowers

**Işıktan Şakayıklar** — three translucent pink peonies woven from threads of light.
Live page: https://mohamed3lio.github.io/Flowers/

## Credit

Artwork and code: **Halil Çolak** — diamondart.dev
Source page: https://halilcolak.com/kaynak-kodlar/isiktan-sakayiklar

## What is here

| File | What it is |
| --- | --- |
| `luminous_peonies.py` | The author's original script, unmodified (778 lines, Python + NumPy + Pygame) |
| `luminous_peonies.png` | The image that script draws, 1080 × 1920 |
| `index.html` | The page: the image full-screen on black, phone-first |

## Note on the source

The source page publishes the **still-image** version of the animation: the script draws
one frame, saves it as a PNG and shows it in a window. There is no animation loop in it,
so this page shows that single frame rather than a moving picture.

## Run the original yourself

```
py -m pip install numpy pygame-ce
py luminous_peonies.py
```

The script saves `luminous_peonies.png` next to itself. The `diamondart.dev` mark and the
`bloom / glow / letters` readout at the bottom left of the image are part of the original
render, not added here.

The source page states no license for the code; it is reproduced here with credit and a
link back to the author's page.
