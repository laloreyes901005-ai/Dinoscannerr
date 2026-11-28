# Dinoscannerr
# Scanner (own-use CamScanner-style clone, Android)

Local-only: scan -> save -> PDF/JPEG/text. No accounts, no cloud.

## Run / build
    npm install
    npx expo install --check        # align versions (needs network)
    npm i -g eas-cli && eas login   # your Expo account
    eas build -p android --profile preview   # produces an installable APK

Needs Google Play Services on the phone (the scanner uses Google ML Kit Document Scanner).
Does not run in Expo Go.

## Status
Built: home list + search, scan (auto-crop/filters via ML Kit scanner UI), gallery import, multi-page doc,
reorder/rotate/delete pages, PDF (A4/Letter) export + share, JPEG share (first page), on-device OCR, edit/export .txt.
Not built: folders, import existing PDF, merge/extract PDF, dark theme.
Untested on a device: type-checks clean, config validated with `expo prebuild`, never run on a phone.
