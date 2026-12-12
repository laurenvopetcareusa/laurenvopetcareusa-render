# Laurenvo Pet Care USA — Render site

Static HTML blog on Render (free static site). Added Dec 12, 2026 as part of
the Adsterra expansion: full HTML control, ads allowed, weekly posting
(Wednesdays).

- Live URL: https://laurenvopetcareusa.onrender.com/ (update if name differs)
- Source repo: https://github.com/laurenvopetcareusa/laurenvopetcareusa-render
- Local files: ~/workspace/goals/laurenvo-pet-care-usa-blog/render-site/
  (this folder is the git repo; post-template.html is gitignored, local only)

## Weekly publish process (Wednesdays, in the daily blog run)
1. Write the post from post-template.html (answer-first style, Key Takeaways,
   question headings, tables, vet red flags, FAQs, Sources as real hyperlinks).
2. 1–3 live-verified laurenvo.com links. Portrait featured image: save the
   image file in this folder and reference it by relative path.
3. Add the post card to index.html and the URL to sitemap.xml (clean URLs,
   no .html — Render serves pretty URLs).
4. git add -A && git commit && git push — Render auto-deploys on push.
5. Verify the post loads live, pin it on Pinterest (board by topic, 8–10
   hashtags), log a Work Log row with Site = Render.
6. Request indexing in Google Search Console once the property is verified
   (HTML file method). Until then, verify live only.

## Ads
Adsterra code goes in the <head> (popunder/social bar) or body (banner/
native) of index.html and every post page once Heshan provides the codes.
Track status in the "Adstera Records" Google Sheet.
