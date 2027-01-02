# Privacy Notice for Cross-Checking

Effective: January 1, 2027

[Deutsche Fassung](PRIVACY.md)

The Cross-Checking plugins by Olaf Wulf consist of instructions and review roles for independent quality checks of drafts, plans, code, texts, and websites. The package does not operate its own server, database, or any analytics or tracking services.

By using the plugins, Olaf Wulf does not gain access to your prompts, code, files, review reports, or personal data. The package does not store user input with the publisher and does not independently transmit data to the publisher.

The AI application used (such as Claude, Claude Code, or Google Antigravity) processes inputs, files, and outputs under the terms and privacy policies of its respective provider. Cross-Checking does not alter that processing or the retention periods applicable there.

All reviewer roles operate strictly read-only and are instructed never to read or output `.env` files, secret folders, SSH configurations, keys, or passwords. When a review explicitly concerns user-named public URLs of the user's own websites (or an explicitly requested read-only check of the user's own configured server), only targeted single read-only fetches are performed through the user's own AI application (no mass crawling, no form submissions, no write/POST requests, zero interaction with website chatbots, and an immediate stop-gate before any active testing). No project files are written during a review; the main assistant announces the project-file status right below the top status table and only creates a missing `Start.md` or appends dated out-of-scope side findings to `Nebenbefund.md` inside an active local project folder after explicit user confirmation, solely locally in the user's own environment (opt-out in one sentence; no files are created without a local project folder; code and production files remain untouched).

When contacting the publisher voluntarily or making public GitHub posts, the publisher processes the information provided to handle your request (legal basis: Art. 6(1)(f) GDPR). Data is deleted once it is no longer needed for handling the inquiry or legal obligations. Please do not publish confidential texts or personal data of third parties.

Controller and contact: Olaf Wulf, Adalbert-Stifter-Straße 12, 30655 Hannover, Germany, e-mail: hallo (AT) meine-kaffeewelt.de. You have the right of access, rectification, erasure, restriction of processing, objection, and the right to lodge a complaint with a supervisory authority (e.g., the State Commissioner for Data Protection of Lower Saxony, Germany). More information on the QuellPass tool suite is available at https://quellpass.eu.
