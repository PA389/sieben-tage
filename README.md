# Sieben Tage

Private App. Der gesamte Inhalt in `index.html` ist verschlüsselt (AES-256-GCM, Schlüssel aus dem Passwort über PBKDF2). Das Passwort steht nirgends im Code.

- Einträge liegen verschlüsselt nur auf dem eigenen Gerät.
- Unter „Rückblick“ gibt es Sicherung speichern, Sicherung einspielen und Sperren.
- Bei Änderungen an Icons oder Manifest in `sw.js` die Version bei `CACHE` erhöhen.
