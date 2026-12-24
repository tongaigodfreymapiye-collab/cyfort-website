# CYFORT Technologies website — GitHub Pages starter

## Included
- Responsive CYFORT-branded website using the supplied logo.
- Separate clickable service cards with problem / solution / benefits descriptions.
- Service stack and indicative budget calculator.
- Promotion-code demo applying one discount across the aggregate basket.
- Enquiry-to-delivery progress flow, terms preview, signature canvas, invoice download, payment-proof upload status.
- FAQ assistant based on the CYFORT service model.
- Careers section with unsolicited and posted-role applications and recruitment stages.
- Five-minute complementary-service upsell prompt while a basket is active.

## Run locally
Open `index.html` in a modern browser. For best results, use a local static server, for example:
`python -m http.server 8000`

## Publish with GitHub Pages
1. Create a GitHub repository, e.g. `cyfort-website`.
2. Upload `index.html`, `assets/`, and this README to the repository root.
3. In repository Settings → Pages, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
4. GitHub will provide the public Pages URL after deployment.

## Important production integrations not included in this static demo
This is a front-end prototype. Browser-only JavaScript cannot securely provide:
- Real customer accounts, cross-device tracking, CRM persistence or staff dashboards.
- Email delivery, official tax-compliant invoice numbering, payment processing or banking instructions.
- Legally robust electronic signatures, tamper-evident signed PDFs, identity verification or audit trails.
- Secure storage/virus scanning of uploaded payment proofs, manual approval workflow, or career CV storage.
- Authenticated admin promotion management, real scheduled upsell control per customer, or secure applicant tracking.

Before taking real customer data or payments, connect a secure backend (e.g. Supabase or another managed database/auth/storage service), server-side functions, an email provider, an approved payment provider, and an e-signature provider. Add role-based access for CYFORT staff, audit logs, encryption, retention/deletion rules, privacy notices and backups. Never put API keys, banking credentials, or privileged secrets in this static repository.

## Commercial and legal configuration required
- Replace the placeholder contact email `info@cyfort.example`.
- Add verified company registration, address, tax/VAT details and official banking/payment details.
- Have the service terms, privacy notice, cancellation/refund clauses and electronic signature process reviewed by qualified counsel for each target jurisdiction.
- Configure actual response hours and staffing before advertising guaranteed 24/7 human support.
- Validate prices, tax treatment, service scope, exclusions and availability before issuing official quotations.

## Demo behaviour
All customer and career actions are local to the current browser session. Uploads are not transmitted to CYFORT. Invoice downloads are HTML previews, not statutory invoices. Payment proof remains a local pending status; no real payment is verified. The 5-minute upsell timer runs while the page is open and the basket is non-empty.
