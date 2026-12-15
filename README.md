# Vera

Vera picks outfits from your own wardrobe. You photograph your pieces, choose an occasion, then swipe through the outfits it suggests.

## Status

**Finished proof of concept.** Vera does what it set out to do, and there is no further development planned.

## How it works

- **Background removal:** each photo goes through [remove.bg](https://www.remove.bg) (`VITE_REMOVE_BG_API_KEY`). Importing a new piece needs this key.
- **Clothing type and colour:** a Hugging Face model (`Qwen/Qwen3-VL-8B-Instruct`, `VITE_HF_API_KEY`) names each piece, such as "Navy tee". This step is optional: without a token or credit, the piece is still imported as a plain top or bottom with a generic name.
- **Outfits:** colours are matched with ΔE CIEDE2000 and outfits are suggested in a swipe interface.

Pieces already imported keep working without either key.

## Run it

Stack: React, TypeScript, Vite, Tailwind, deployed on Cloudflare Pages as a PWA.

```sh
npm install
npm run dev     # loads the two keys from Doppler
npm run test:run
```

Without Doppler, set `VITE_REMOVE_BG_API_KEY` and `VITE_HF_API_KEY` in a `.env.local` file and run `npx vite`.

Both keys are read in the browser, so they end up in the built app. Use keys you can revoke, with low limits.
