# Lab 8 Extra Credit — Custom Secret Scanning Pattern (Credit Card)

Use this custom pattern in **Settings → Advanced Security → Secret scanning → Custom patterns → New pattern**.

## Pattern Name
`Credit Card Number (Luhn-Candidate)`

## Regular Expression (Dry-Run Ready)
```regex
\b(?:4[0-9]{12}(?:[0-9]{3})?|5[1-5][0-9]{14}|3[47][0-9]{13}|6(?:011|5[0-9]{2})[0-9]{12}|(?:\d{4}[-\s]){3}\d{4})\b
```

## Masked Findings Detected Locally (Luhn-Valid Lab Fixtures)
- `data/static/users.yml:22` → `****-****-****-4368`
- `data/static/users.yml:26` → `****-****-****-8108`
- `data/static/users.yml:58` → `****-****-****-8705`
- `data/static/users.yml:82` → `****-****-****-6208`
- `data/static/users.yml:102` → `****-****-****-2754`
- `server.ts:238` → `****-****-****-5491`

> **Note:** Remember to run **Dry run** first before clicking **Save**, and enable **Push protection** for the custom pattern only after confirming intentional lab fixtures.
