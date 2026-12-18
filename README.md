# Power BI Manufacturing + General BI Portfolio

A responsive dark-theme static portfolio starter for GitHub Pages.

## 1. Personalize before publishing
Search and replace:
- `Your Name`
- `your.email@example.com`
- LinkedIn and GitHub `href="#"` placeholders
- Add CV link
- Update certification names to match your certificates

Do not claim a project is completed until you have built it and validated the results. The project pages are case-study templates.

## 2. Add your dashboard screenshots
Create a screenshot folder such as `assets/images/`.
Use sanitized screenshots only. Example:
```html
<img src="../assets/images/oee-dashboard.png" alt="OEE dashboard screenshot">
```
Keep screenshots free of employee names, customer data, company confidential metrics, and other sensitive information.

## 3. Add Power BI report links
Only embed or link to a report that you are allowed to share publicly. Power BI Publish to web makes the report accessible to anyone on the internet and can expose underlying model data. Use synthetic/sample data for public portfolio reports. If public embedding is not appropriate, use static screenshots and a short walkthrough instead.

## 4. Publish with GitHub Pages (free)
1. Create a GitHub account if you do not already have one.
2. Create a **public** repository named exactly `YOUR-USERNAME.github.io`.
3. Upload the contents of this folder to the repository root (the `index.html` file must be at the root).
4. Open repository **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch **main** and folder **/(root)**, then click **Save**.
7. Wait for deployment. Your website address will be `https://YOUR-USERNAME.github.io/`.
8. Open the URL and test all navigation and project links.

GitHub Pages may take several minutes to publish after the first setup or a new push.

## 5. Suggested project workflow
For each project:
1. Define the business question and intended decision.
2. Use a public or synthetic dataset.
3. Document data cleaning, model design, DAX and KPI definitions.
4. Validate totals and calculations.
5. Capture 2–4 clean screenshots.
6. Write 3–5 evidence-based insights and practical recommendations.
7. Update the relevant project page and replace placeholder links.

## Folder structure
```
.
├── index.html
├── assets/
│   └── css/
│       └── style.css
├── projects/
│   ├── production-performance.html
│   ├── oee-machine-efficiency.html
│   ├── capacity-planning.html
│   ├── quality-defect-analysis.html
│   └── sales-business-kpis.html
└── README.md
```
