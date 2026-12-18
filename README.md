# RumiCut updates

Update hosting for RumiCut, a local AI video editor. RumiCut checks
`update-manifest.json` in this repo; when a newer version is published,
the app downloads the package, verifies its sha256, backs up replaced
app files, and applies — projects, media, and settings are never touched.

The package is base64 text (`.zip.b64`) because it is published through a
text-only route; RumiCut decodes it before verifying. App code only —
no projects, media, keys, or personal data in this repo.
