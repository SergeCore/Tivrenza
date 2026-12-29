# Signed OTA candidate — Tivrenza 1.63 / TV 0.28

These four files are the verified, unchanged signed phone and TV update manifests. They are staged, **not an active update channel**.

Before launch, attach the exact signed APKs to the releases named in the manifests, validate all four HTTP endpoints and APK download integrity and signatures, and promote the four files together into `main/updates/`. Do not modify the signed JSON files or publish anything before owner approval. Do not expose private signing assets.

Phone: `tivrenza-phone-production-163.apk` (1.63); TV: `tivrenza-tv-production-28.apk` (0.28). The phone APK already includes the signed TV 0.28 module.
