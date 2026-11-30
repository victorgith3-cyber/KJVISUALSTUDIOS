KJ Visual Studios - one-page booking site

index.html is ONE self-contained file: the photos and the favicon are built in,
so it works when double-clicked, uploaded to any host, or pushed to GitHub.

OPEN IT: double-click index.html (extract the zip first).
DEPLOY: put index.html in a folder by itself and upload that folder to Vercel, Netlify,
Cloudflare Pages or GitHub Pages. (Vercel's free Hobby plan is non-commercial only.)

EDIT TEXT: open index.html in a text editor, find "EDIT THIS BLOCK FOR EACH CLIENT".

GOOGLE SHEET (lets the owner edit prices, hours, announcements, closed dates)
1. Upload kj-sheet-template.xlsx to the OWNER's Google Drive, open it with Google Sheets.
2. In Sheets: File > Share > Publish to web. Publish the "Services" tab as
   Comma-separated values (.csv), copy the link. Repeat for the "Settings" tab.
3. In index.html, paste the two links into:  sheet: { services: "...", settings: "..." }
4. Re-deploy. From then on the owner only edits the sheet (changes show within ~5 minutes).
PHOTOS: the owner uploads a picture to Google Drive (share: Anyone with the link), copies the link
and pastes it into the Photo column of that service (several links separated by commas are fine).
Leave Photo empty to keep the built-in photos. Hours, tagline, announcement and closed days
come from the Settings tab.
If the sheet is unreachable, the site simply shows the built-in text.

TO DO BEFORE GOING LIVE
- Confirm opening hours (Mon-Sat, 9am-6pm is a guess).
- Confirm the clients in the sample photos agreed to be shown.
