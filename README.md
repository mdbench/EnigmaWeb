# EnigmaWeb
EnigmaWeb is a lightweight, deployable web application that allows users to create file databases where the files can be encrypted with password protection and previewed. If you want to store un-scannable files in your personal Cloud, EngimaWeb has you covered.

---

![EnigmaWeb](https://raw.githubusercontent.com/mdbench/EnigmaWeb/master/demo.png)

---

## Why is it called EnigmaWeb?
The Enigma Machine was invented in 1918 by Arthur Scherbius in Germany. EnigmaWeb was developed to provide an encrypted file storage experience using web technologies.

## Why do we need it?
Browsers have become state of the art applications. Many apps available on app stores can be made with wider compatibility for fractions of the code-base and energy. Cybersecurity is getting harder and harder to achieve and an offline web app makes hacking virtually impossible, a breath of fresh air in a time of insecurity.

## Current Functionality
* **Unified Admin Dashboard:** Combines a file ingestion and storage monitor sidebar with a KPI summary strip and searchable/filterable vault registry in a single-file `EnigmaWeb.html` interface with no external dependencies.
* **Client-Side AES-256-GCM Encryption:** Encrypts files in the browser using the Web Crypto API (`PBKDF2` key derivation with SHA-256 and 100,000 iterations + `AES-GCM` 256-bit encryption) with passphrase prompts on unlock.
* **Preview & Integrated Text File Editor:** Previews decrypted or unencrypted images, PDFs, and text files, and provides a full-screen monospace text editor with live line, character, and byte counts that saves edits back to IndexedDB (re-encrypting automatically when the file is encrypted).
* **Storage & Count Telemetry:** Tracks total vault item/file counts, encrypted vs. plaintext counts, total vault payload size, and browser `navigator.storage.estimate()` usage and remaining quota with a visual capacity bar.
* **Persistent Light & Dark Theme:** Switches between dark and light palettes and saves the selected mode in `localStorage`.
* **Vault Backup Export & Import (`.idb`):** Exports the IndexedDB file store to a downloadable `.idb` JSON archive and restores/imports `.idb` backups into the local vault.
* **File Management & Search:** Supports drag-and-drop or file picker ingestion, creating new blank editable text files directly in the vault, filtering by search query or encryption/text state, downloading files, and deleting records with confirmation.

## Due-Outs
- Add export/import to Database (Local & Cloud)

## Want to contribute?
Seem me a pull request.