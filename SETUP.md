# Pasasinko

Nederlands staat op `pasasinko.nl`, Engels op `pasasinko.com`.
Notes schrijf je in het CMS op `pasasinko.nl/admin/`.

## Wat staat waar

| Map / bestand | Wat |
|---|---|
| `src/home.html` | De homepage (één bestand voor NL en EN) |
| `src/page.html` | Oud sjabloon, wordt niet meer gebruikt |
| `content/notes/` | De notes, één `.md`-bestand per note |
| `static/` | Alles wat zo op de site komt: logo, favicon, deelbeelden, CMS, uploads |
| `build.py` | Maakt de site in `_site/`: `python build.py nl` of `python build.py en` |

## Hosting

De site draait op Cloudflare Pages, met twee projecten uit deze ene repo:

| Project | Domein | Build command | Output |
|---|---|---|---|
| `pasasinko-nl` | pasasinko.nl, www.pasasinko.nl | `pip install markdown pyyaml pillow && python build.py nl` | `_site` |
| `pasasinko-com` | pasasinko.com, www.pasasinko.com | `pip install markdown pyyaml pillow && python build.py en` | `_site` |

Elke commit op `main` bouwt beide sites opnieuw. Dat geldt ook voor een note die je in het CMS opslaat. Na ongeveer een minuut staat de wijziging live.

DNS en mail lopen via Cloudflare (nameservers `carter` en `ziggy`). De domeinen zelf staan bij Hostinger.
Mail: klopklop@pasasinko.nl en knockknock@pasasinko.com sturen via Cloudflare Email Routing door naar Gmail.
omnistry.nl stuurt met twee redirect rules door: `/en/…` naar pasasinko.com, de rest naar pasasinko.nl.

## Inloggen op het CMS

Het CMS is [Sveltia CMS](https://github.com/sveltia/sveltia-cms), een opvolger van Decap CMS die dezelfde instellingen gebruikt.
Je logt in met een persoonlijk GitHub-token, dus je hebt geen eigen server nodig.

1. GitHub → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate new token.
2. Naam: `Pasasinko CMS`. Vervaldatum: bijvoorbeeld 1 jaar.
3. Repository access: **Only select repositories** → kies `pasasinko`.
4. Permissions → Repository permissions → **Contents: Read and write**. (Metadata: Read gaat automatisch mee.)
5. Generate token en kopieer hem.
6. Ga naar `pasasinko.nl/admin/` → **Sign in with token** → plak de token.

De token blijft in die browser bewaard. Op een andere computer of telefoon log je op dezelfde manier in.
Deel de token met niemand: wie hem heeft, kan je repo aanpassen. Verloopt hij, maak dan een nieuwe.

## Een note schrijven

1. `pasasinko.nl/admin/` → Notes → Nieuw.
2. Vul titel, datum, samenvatting en tekst in. Engels is optioneel: laat je dat leeg, dan toont pasasinko.com de Nederlandse note met een korte melding.
3. Zet **Concept** aan als hij nog niet live mag.
4. Opslaan. Na ongeveer een minuut staat hij live op beide sites.

## Lokaal bekijken (optioneel)

```
pip install markdown pyyaml pillow
python build.py nl
cd _site && python -m http.server 8000
```

Open dan `http://localhost:8000`. Voor de Engelse versie: `python build.py en`.
