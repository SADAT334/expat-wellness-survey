# Expat Wellness & Care Survey

A mobile-responsive, interactive web survey built to explore the mental health, nutrition, and cultural care needs of expats living abroad. Designed to feel calm, welcoming, and friction-free while routing anonymized research data and optional raffle entries directly to Google Sheets and Google Drive.

**Live Survey:** [www.sadatmahmud.com/expat-wellness-survey](https://www.sadatmahmud.com/expat-wellness-survey/)

---

## Key Features

* **Interactive Card Flow (13 Questions):** Combines single-choice cards, swipeable Yes/No cards (with drag physics, stamps, and `ArrowLeft`/`ArrowRight` keyboard support), multi-select cards with mutually exclusive options and an optional *"Other"* text field, currency-aware pricing inputs, and an optional open-ended comment box.
* **Privacy-First Separation:** Survey answers stay anonymous in research sheets. Participants who opt into the **€10 voucher draw** have their contact details routed separately.
* **Automated Google Backend:** Submits JSON payloads via `fetch()` to a Google Apps Script Web App endpoint, which appends rows to **Google Sheets** and automatically overwrites **CSV exports** in Google Drive.
* **Region-Based Routing:** Automatically routes responses into separate tabs based on origin (`List_of_Bangladeshi_Students` vs. `Anonymous_Responses`) and records optional giveaway entries in `Raffale_Entries`.
* **Responsive Botanical UI:** Warm daylight palette with *Lora* and *Plus Jakarta Sans* typography, fluidly scaled for smartphones, tablets, and wide desktop displays with zero external JS frameworks.
* **Networking Sign-Off:** Closes with a clean "Thank You" card inviting collaboration, feedback, and conversation via Website, LinkedIn, and GitHub.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | Vanilla HTML5, CSS3 (Flexbox/Grid, CSS Variables), JavaScript (ES6+) |
| **Hosting** | GitHub Pages (with custom domain) |
| **Backend API** | Google Apps Script Web App (`doPost` endpoint) |
| **Database & Exports** | Google Sheets (`Expat_Survey_Master`) + Google Drive automated `.csv` exports |

---

## Survey Structure (13 Questions)

1. **Current Region** — Single choice
2. **Country / Region of Origin** — Single choice (used for backend tab routing)
3. **Wish for a Psychologist / Counselor Abroad** — Swipe (Yes / No)
4. **Wish for a Nutritionist / Dietitian Abroad** — Swipe (Yes / No)
5. **Held Back from Seeking Support** — Swipe (Yes / No)
6. **Barriers to Wellness Support** — Multi-select + optional custom reason
7. **Past Consultation Format** — Multi-select (with exclusive option)
8. **Native Language & Cultural Comfort** — Swipe (Yes / No)
9. **Interest in an Affordable Home-Region Platform** — Swipe (Yes / No)
10. **Preferred Currency** — Single choice (`EUR`, `USD`, `GBP`, `CAD`, `AUD`, `AED / SAR`)
11. **Fair Price for a 45-min Psychologist Session** — Numeric input
12. **Fair Price for a Nutrition Consultation + Meal Plan** — Numeric input
13. **Extra Comments** — Optional open-ended textarea
* **Final Step:** Optional €10 voucher draw (Name, Email, and consent checkbox) or anonymous submission.

---

## Project Setup & Deployment

### 1. Frontend (GitHub Pages)
1. Clone or fork this repository.
2. Open `index.html` and replace `SCRIPT_URL` with your own Google Apps Script Web App `/exec` URL.
3. Push to GitHub and enable **GitHub Pages** under **Settings → Pages**.

### 2. Backend (Google Sheets + Apps Script)
1. Create a Google Sheet named `Expat_Survey_Master` with three tabs matching your script exactly:
   * `Anonymous_Responses`
   * `Raffale_Entries`
   * `List_of_Bangladeshi_Students`
2. Open **Extensions → Apps Script**, add your `Code.gs` script (including `Extra Comments` in `surveyHeaders` and `data.extraComments || ""` in `surveyAnswers`), and set your target Google Drive `FOLDER_ID` for CSV exports.
3. Deploy via **Deploy → New deployment → Web app**:
   * **Execute as:** Me
   * **Who has access:** Anyone
4. Whenever you edit `Code.gs`, publish an update under **Deploy → Manage deployments → Edit → Version: New version → Deploy**.

---

## Data Privacy Note

* The survey collects no tracking cookies or account sign-ins.
* Raffle contact information (name and email) is strictly optional, requires explicit consent, and is intended only for running the voucher draw and deleted afterward.

---

## Connect & Collaborate

Have an idea worth building together, honest feedback to share, or up for a thoughtful debate over coffee (virtual or real)? Feel free to reach out:

* **Website:** [sadatmahmud.com](https://www.sadatmahmud.com/)
* **LinkedIn:** [linkedin.com/in/sadatmahmud](https://www.linkedin.com/in/sadatmahmud)
* **GitHub:** [github.com/SADAT334](https://github.com/SADAT334)
