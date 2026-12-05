# EXIF Metadata Stripping & Photo Privacy Guide

> Inspect and wipe hidden GPS coordinates, timestamps, and camera serials with ExifTool  
> **Video Keyword:** `EXIF` · **[Download 2-Page PDF Field Guide](https://github.com/Dawiddym-cyber/LucyS4nti-Guides/raw/main/pdfs/12-EXIF.pdf)**

---

## Why This Matters
Modern smartphone cameras embed dozens of invisible tags inside JPEG, HEIC, and PNG files: exact GPS latitude/longitude (often accurate to 5 meters), altitude, exact timestamp, phone model, and lens settings. Posting raw photos on forums, classifieds, or websites can quietly reveal your home or workplace address.

## Comparison at a Glance
| Option | Best For | License / Tier | Key Advantage |
| :--- | :--- | :--- | :--- |
| **Direct raw upload / email attachment** | Keeps full EXIF intact | `High Leak Risk` | Exposes GPS lat/long, camera model & exact timestamp |
| **Messaging apps (Signal / WhatsApp)** | Re-encodes compressed copy | `Mostly Safe` | Strips EXIF on compressed send, but 'Send as Document' keeps it! |
| **ExifTool (`-all=`) / MAT2** | Deterministic local wipe | `100% Clean` | Strips every metadata header before file leaves your device |

## Verified Links & Repositories
- **[ExifTool Official](https://exiftool.org)** — Standard CLI tool to inspect, edit, and strip file metadata
- **[MAT2 (Metadata Anonymisation Toolkit)](https://0xacab.org/jvoisin/mat2)** — Open-source metadata cleaner for photos, PDFs, Office docs & audio

## Step-by-Step Quickstart
1. **Inspect one of your own phone photos:** Run `exiftool photo.jpg` to see just how much detail sits inside an ordinary image.
2. **Disable location tagging on your phone:** Turn off 'Location' permission for your Camera app unless you specifically rely on photo map albums.
3. **Scrub batches before public upload:** Run `exiftool -all=` on your export folder before uploading to Craigslist, GitHub, Reddit, or blogs.
4. **Watch out for PDF author metadata too:** Documents exported from Word/Chrome embed your OS username—clean them with MAT2 or `exiftool` as well.

## Commands & Config Snippet
```bash
# 1. See only GPS & device tags inside a photo
exiftool -G1 -a -s -GPS* -Make -Model photo.jpg

# 2. Strip ALL metadata cleanly (keeping pixel orientation intact)
exiftool -all= -tagsFromFile @ -Orientation -overwrite_original *.jpg

# 3. Verify zero GPS tags remain
exiftool -GPS* photo.jpg
```

## Common Pitfalls to Avoid
- **Avoid — Sending photos 'As File / Document':** Telegram, Discord, and WhatsApp strip EXIF on compressed photos, NOT when sent uncompressed as a Document/File.
- **Avoid — Trusting `exiftool` without checking orientation:** Stripping ALL tags can remove EXIF Orientation (`Rotate 90 CW`), making vertical photos appear sideways—preserve orientation with `-Orientation` if needed.
- **Avoid — Forgetting `_original` backup files:** By default `exiftool` saves `photo.jpg_original` next to the cleaned file; pass `-overwrite_original` when scripting.

## 30-Second Audit Checklist
- [ ] Inspect a sample camera photo with `exiftool` to audit what your phone embeds.
- [ ] Disable Camera GPS location tags if you frequently share raw photos.
- [ ] Run `exiftool -all=` before uploading images to public forums or marketplaces.

---
*Free educational resource from **[@LucyS4nti](https://www.youtube.com/@LucyS4nti)** — always verify commands before running in production.*
