# Heart Assistant | Arabic UI Concept

An Arabic, right-to-left interface concept for an AI-assisted heart-rate monitoring experience. The page presents a product vision for combining wearable-device readings, clinician-provided context, and medical guidance to help users understand heart-rate patterns.

## Current Scope

This repository currently contains a single static HTML page:

- `index.html`: Arabic RTL landing page and interactive presentation sections.
- HTML and CSS for the interface and layout.
- Small vanilla JavaScript interactions for expandable sections and tabs.

## Important Limitations

This repository is a front-end concept/prototype, not a deployed medical product.

- It does not connect to wearable devices.
- It does not include a backend, database, authentication, or live AI inference.
- It does not perform clinical diagnosis or replace professional medical advice.
- The capabilities described on the page are product-concept descriptions, not proof of implemented integrations.

## Run Locally

No build step is required.

1. Clone the repository.
2. Open `index.html` in a modern browser.

Or start a local static server from the project directory:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Next Steps

Potential engineering milestones:

1. Define the data model and supported wearable integrations.
2. Design a secure backend and consent-based data flow.
3. Implement authentication and audit logging.
4. Add evidence-grounded explanations with clear source attribution.
5. Evaluate the system with clinically reviewed test cases before making health-related claims.

## Author

Nour Elsayed
