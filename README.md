<div align="center">
<a name="readme-top"></a>

![SPM Results Studio](./cover.png)

<img src="./logo.svg" width="60" height="60" alt="">

# SPM Results Studio

Enter sample SPM grades, preview a results slip and explore an indicative UPU eligibility report. This is an independent educational tool. Its output has no official status.

[Quick start](#quick-start)  ·  [Walkthrough](#walkthrough)  ·  [Source guide](#source-guide)  ·  [Production build](#production-build)

[Visit website](https://spm-s.vercel.app/) · [Portfolio](https://ilrksy.com/)

<kbd>Vite</kbd> <kbd>React</kbd> <kbd>TypeScript</kbd> <kbd>Motion</kbd>

</div>

---

## Quick start

Use Node.js 22 and npm from the repository root.

```sh
npm ci
npm run dev
```

Open the URL printed in the terminal.

## Walkthrough

Use fictional candidate information and check the print layout. Confirm actual entry requirements with the relevant institution.

## Source guide

| File | Responsibility |
| :--- | :--- |
| [`src/components/SpmForm.tsx`](src/components/SpmForm.tsx) | Candidate details and grades |
| [`src/components/SpmPreview.tsx`](src/components/SpmPreview.tsx) | Results preview |
| [`src/components/UpuEligibilityCalculator.tsx`](src/components/UpuEligibilityCalculator.tsx) | Eligibility estimates |
| [`src/utils/upuReportPdf.ts`](src/utils/upuReportPdf.ts) | Report export |

## Production build

Run `npm run build` to generate the production files in `dist/`.

<p align="right"><a href="#readme-top">↑ Back to top</a></p>
