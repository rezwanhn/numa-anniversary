# A Little World of Us — Numa's anniversary website

A free, mobile-friendly anniversary website made for Numa by Rezwan.

## Preview on your computer
1. Unzip the downloaded folder.
2. Open `index.html` in Chrome, Edge, Safari or Firefox.
3. The website works without installing anything.

## Add your photos
1. Put three JPG, PNG or WebP photos in `assets/photos/`.
2. Open `index.html` in a text editor.
3. Find the three `<div class="photo-slot">` blocks in the Our Story section.
4. Replace each placeholder `<span>...</span>` with an image tag. Example:
   `<img src="assets/photos/our-first-photo.jpg" alt="A favourite photo of us">`
5. Save and refresh the page.

Tip: Use filenames without spaces, such as `first-date.jpg`, `favourite-memory.jpg`, and `recent-photo.jpg`.

## Add music
1. Choose an MP3 file you have permission to use.
2. Rename it `our-song.mp3`.
3. Put it in `assets/music/`.
4. The Play our song button will play it. Browsers require a tap before audio can start.

## Personalise the words
Open `index.html` in a text editor and edit:
- The 16 messages in the `reasons` array near the bottom.
- The anniversary letter in the section with `id="letter"`.
- The three promises in the section with `id="future"`.
- The final hidden note in the element with `id="secretMessage"`.

## Publish free with GitHub Pages
1. Sign in or create a free account at https://github.com/.
2. Create a new repository. A name like `numa-anniversary` is fine.
3. Set it to **Public** (GitHub Pages on the free plan works with public repositories).
4. Upload `index.html` and the `assets` folder to the repository's root (not inside another nested folder).
5. In the repository, open **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Choose branch **main** and folder **/(root)**, then Save.
8. Wait for the Pages deployment to finish. Your website address will look like:
   `https://YOUR-GITHUB-USERNAME.github.io/numa-anniversary/`

## Privacy note
A public GitHub Pages site can be visited by anyone who has the link, and the repository contents are public. Avoid putting private, sensitive, or intimate photos or information on it. The URL is not password-protected. If you want genuine access control, use a hosting service that supports private/password-protected pages.
