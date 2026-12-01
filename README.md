# Sulav Indra Paul — Researcher Website

A responsive, single-page academic profile built with plain HTML, CSS, and JavaScript for GitHub Pages.

## Publish with GitHub Pages

1. Open the repository **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Select **main** and **/(root)**, then click **Save**.
4. When GitHub finishes deploying, visit **https://sulavindrapaul.github.io/**.

The repository is currently private. If GitHub Pages does not offer publishing for this repository on your plan, make the repository public or use a plan that supports Pages from private repositories. Changing repository visibility is your choice; the site files are ready either way.

## Update your information

Edit `index.html` in GitHub and commit the changes. The page is intentionally framework-free, so you can update its text and styling directly.

## Add conference and presentation pictures

1. Create a folder named `images` in the repository.
2. Upload your photos to that folder. Use short names such as `iafp-2026.jpg`.
3. In `index.html`, find a placeholder card in the **Conference presentations** section and replace it with this markup. Change the image name, event, year, and caption:

```html
<article class="gallery-slot">
  <img src="images/iafp-2026.jpg"
       alt="Sulav presenting research at the IAFP Annual Meeting"
       style="width:100%;height:165px;object-fit:cover;border-radius:7px">
  <div class="slot-caption">
    <b>IAFP Annual Meeting · 2026</b>
    Poster presentation on pecan orchard soil microbiomes.
  </div>
</article>
```

For best results, use landscape photos and add a short, descriptive `alt` text. Commit the changes; GitHub Pages will publish the update automatically.

## Website sections

- About and research themes
- Education and research experience
- Selected peer-reviewed publications with DOI links
- Selected awards and professional service
- Six conference photo placeholders
- Email and scholarly profile links

## Keep details current

Review the education date, award details, publication selection, and conference captions as your CV changes. The site omits your phone number and street address; visitors can contact you by email.
