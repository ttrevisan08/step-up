# Step Up

Website for **Step Up**, a student-led initiative adapting the [schoolhouse.world](https://schoolhouse.world) peer-tutoring model to bring free English bootcamps to low-income Brazilian students preparing for international opportunities.

![Step Up website preview](docs/preview.png)

## Impact
- **220+ students** reached across all 5 regions of Brazil, plus Peru and Spain
- **33 trained mentors** and 5 regional coordinators
- **20+ partner schools and NGOs**

## Stack
- Static HTML/CSS and assets hosted directly from this repository (`index.html`, `assets/`).

## Running locally
Open `index.html` in any browser, or serve locally with:

```bash
python3 -m http.server 8000
```

## Process, What I Learned & Next Steps

### Process
The site is one static file. `index.html` holds the markup, the stylesheet, and a short script; the illustrations live in `assets/`. There is no build step.

The page follows the bootcamp. A fixed bar links to how it works, becoming a mentor, and partnerships, and switches the copy between Portuguese and Spanish. After 24px of scroll it picks up a white background. The hero states the offer: free, fully online English classes taught by fluent young mentors, with a certificate at the end. The sections under it spell out the model for students with little access to a formal course, especially low-income students:

- a four-month cycle of about 40 hours
- two live classes a week on Google Meet or Zoom
- one mentor per group, plus conversation meetings, films, and readings
- CEFR levels A1–B2, after a free placement test
- side-by-side paths for mentees and volunteer mentors
- four reasons to mentor, then five certificate types
- the counts printed on the page: 250+ students, 33 mentors, 20+ partner schools and NGOs, 4 countries
- a block for schools and NGOs that closes on `ctt.stepup@gmail.com` and `@stepup.learning`

Color and type are tokens on `:root`: navy `#22375F`, teal `#1F959E`, yellow `#FFD95A`, and ice `#EAFEFF`, with Barlow Condensed for headings and Barlow for text. White, ice, and navy bands separate the student path, the mentor card, and the certificate row. At 960px and 640px the grids stack into one column.

### What I Learned
A peer-tutored bootcamp is easier to trust when the page names the hours, the weekly rhythm, and who teaches: young people who just earned IELTS, TOEFL, DET, or Cambridge, volunteering so low-income students can prepare for international opportunities without paying for a course.

Spanish sits in the same file. Portuguese is the markup; Spanish is one dictionary; the toggle stores `stepup-lang` and, on a first visit, follows the browser language when it starts with `es`. Translated strings keep the same `<mark>` highlights and color spans, because the script writes them with `innerHTML` from that fixed dictionary.

`clamp()` keeps the hero type large at 1280px and still inside a phone width. Blocks fade in with `IntersectionObserver`, and `prefers-reduced-motion` shows them immediately. The word “Seja”, set in `#FFD95A` on the white hero, is the contrast to repair first.

### Next Steps
- Let students, mentors, and schools sign up on the page. The hero buttons and the mentor card open the same Instagram profile.
- Add the free placement test promised under Como funciona, so a student knows their level from A1 to B2 before a cycle starts.
- Publish this static page and link it from the Instagram bio.
- Add a visible focus style on the nav, the language toggle, and the buttons, and darken the yellow hero word on white.
- Use one public set of impact figures in this README and on the page. The page prints 250+ students, 33 mentors, 20+ partners, and 4 countries; the Impact list above uses 220+ and names five Brazilian regions plus Peru and Spain.
