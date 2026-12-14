# School Proxy Manager

Leave arrangement aur proxy (substitute) management app for schools. Ek school ka data cloud mein rehta hai, aur usi login se kisi bhi phone par same data khulta hai.

## Files

| File | Kaam |
|---|---|
| `index.html` | Poora app (yahi chalta hai) |
| `manifest.webmanifest` | Phone par "Install app" ke liye |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`, `favicon.png` | App icons |
| `logo.png` | Poora logo |
| `firestore.rules` | Firebase Firestore ke security rules (Console mein paste karne ke liye) |

## Online kaise lagayein (GitHub Pages)

1. Is repo ki saari files upload karo (sab ek hi jagah, koi folder nahi).
2. **Settings -> Pages** mein Branch `main` aur folder `/ (root)` chuno, Save karo.
3. 1-2 minute baad link milega: `https://USERNAME.github.io/REPO-NAAM/`

## Firebase setup (ek baar)

1. Authentication -> Sign-in method -> **Email/Password** on.
2. Authentication -> Settings -> **Authorized domains** -> `USERNAME.github.io` add karo.
3. Authentication -> Settings -> User actions -> **Enable create (sign-up)** off.
4. Firestore Database banao (production mode).
5. Firestore -> Rules mein `firestore.rules` ka poora text paste karke Publish karo.
6. Apna admin user Authentication -> Users mein banao, uski **User UID** copy karo.
7. Firestore -> Data -> collection `admins` -> Document ID = wahi UID, field `ok` (boolean) = `true`.

## Naya school jodna

1. Admin account se login karo -> **Admin Panel** mein school ka naam aur email daalke **Register school**.
2. Authentication -> Users -> Add user mein wahi email aur ek password banao.
3. Email aur password school ko do. Bina register kiye koi login nahi kar sakta.

## Zaroori baatein

- Repo **public** hai, isliye yahan koi asli teacher data, JSON backup ya password mat daalo.
- Asli data daalne se pehle school ke HOS se permission lo.
- Data tab se regular **Full backup (JSON)** download karte raho.
- Firebase **Spark (free)** plan par hi rehna, Upgrade mat dabana.
