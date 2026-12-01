# Shah Alam traffic twin

A 3D map of the Shah Alam road network with estimated demand by time of day, journey times, congestion fixes and a quick simulator that runs in the browser.

![Shah Alam traffic twin](docs/preview.webp)

[Live demo](https://www.aitraining2u.com/selangor/shah-alam-traffic) · [Deployment guide with screenshots, EN/BM](https://www.aitraining2u.com/selangor/deploy) · [All Selangor exercises](https://www.aitraining2u.com/selangor)

> Indicative estimates, not measured traffic. Not an MBSA or government service. The limits are written in the page.

## Deploy

Anyone can copy this repository. It is plain HTML, CSS and JavaScript: there is nothing to build.

### Option 1: GitHub Pages (browser only)

1. Sign in to GitHub. Click **Use this template**, then **Create a new repository**.

   ![The Use this template menu](docs/steps/1-template.webp)

2. Choose your council's account, give it a name and set it to **Public** (Pages needs a paid plan for private repositories). Click **Create repository**.

   ![The form for the new repository](docs/steps/2-create.webp)

3. In your new repository open **Settings**, then **Pages**.
4. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to **main** and folder to **/ (root)**. Click **Save**.

   ![Pages settings with main and root chosen](docs/steps/3-pages.webp)

5. Wait a minute or two and refresh. Your address is shown at the top, in the form `https://YOUR-ACCOUNT.github.io/YOUR-REPOSITORY/`.

### Option 2: Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/jeleowWMsdtseru/shah-alam-traffic-twin)

Sign in, follow the prompts to name your copy, and deploy it. Leave the build settings as they are. Vercel's free plan is for personal, non-commercial use, so check its terms or use a paid plan for council work.

### Option 3: your own server

![The Code menu with the clone address and Download ZIP](docs/steps/5-clone.webp)

```bash
git clone https://github.com/jeleowWMsdtseru/shah-alam-traffic-twin.git
```

Copy the folder to any web server (IIS, Apache or Nginx). To try it on your own computer first:

```bash
cd shah-alam-traffic-twin
```

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Change it for your council

| File | What it holds |
| --- | --- |
| `data/twin.js` | Road network, junctions and routes. |
| `data/demand.js` | Estimated demand by period. |
| `data/fixes.js` | Results for each congestion fix. |
| `data/quick.js` and `data/quickw.js` | Network and solver for the quick simulator. |
| `index.html` | The viewer. |
| `i18n/traffic.js` | Malay text. The English on the left must match the page. In Malay, run `SelangorLang.missing()` in the browser console to list text without a translation. |

The viewer is ready to deploy, but the four data files are for Shah Alam only. Another council needs its own road network and demand model, for example from OpenStreetMap with SUMO. That model is not part of this repository.

Before you publish:

- Replace the AITraining2U logo and contact email with your own. The logo is a trademark and is not covered by the licence.
- Check every figure, rate and phone number.
- Search engines are told not to index the page. When you are ready, remove the `robots` line in `index.html` and the header in `vercel.json`.

## Ringkasan Bahasa Melayu

1. Klik **Use this template**, kemudian **Create a new repository**. Pilih akaun PBT anda dan tetapkan sebagai **Public**.
2. Buka **Settings**, kemudian **Pages**. Pilih **Deploy from a branch**, **main** dan **/ (root)**, dan klik **Save**.
3. Tunggu satu hingga dua minit. Alamat laman anda dipaparkan di bahagian atas.

Panduan penuh dengan tangkapan skrin: [www.aitraining2u.com/selangor/deploy](https://www.aitraining2u.com/selangor/deploy?lang=ms)

## Licence

Code: [PolyForm Noncommercial 1.0.0](LICENSE.md). Government bodies, schools, charities and individuals may use, change and deploy it. Commercial use needs permission: hi@aitraining2u.com. Keep the `NOTICE` file.

Third-party data and content keep their own terms:

- Roads, buildings, rail and signals: OpenStreetMap contributors, ODbL. Keep the attribution.
- MapLibre GL JS is bundled under its own licence, in `vendor/LICENSE.txt`.

An independent proof of concept by AITraining2U. Not an official government service. Provided as is, without warranty.
