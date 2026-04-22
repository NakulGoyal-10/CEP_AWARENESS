# Cyber Safety & Digital Awareness Platform (Expansion Phase)

We are expanding the platform to drastically increase the amount of educational content, add a robust reporting mechanism, introduce Light/Dark mode toggling, and resolve issues with the language dropdown.

## User Review Required

> [!IMPORTANT]
> The new reporting section will contain a "preparation form" where users can input incident details (Scam Type, Amount, Date). This form won't actually send data to a backend (since we have no backend), but it will compile their report and then explicitly instruct them to use this info when they call the **1930** Cybercrime Helpline. Does this align with what you want for the "better reporting section"?

## Proposed Changes

### 1. Light and Dark Mode Toggle
- **[MODIFY] `style.css`**: Define a `.light-mode` class on the body that overwrites CSS variables (`--bg-color`, `--surface`, `--text-main`, etc.) with light color equivalents.
- **[MODIFY] `app.js`**: Add logic to toggle the `.light-mode` class and save the user's preference in `localStorage`.
- **[MODIFY] All HTML Pages**: Add a Sun/Moon `<button>` icon next to the language dropdown.

### 2. Language Dropdown Bug Fix
- **[MODIFY] `style.css` & All HTML Pages**: I will redesign how the header handles the language dropdown on mobile devices so it doesn't get squished or misaligned. I will ensure all hardcoded text within the options is also correctly mapped to `data-i18n`.

### 3. Content Expansion (Knowledge & Quiz)
- **[MODIFY] `learn.html` & `app.js`**: 
  - Add **3 new major sections**: Fake Job Scams, Social Media Identity Theft, and Malware/Phishing Links.
  - Expand existing topics with more detailed text blocks instead of just short sentences.
- **[MODIFY] `quiz.html` & `app.js`**:
  - Add 2 more comprehensive questions to the quiz (e.g., regarding Fake Job Offer letters and Social Media impersonation).

### 4. Better Reporting Section
- **[MODIFY] `report.html` & `app.js`**:
  - Introduce a comprehensive form that asks the user for:
    - Incident Type (dropdown)
    - Date of Incident
    - Description of what happened
    - Amount lost (optional)
  - On submission, display a clear "Action Plan" telling them to provide this exact information when they dial the 1930 Helpline or visit `cybercrime.gov.in`.

## Open Questions

> [!CAUTION]
> 1. For the newly added content (Jobs, Social Media, Malware), do you want this text to be very simple bullet points or more dense paragraphs? (I recommend bullet points for readability in rural areas).

## Verification Plan
1. **Automated locally**: I will use my browser subagent to test the Light/Dark mode toggle.
2. **Subagent testing**: Verify that the new reporting form can be filled out and correctly shows the prompt. 
3. **Mobile testing**: The browser subagent will simulate a mobile viewport to guarantee the language dropdown and new toggle display perfectly side-by-side.
