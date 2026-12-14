# Every line has a back

A web experience for a Communication Design social cause project on the glorification of burnout.

**Live page:** add your GitHub Pages link here after publishing, for example `https://your-username.github.io/every-line-has-a-back/`

## What it is

The page looks like an ordinary free CV template. As the reader lingers on each achievement, a handwritten cost fades in behind it, such as "took 2 days of leave in 14 months". Each line of a CV has a back.

The project's message: every line on a CV has a hidden price. Know what each one costs and decide whether it was worth it.

## How it works

- **Lingering reveals the cost.** Each costed line must sit in the middle of the screen for about 1.5 seconds before its note fades in. Fast scrollers see a perfect CV.
- **Night mode.** If the page is opened between 9 pm and 5 am, the costs start faintly visible and appear faster.
- **Hold to the light.** Press and hold the CV (finger or mouse) and every cost shows at once while the front text fades.
- **What's on the back of yours?** At the end, readers enter up to three CV lines and their costs and get a shareable image card. The card is made in the browser. Nothing is sent or stored.
- **Accessibility.** If a device has reduced motion turned on, all costs show statically. A "Show all costs" button also reveals everything.

## Files

- `index.html`: the whole site, in one file with no other dependencies except the Caveat font from Google Fonts.

## Publish with GitHub Pages

1. Make the repository public and upload `index.html`.
2. Open **Settings > Pages**.
3. Set **Source** to "Deploy from a branch", choose the **main** branch and the **/ (root)** folder, then save.
4. After a minute or two the link appears on the same page.

## Edit the content

Open `index.html` and change the text directly.
- Each cost is a `<span class="cost">` inside its line.
- The CV's name, jobs and education are plain HTML text.
- The wait before a cost appears is `dwell` in the script (milliseconds; 1500 by default, 700 at night).

## Notes

- The CV belongs to a fictional person, Maya Rao, at invented employers. Any resemblance to real people or companies is a coincidence.
- The page is designed to look like a normal template site until the costs appear, so the title and link preview are deliberately neutral.

## Credits

- Handwriting font: Caveat, from Google Fonts (SIL Open Font License).
- Serif text uses the system's Times New Roman, falling back to Times or a similar serif.
