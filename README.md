# Wasatch Sparrow Mahjong — Website

Static HTML/CSS site for Dana Isaacson's mahjong classes in Layton, UT.
Domain: wasatchsparrowmahjong.com

## Files
- `index.html` — Home
- `classes.html` — Class schedule and booking
- `learn.html` — How mahjong works
- `shop.html` — Merch lineup
- `about.html` — Dana's story
- `contact.html` — Contact form
- `styles.css` — Shared design system
- `logo.svg` — Full circular badge logo (placeholder)
- `logo-mark.svg` — Simplified nav-size mark (placeholder)

## To preview locally
Open `index.html` in a browser. All links use relative paths and work file-to-file.

## To deploy
Drop the folder into Vercel as a static site. Point wasatchsparrowmahjong.com DNS at Vercel.
Same process used for Oraqel and Zion Gathering.

## To-do at deploy time
- Replace placeholder logo SVGs with real logo files
- Wire Stripe checkout to the "Reserve · $50" buttons in classes.html
- Wire contact form to email backend (Resend, Formspree, or Vercel form handler)
- Wire newsletter signup
- Real photos in place of the gradient/SVG product placeholders
- Real portrait of Dana on home and about pages
