# Anvik Farms website

## What's here

```
anvik-farms\
   index.html      <- the whole site, one file
   images\         <- your 16 photos, resized and compressed
```

Double-click `index.html` to preview. Total size ~5 MB.

All 16 uploaded photos are used — the two HEIC files were converted to JPEG,
everything was rotated correctly, resized (max 1600–2400px) and compressed.

## Where each photo ended up

| File | Your original | Used as |
|---|---|---|
| hero.jpg | HEXO7161 | Full-screen hero — the passion fruit pergola |
| land.jpg | IMG_0023 | About us |
| mural.jpg | IMG_0016 | About us — the wall drawing |
| stay-bamboo.jpg | IMG_8948 | Accommodation — bamboo house |
| stay-farmhouse.jpg | IMG_0015 | Accommodation — farmhouse rooms |
| stay-room.jpg | IMG_6008 (HEIC) | Accommodation — interior |
| sunflowers.jpg | IMG_7831 | Gallery (large tile) |
| bees.jpg | IMG_0020 | Gallery |
| sunset.jpg | IMG_8758 | Gallery |
| porch.jpg | IMG_0013 | Gallery (wide tile) |
| sun-leaves.jpg | IMG_7810 | Gallery |
| night.jpg | WhatsApp 7:58:17 | Gallery |
| valley.jpg | WhatsApp 7:58:26 (1) | Gallery |
| dusk-trees.jpg | WhatsApp 7:58:26 (2) | Gallery |
| bud.jpg | IMG_7811 | Gallery |
| courtyard.jpg | IMG_6013 (HEIC) | Gallery (wide tile) |

To swap a photo later, just replace the file in `images\` keeping the same name.

## Edit before publishing

Open `index.html` in Notepad or VS Code and search for:

1. **`919000000000`** — appears 4 times (WhatsApp + phone links). Replace with your
   real number as `91` + 10 digits, no spaces.
2. **`+91 90000 00000`** — the display number in the footer.
3. **`stay@anvikfarms.com`** — your real email.
4. **Pincode `416201`** — confirm it's correct.
5. **Distances** in "How to reach" — Kolhapur, Panhala, Pune, Mumbai, Goa, Belagavi
   are my estimates. Please check them against your own drive times.
6. **Map** — find the farm on Google Maps and replace
   `Patpanhala,+Kolhapur,+Maharashtra` in the `<iframe src>` with your exact
   coordinates, e.g. `16.8123,74.1234`.
7. **Produce list** — I've listed passion fruit, honey, jaggery, mango, oil,
   turmeric, seasonal fruit and vegetable baskets. Add or remove to match what you
   actually sell, and add prices if you want them public.
8. **Room details** — bed counts and the description of the common room are
   assumptions from the photos. Correct them.
9. **The farm year** — the 12 monthly entries near the bottom of `index.html`
   (`const YEAR=[...]`) drive the calendar strip under the hero. Edit the text so
   each month says what really happens on your farm.

## Putting it online

- **Netlify Drop** (netlify.com/drop) — drag the whole `anvik-farms` folder in.
  Free, live in about 30 seconds.
- **GitHub Pages** — free, needs a GitHub account.
- **Hostinger / GoDaddy** — if you want `anvikfarms.com`, buy the domain and upload
  the folder through their file manager.

## The hero photo changes with the calendar

Hovering (or tapping) a month in the strip under the hero now crossfades the
background photo to match that crop, and the page opens on the current month.

Each month looks for its own photo first:

```
images\month-jan.jpg   images\month-jul.jpg
images\month-feb.jpg   images\month-aug.jpg
images\month-mar.jpg   images\month-sep.jpg
images\month-apr.jpg   images\month-oct.jpg
images\month-may.jpg   images\month-nov.jpg
images\month-jun.jpg   images\month-dec.jpg
```

None of those exist yet, so each month falls back to the closest existing photo.
**Drop a file in with the right name and it is used automatically — no code
changes needed.** Landscape shots, 2000px wide or more, work best.

Current fallbacks, and what to shoot to replace them:

| Month | Crop | Falls back to | Shoot instead |
|---|---|---|---|
| Jan | Sugarcane | land.jpg | The cane field, or the crusher running |
| Feb | Passion fruit | hero.jpg (the pergola) | already a good match |
| Mar | Chiku | sun-leaves.jpg | Chiku on the tree |
| Apr | Mangoes | sun-leaves.jpg | Mangoes on the tree |
| May | Watermelon | sunset.jpg | Melons in the field |
| Jun | Groundnut | land.jpg | First rain on the laterite |
| Jul | Dragon fruit | valley.jpg | Dragon fruit on the post |
| Aug | Papaya | valley.jpg | Papaya trees in the wet |
| Sep | Paddy | valley.jpg | The paddy field |
| Oct | Sunflower | sunflowers.jpg | already a good match |
| Nov | Avocado | dusk-trees.jpg | Avocados on the tree |
| Dec | Banana | courtyard.jpg | A banana bunch |
