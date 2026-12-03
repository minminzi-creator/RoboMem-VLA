# Fast Weights as Memory

Independent interactive research note on associative memory in a simplified linear TTT model. Original visual design inspired by academic research project pages, with English headings and Chinese/English explanations.

## Local preview

Open `index.html` directly in a browser, or run:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`. No dependencies, build steps, or external fonts/scripts.

## GitHub Pages

1. Create a public GitHub repository named `ttt-memory` (project site) or `<username>.github.io` (account homepage).
2. Upload `index.html`, `README.md` and `.nojekyll` to its `main` branch root.
3. Under Settings → Pages, select Deploy from a branch, then `main` and `/(root)`; save.
4. The project site URL is `https://<username>.github.io/ttt-memory/`; an account homepage is `https://<username>.github.io/`.

The repository is not created or deployed by this package. Change the title and byline in `index.html` to your own identity if desired. The original TTT paper and code are linked in the page. This independent note does not claim official affiliation with TTT or Stanford.

## Controls

- Drag the green query endpoint or move the angle slider (0–90°).
- Adjust inner learning rate (0–1).
- The dot product, retrieval magnitude, fast-weight matrix, and output vector update synchronously.
- Switch between Chinese and English explanatory text.

## Model assumptions

`W0=0`, `k=(1,0)`, `v=(0.6,0.8)`, `q=(cos(theta),sin(theta))`, `loss=0.5*||Wk-v||²`, `W1=eta*v*k^T`, `o=W1*q`. This is an illustrative one-write linear model, not a complete TTT or RoboTTT implementation.
