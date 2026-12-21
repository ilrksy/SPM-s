# SPM Results Studio

Enter sample SPM grades, preview a results slip and explore an indicative UPU eligibility report. This is an independent educational tool. Its output has no official status.

**Vite · React · TypeScript · Motion**

## Run locally

Use Node.js 22 and npm from the repository root.

```sh
npm ci
npm run dev
```

Open the local URL printed in the terminal. Use fictional candidate information and check the print layout. Confirm actual entry requirements with the relevant institution.

## Where to make changes

| File | Responsibility |
| :--- | :--- |
| [`src/components/SpmForm.tsx`](src/components/SpmForm.tsx) | Candidate details and grades |
| [`src/components/SpmPreview.tsx`](src/components/SpmPreview.tsx) | Results preview |
| [`src/components/UpuEligibilityCalculator.tsx`](src/components/UpuEligibilityCalculator.tsx) | Eligibility estimates |
| [`src/utils/upuReportPdf.ts`](src/utils/upuReportPdf.ts) | Report export |

Run `npm run build` to generate the production files in `dist/`.
