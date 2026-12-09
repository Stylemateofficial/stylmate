# StyleMate

A free, static website prototype for a digital wardrobe and outfit planner.

## Run it
Open `index.html` in a web browser. No installation or paid service is needed.

## Publish for free with GitHub Pages
1. Create a GitHub account (if you are under 18, ask a parent/guardian to help with account and publishing requirements).
2. Create a new public repository named `stylemate`.
3. Upload `index.html` to the repository's root.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Choose the `main` branch and `/ (root)`, then save.
7. GitHub will provide a public website address after it finishes publishing.

## Included
- Responsive landing page and navigation
- Add clothing items with category, color, and optional photo
- Search and filter the wardrobe
- Remove wardrobe items
- Outfit suggestions by occasion based on saved wardrobe categories
- Example style-gap ideas
- Plans page with Basic, Starter, Premium, and Pro example tiers; plan buttons are preview-only
- Browser-local saving using localStorage

## Important limitations
This is a front-end prototype. Wardrobe data is stored in the current browser on the current device; it is not synced between devices or accounts. There is no real account system, AI image recognition, live product search, or payment/subscription system. The Plans page shows proposed example prices and features only; selecting a plan does not charge anyone or unlock paid features. The outfit builder uses simple category matching rather than AI. Example prices are not live offers.

The site has no paid hosting requirement. A custom domain, cloud database, real AI services, and payment processing may cost money. Keep the first launch simple and do not collect sensitive personal information.


## Clothing photo features
- The **Choose from Photos** control opens the device's image picker in supported browsers, including Safari on iPhone. The visitor chooses which photo to share; the site does not get unrestricted access to their photo library.
- Uploaded images are resized and compressed in the browser before being saved in that browser's local storage.
- The same clothing photos appear in the wardrobe, outfit suggestions, outfit rating choices, and homepage preview.
- Photos remain on that browser/device. This prototype does not upload them to a cloud account or sync them across devices.
- Outfit combinations and ratings still use simple rules; they do not use a trained AI model or generate a virtual try-on image.
