# Universal Challenge 2: Attendee Instruction Guide

A static website that guides attendees through the Southridge Video scheduling investigation lab (Challenges 0 to 4 plus the wrap-up).

## Pages

| Page | Content |
|---|---|
| `index.html` | Overview, scenario, stage list, setup and ground rules |
| `challenge-0.html` | Secure Foundation |
| `challenge-1.html` | Build the MVP |
| `challenge-2.html` | Ground It |
| `challenge-3.html` | Give It Tools |
| `challenge-4.html` | Harden & Demo |
| `wrap-up.html` | Demo sequence, regression checklist, debrief and checkpoint log |

Every page is self-contained (styles and script are inline), so there is no build step.
Checklist ticks are saved in each attendee's own browser (local storage) and never leave their device.

## Publish with GitHub Pages

1. Create a repository (for example `universal-challenge-2`) and upload all files in this folder, including `.nojekyll`, to the root of the `main` branch.
2. In the repository, open **Settings > Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose **main** and **/ (root)**, then select **Save**.
4. After a minute or two the site is live at `https://<your-account>.github.io/<repository-name>/`. Share that link with attendees.

To publish from a `docs` folder instead, put these files in `/docs` and choose that folder in step 3.
