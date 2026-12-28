# nuvio-badges

Stream badge packs for Nuvio: premium formats in white, everything else in grey.

| Pack | URL |
|---|---|
| Full (stream list) | `https://raw.githubusercontent.com/sonnysini/nuvio-badges/main/badges-full.json` |
| Player (no codecs, no 10bit) | `https://raw.githubusercontent.com/sonnysini/nuvio-badges/main/badges-player.json` |

White: 4K, Remux, BluRay, SeaDex, Dolby Vision, HDR10+, HDR, IMAX Enhanced, IMAX, TrueHD, Atmos, DTS:X, DTS-HD MA, 7.1.

Rules and badge images are based on [sweatycab/nuvio-minimalist-badges](https://github.com/sweatycab/nuvio-minimalist-badges); images are loaded from that repo via jsDelivr and are not copied here.

## Locandine generi in italiano (`generi/`)

Cartelle "Generi" di Nuvio tradotte: stesse immagini del pacchetto ImKaptain/nuvio-assets, rifatte da backdrop TMDB senza testo con scritta italiana (script `~/scripts/nuvio/genere_cover.py` sul server). 1200x675 JPEG.

## Changelog

### titoli-ita — 28 Dicembre 2026
- **Loghi titolo generi in italiano**: 13 PNG trasparenti in `titoli/` (Azione, Avventura, Animazione, Commedia, Documentario, Dramma, Famiglia, Storia, Mistero, Romantico, Commedia Romantica, Fantascienza, Guerra), stesso stile dei loghi originali inglesi, usati come `titleLogoUrl` delle cartelle Generi.

### generi-ita — 28 Dicembre 2026
- **Locandine generi in italiano**: 13 cartelle (Azione, Avventura, Animazione, Commedia, Documentario, Dramma, Famiglia, Storia, Mistero, Romantico, Commedia Romantica, Fantascienza, Guerra) con testo tradotto.
