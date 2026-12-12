# Webbplats för kursen ops

Kurswebbplatsen för DV1709 Driftsättning av webbtjänster på Linux server, publicerad på
https://bth-ops.github.io/. Byggd med Astro och Starlight, med mvc-kursens webbplats som mall.

```
npm install
npm run dev      # lokalt på http://localhost:4321
npm run build    # det som GitHub Actions gör vid push till main
```

En push till `main` bygger och publicerar webbplatsen (`.github/workflows/pages.yml`).

## Kursmomenten kommer från teacher-repot

Originalen till kmom-sidorna ligger i `bth-ops/teacher`, i `kmom/kmomXX.mdx`. Ändra där och kopiera hit:

```
../teacher/scripts/sync-site.sh            # kopierar till src/content/docs/kmomXX/index.mdx
../teacher/scripts/sync-site.sh --check    # visar bara vad som skiljer
```

Ändra inte `src/content/docs/kmom*/index.mdx` direkt; nästa synk skriver över det.
