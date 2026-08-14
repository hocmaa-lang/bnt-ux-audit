# Ben & Tonic — UX/UI audit

A single encrypted page. `index.html` holds the report as AES-256-GCM ciphertext;
the key is derived in the browser with PBKDF2-SHA256 (310,000 iterations) from the
username and password, which are never stored here and never sent anywhere.

Without the credentials this repository contains no readable content.

Credentials are distributed separately.
