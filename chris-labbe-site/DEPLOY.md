# Chris Labbe site: deployment notes

## 1. Set the contact email (required before going live)
The pages currently show EMAIL_PLACEHOLDER. From inside the unzipped `site` folder, run
(replace with your real address):

    sed -i 's/EMAIL_PLACEHOLDER/YOUR_ADDRESS/g' *.html

On macOS use `sed -i '' ...`. Or just open each .html file in an editor and find/replace.
(Appears in contact.html and the footer of every page.)

## 2. Upload to Site5
1. Create a new, independent site/server for the domain (like your other sites).
2. Upload the CONTENTS of the `site` folder (index.html, resume.html, about.html,
   contact.html, 404.html, robots.txt, assets/) into the site's web root (public_html).
3. Point the domain's DNS (A record) at that server; add `www` as a CNAME or A record.
4. Turn on free SSL (Let's Encrypt/AutoSSL) and confirm https works.
5. Optional, only after https works: add the redirect rules in `htaccess-optional.txt`
   as `.htaccess` (Apache). Do not add them before SSL is active or the site will break.

## 3. Domain
- Primary: chrislabbe.com (check availability). Register chris-labbe as a redirect only.
- Keep gclabbe.com where it is (Wix) for now; point it at the new site via a redirect
  or a DNS change later. No transfer needed.

## 4. Retire the old site
- Once the new site is live, unpublish the Wix site (gclabbe.wixsite.com/website)
  and update the website link on LinkedIn.

## 5. To finish later
- Replace assets/headshot.jpg with the new professional photo (square crop, 800x800+).
- Add og:image / canonical tags once the final domain is chosen.
- Review the About page text; it is a draft built only from the resume.
- Replace assets/Chris-Labbe-Resume.pdf when the resume changes (keep the file name).
- Phone number is intentionally not on the public pages (it is in the PDF).
