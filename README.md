# intensityapp.fit

Static site for **Intensity**, the interval-workout app for iPhone and Apple Watch
(built from the `norwegian-44` codebase as the `intervals` variant). Plain HTML and
one stylesheet, served by GitHub Pages from `main`. No build step, no scripts, no
third-party requests (Inter is self-hosted under `assets/fonts`, OFL).

| Page | URL | Used by |
| :-- | :-- | :-- |
| `index.html` | https://intensityapp.fit/ | App Store marketing URL |
| `support.html` | https://intensityapp.fit/support | App Store Support URL |
| `privacy-policy.html` | https://intensityapp.fit/privacy-policy | App Store Privacy Policy URL, and Settings → Privacy policy in the app (`brand.privacyPolicyUrl`) |

Copy rules: US English, "VO₂max", science-y and plain, no hype. A privacy change
must match what the app does (see `docs/app-reference.md` in `norwegian-44`).

## Go live (one time)

Same setup as the 4×4 site: GitHub Pages, domain at Namecheap.

1. **Point DNS at GitHub Pages (Namecheap).** Open `intensityapp.fit` → **Advanced DNS** →
   **Host Records**. Delete any parking or "CNAME @ parkingpage" record first, then add:

   | Type | Host | Value | TTL |
   | :-- | :-- | :-- | :-- |
   | A | @ | 185.199.108.153 | Automatic |
   | A | @ | 185.199.109.153 | Automatic |
   | A | @ | 185.199.110.153 | Automatic |
   | A | @ | 185.199.111.153 | Automatic |
   | CNAME | www | alicewinthrop.github.io. | Automatic |

   Optional, IPv6: AAAA @ `2606:50c0:8000::153`, `2606:50c0:8001::153`,
   `2606:50c0:8002::153`, `2606:50c0:8003::153`.

2. **Turn on Pages.** Repo **Settings → Pages**: Source "Deploy from a branch",
   branch `main`, folder `/ (root)`, Save. The `CNAME` file already says `intensityapp.fit`.
3. **Custom domain.** Same page: enter `intensityapp.fit`, Save, wait for the DNS
   check to pass, then tick **Enforce HTTPS** (the certificate can take up to an hour).
4. **Check** https://intensityapp.fit/, `/support` and `/privacy-policy` load.
5. **App Store Connect** (Intensity): Privacy Policy URL
   `https://intensityapp.fit/privacy-policy`, Support URL `https://intensityapp.fit/support`,
   Marketing URL `https://intensityapp.fit/`.
6. Merge norwegian-44 PR #44 so the app's privacy link points here.

## Later

- Replace "Coming soon to the App Store" on the home page with the App Store badge
  and link once the app is live.
- A social share image (`assets/og-image.png`, 1200×630).
