# steenstrupsystems.dk – login-lab

Statisk side til Twins-labbet (Home-Tech, december 2026). Siden logger ind med
Microsoft Entra ID (tenant Default Directory, domæne steenstrupsystems.dk) via
MSAL.js og viser de claims, Entra sender med: navn, UPN, email, oid, tid og grupper.

- App-registrering: "Steenstrup Systems web (lab)", SPA, redirect `https://steenstrupsystems.dk/`
- Optional claims: email, given_name, family_name, groups (security groups)
- Ingen hemmeligheder i repoet: client-id og tenant-id er offentlige i en SPA.
- Hosting: GitHub Pages med custom domain (CNAME-filen). DNS hos One.com.

Labplanen ligger i Home-Tech: `04-kunder-og-salg/02-andre-kunder-og-tilbud/14-TWINS-LAB-PLAN-2026-12-14.md`.
