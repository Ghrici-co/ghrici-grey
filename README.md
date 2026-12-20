# Ghrici & Grey Properties & Realty

Property gallery website. `index.html` holds the page and the listings; photos live in `photos/<property>/`.

- The three big bands at the top are set by `FEATURED` in `index.html` (listing names). Budget bands are `BUD` (by starting price).
- The grid uses small 720×900 cover thumbnails in `thumbs/<property>/`, one per listing (same file name as its first photo). Make one whenever a listing is added or its cover changes.
- Owner mode: open `https://ghriciproperty.com/#admin` and paste a fine-grained GitHub token (this repo only, Contents: read and write). It adds a "Delete this photo" button to each gallery and commits the change straight to `main`. Always `git pull` before editing, because deletions are committed from the browser.
