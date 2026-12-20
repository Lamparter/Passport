# HCA Passport

HCA Passport ([passport.lamparter.dev](https://passport.lamparter.dev)) is a digital passport-styled website that lets you prove your identity as a teen aged 13-18 via [Hack Club Auth](https://auth.hackclub.com)'s API.
The purpose of the website is for in-person events, usually satellite events, where Hack Clubbers may be required to bring ID to prove they are who they say they are; rather than bringing in a physical form of ID, they can instead present their HCA passport to prove their age.

## Setup

The app is very simple: it is a SvelteKit/TypeScript web app that deploys easily to Vercel.
It lacks a database as the entire session is an encrypted cookie holding a snapshot of the identity.
The HCA auth token is used once at sign-in and never stored on-device.

1. Create an OAuth app on [auth.hackclub.com](https://auth.hackclub.com/developer/apps) with `http://localhost:5173/auth/callback` as the redirect URI.
2. Create `.env` from `.env.example` and populate `HCA_CLIENT_ID` and `HCA_CLIENT_SECRET` with the vars from HCA, as well as setting `SESSION_SECRET` to a random base64 string.
3. Run `npm install` to install the required dependencies.
4. Run `npm run dev` to start the dev server and see the website come to life!

If the dev server port isn't 5173, update its corresponding redirect URI on [auth.hackclub.com](https://auth.hackclub.com/developer/apps) so auth works.

> [!NOTE]
> Unverified apps on HCA only receive basic information (excluding country + age and a few other bits), so the 'Nationality' and 'Age' fields do not show accurate information unless the HCA app is considered trusted.

If `HCA_CLIENT_ID` is unset, you'll see 'demo mode' in the footer alongside links to each demo (`/auth/demo?as=verified|adult|rejected`) which show the appropriate passport state with a fake identity.
This will never show in production unless you were to set `DEMO=1` in `.env`, which only a silly person such as myself might do.

## Security features

Like any good passport, HCA Passport has security features built-in to prevent tampering (although this is unecessary in practice it's still a cool thing to have lol).
The table below describes what the passport looks like depending on the age verification state.

| State | Colour / shape | Meaning |
| --- | --- | --- |
| **Verified** | green, tick in a circle | IDV-verified, 13–18. No other ID needed. |
| **Verified 18+** | amber, "18+" diamond | IDV-verified but over 18. Must make themselves known to staff. |
| **Not verified** | red stripes, cross in an octagon | Must present another accepted form of ID. |

The passport page also features a ticking clock and a shimmer effect (which of course would not show up in a screenshot) and a QR code that event staff can scan to see information about the Hack Clubber which refreshes every 90 seconds.
The QR code is encrypted so information cannot be injected into it.

## Design

The design of the passport itself is based on real travel documents from the US, UK, Canada and Australia!
The shell is a burgundy-esque colour with a gold-leaf print that reads 'Hack Club / Passport / Passeport · Pasaporte' with a biometric passport logo, as well as the [Orpheus waving flag](https://github.com/hackclub/site/blob/2034d5e870e2aa58a243d16b8e5f7da2427e5162/public/assets/hero_sticker3.webp) sticker as the national emblem.
The main passport page features numbered bilingual labels, monospaced values, a grayscale* passport photo, a machine-readable code, an 'official observations' page that announces the verdict clearly with both large text and a bold colour.

- **Type:** serif throughout. Zarathustra (Hack Club's display serif, from `hackclub/site`)
  for the jacket, titles and verdict; Libre Caslon Text for small print; B612 Mono (standing
  in for OCR-B) for values and the MRZ.
- **Emblem:** a gold-plated Hack Club sticker (`hero_sticker3` from `hackclub/site`).
  `npm run emblem -- <sticker image>` splits any sticker into a silhouette mask (the foil
  plate) and a line-art mask (the engraving).
- **Line art:** `static/art/*.png` are alpha masks generated from black-and-white drawings,
  so they can be tinted with CSS. To regenerate: `npm run assets -- <folder of source PNGs>`.
- **Security print:** the guilloche waves and rosettes are generated as SVG in
  `src/lib/guilloche.ts`.

---

<a href="https://rail.hackclub.com/station/project/47">
  <img width="1920" height="1280" alt="HCA Passport" src="https://github.com/user-attachments/assets/921e95b3-dfac-4fb4-be66-c63707195a1c" />
</a>

