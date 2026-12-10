# SEWB Yarning Check-In (K10) & Cultural Safety Plan (Australian Health Privacy Secured)

A culturally grounded, visual-first web application designed around Aboriginal and Torres Strait Islander **Social and Emotional Wellbeing (SEWB)** principles, engineered to meet **Australian health and personal information security expectations** under the **Privacy Act 1988 (Cth) Australian Privacy Principles (APPs 1–13)**, the **Queensland Information Privacy Act 2009**, and the **ACSQHC National Safety and Quality Digital Mental Health (NSQDMH) Standards**.

## Australian Health & Personal Data Security Architecture

1. **Client-Side AES-256-GCM Encryption at Rest (APP 11.1)**
   - Before any health responses, safety plan entries, or photos are written to browser storage, they are encrypted using the native **Web Crypto API** (`AES-256-GCM`) with a 256-bit key derived via **PBKDF2-SHA256 (250,000 iterations)** and a cryptographically random 128-bit salt and 96-bit IV.
2. **Zero External Transmission & Strict CSP (`connect-src 'none'`)**
   - Enforces a strict Content-Security-Policy (`connect-src 'none'`, `frame-ancestors 'none'`, `referrer no-referrer`) so zero personal or health data can be transmitted to third-party servers, trackers, or analytics endpoints.
3. **Inactivity Auto-Lock & Shared Clinic Kiosk Mode**
   - Automatically locks the session and clears decrypted state from RAM after **10 minutes of inactivity**, includes an instant **🔒 Lock Now** button, and offers a **Shared Device / Clinic Kiosk Mode** that keeps data in volatile RAM only and wipes automatically when the tab closes.
4. **APP 2 Anonymity & Pseudonymity + Data Minimisation (APP 3 & APP 9)**
   - Collects zero Medicare numbers, dates of birth, addresses, or government identifiers, and encourages preferred first names or pseudonyms.
5. **Photo EXIF / GPS Metadata Stripping**
   - Uploaded protective anchor photos are re-encoded locally through HTML5 Canvas prior to encryption, automatically stripping GPS coordinates, timestamps, and camera serial numbers.
6. **Encrypted Portable Backup (`.sewbenc`) & Cryptographic Destruction (APP 11.2)**
   - Users can export/restore an AES-256-GCM encrypted backup file across devices or permanently overwrite and purge all stored data with one tap.
7. **Australian English (`en-AU`) & Far North Queensland (FNQ) Yarning Voice + Visual Youth Mode**
   - Offline on-device Australian speech synthesis tuned to an FNQ yarning cadence, paired with plain-language visual cards and a formal compiled A4 Safety Plan print/PDF generator.

## Hosting Recommendations for Australian Health Services / ACCHOs

- Serve over **HTTPS** with HSTS enabled (GitHub Pages enforces HTTPS automatically).
- If deploying onto a custom domain or clinic intranet, configure HTTP response headers (`Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `Permissions-Policy: geolocation=(), camera=(), microphone=()`).
