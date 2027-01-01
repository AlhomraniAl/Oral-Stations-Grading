# Oral Stations Grading

A self-marking practice site for emergency medicine oral exam stations. Pick a station, answer it, reveal the marking key, mark each item and see your grade.

The site is static: `index.html` plus encrypted files in `data/`. The stations and pictures are encrypted with AES-256-GCM, using a key derived from a passphrase, and are decrypted only in the browser.

Results are saved in the browser you use and are not sent anywhere.

## Put it online

In this repository, open **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`. The page must be opened over https, so opening `index.html` directly from disk may not work.
