# SoftStuff AB — Landningssida (softstuff.se)

Modern, blixtsnabb och underhållsfri landningssida för **SoftStuff AB** och **Stefan Lundgren** — Senior Java-arkitekt, systemutvecklare och grundare av **Washproof**.

## Egenskaper
- **100% Statisk & Blixtsnabb:** Ren semantisk HTML5 och modern CSS utan externa ramverk eller byggsteg. 100/100 i Google Lighthouse.
- **Bot- & Spamskydd:** Kontakt via LinkedIn som primär kanal samt dynamisk hopsättning av aliasadressen `kontakt@softstuff.se` (inget telefonnummer eller oskyddad mailto i klartext).
- **Logotyp & Identitet:** Vald Fluent Ribbon-logotyp i sidhuvudet och som SVG-favicon.
- **Fokusområden:**
  - Senior Java/fullstack-profil (20+ år, KTH & Chalmers).
  - Spotlight-sektion för SaaS-produkten [Washproof](https://washproof.eu/sv) (VS (tidigare VSME)/CSRD-hållbarhetsrapportering direkt från bokföringen).
  - Tidigare uppdragsgivare (Scania, Atlassian, Tele2, UC, HiQ, Arbetsförmedlingen, etc.).
- **Automatisk CI/CD via GitHub Pages:** Inbyggt GitHub Actions workflow (`.github/workflows/deploy.yml`) som automatiskt publicerar sidan vid varje `git push`.

---

## Lokal utveckling & förhandsgranskning

```bash
# Starta lokal webbserver
python3 -m http.server 8080

# Eller med Node.js
npx serve .
```

Öppna därefter `http://localhost:8080` i din webbläsare.

---

## Publicering via GitHub Pages & CI/CD

### Steg 1: Skapa repo på GitHub och pusha koden
Om du inte redan har ett repo på GitHub (t.ex. `softstuff/softstuff-landingpage` eller `softstuff/softstuff.github.io`):

```bash
git add .
git commit -m "feat: initial release of SoftStuff landing page"
git branch -M main
git remote add origin git@github.com:softstuff/softstuff-landingpage.git
git push -u origin main
```

### Steg 2: Aktivera GitHub Pages med GitHub Actions
1. Gå till ditt repository på GitHub.
2. Klicka på **Settings** $\to$ **Pages** (i vänstermenyn under "Code and automation").
3. Under **Build and deployment** > **Source**, välj **GitHub Actions**.
4. När du pushar till `main` körs `.github/workflows/deploy.yml` automatiskt och publicerar sidan inom 30 sekunder.

### Steg 3: Koppla domänen `www.softstuff.se`
`CNAME`-filen är redan inkluderad i repot med `www.softstuff.se`.
I din DNS-hanterare (t.ex. Loopia, Cloudflare, Simply, etc.):
- Skapa en **CNAME**-post för `www` som pekar på ditt GitHub-användarnamn/org:
  - Värd/Namn: `www`
  - Typ: `CNAME`
  - Mål: `softstuff.github.io.` (eller ditt personliga github.io)
- *(Valfritt)* För apex-domänen `softstuff.se`, lägg till en URL-forwarding till `https://www.softstuff.se` eller GitHubs A-records:
  - `185.199.108.153`
  - `185.199.109.153`
  - `185.199.110.153`
  - `185.199.111.153`
- Aktivera **Enforce HTTPS** i GitHub Pages-inställningarna när DNS spridits.
