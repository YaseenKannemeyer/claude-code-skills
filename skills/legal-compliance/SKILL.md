---
name: legal-compliance
description: Legal and compliance checklist for an app or website before launch, worked through item by item and tracked in a file. Covers privacy policy, terms, refund policy, cookie banner that blocks trackers until consent, marketing consent and unsubscribe, recorded acceptance of terms, data access and deletion, retention limits, data minimization, parental consent, no AI training on user data, auditing third-party SDKs, DPAs and a sub-processors list, auto-renewal disclosure, easy cancellation, no hidden fees, no fake timers, fake reviews, unsupported or false SOC 2 claims, or dark patterns, labelling AI content, color contrast, alt text, keyboard navigation, asset and open-source licenses, logo permission, DMCA agent, uptime claims, and business contact details. Use whenever the user mentions legal, privacy, GDPR, POPIA, CCPA, COPPA, terms, cookies, consent, compliance, accessibility, licenses, app store review, or not wanting legal trouble. For technical security use security-hardening.
---

# Legal and compliance checklist

Most legal trouble for small apps comes from a few repeatable things: collecting data without saying so, making it hard to leave, claiming what is not true, and shipping assets without the right to. This list is a compliance pass, not legal advice. Anything jurisdiction-specific (which privacy law applies, consumer-protection wording, children's data) gets written as a draft and marked for a lawyer's review.

## How to run this checklist

1. **Tracker** at `docs/checklists/legal-compliance.md` with every numbered item at `[ ]`. Status key: `[x]` done, `[-]` not applicable with reason, `[!]` needs the user or a lawyer, with the exact question.
2. **Scan** before asking: what data the app collects (forms, auth, analytics, crash reporting, SDKs, logs), where it goes (every third-party domain and SDK), whether there are payments or subscriptions, whether minors could use it, which countries users are in, what marketing emails exist, and every image, font, and dependency.
3. **Ask once**, grouped: legal entity name and address, contact email, countries served, whether anyone under 18 (or 13 or 16 depending on law) can sign up, which analytics and ad SDKs are intentional, the refund rules they actually want, the uptime they can actually keep.
4. **Fix in the product first, then write the documents.** A privacy policy that describes tracking the app no longer does is simpler than one that justifies it. Remove unnecessary collection (item 20) before documenting what remains.
5. **Draft documents from `references/document-outlines.md`**, filled with the real facts from steps 2 and 3. Every draft gets a visible "Draft for legal review" note until the user removes it. Never invent a company address, registration number, or certification.
6. **Finish** with the accessibility checks (section E), lint and typecheck, and the report.

## The checklist

### A. Documents and disclosures

1. **Privacy policy.** Lists what is collected, why, legal basis where required, retention, third parties and sub-processors, user rights and how to exercise them, contact details, effective date. Linked from the footer, sign-up, settings, and the app store listing. Draft from the outline.
2. **Terms of service.** Scope, account rules, acceptable use, payment and renewal terms, termination, liability limits, governing law, contact. Linked everywhere the privacy policy is.
3. **Refund policy.** Clear rules and timeframes, stated before purchase and in the terms. App store purchases follow the store's refund process; say so.
4. **Auto-renewal disclosure.** Price, billing period, renewal date, and how to cancel shown before the purchase button, in the confirmation email, and in settings. Stores require this on the paywall.
5. **No hidden fees.** Every charge (tax, processing, add-ons) is visible before checkout; the total matches what is billed.
6. **Realistic uptime commitments.** Do not promise 99.99 percent without the infrastructure and monitoring to back it. State what is actually offered, or remove the claim.
7. **Business contact details.** Legal entity name, physical or registered address, and a working email on the site and in the policies. Several jurisdictions require this on any commercial site.
8. **Sub-processors list.** A public page listing each third party that processes user data (hosting, database, email, analytics, payments, AI providers), what they process, and where.
9. **Data processing agreements.** A signed or accepted DPA with every sub-processor that handles personal data (most providers offer one in their dashboard), and a DPA offered to business customers if the app serves businesses.
10. **DMCA designated agent.** If users can upload or post content viewable by others and US users are served, register an agent with the US Copyright Office and publish a takedown procedure. Otherwise mark `[-]` with the reason.

### B. Consent and acceptance

11. **Cookie and tracker consent.** A banner with equal-prominence Accept and Reject, granular categories, and a way to change the choice later. Nothing non-essential loads before consent (item 12). Not needed if the site sets only strictly necessary cookies and no trackers; then say so in the policy.
12. **Block trackers until consent.** Analytics, ads, session replay, and social pixels are initialized only after the user opts in. Verify in the network tab with a fresh profile: no third-party tracking requests before clicking Accept.
13. **Accept terms checkbox.** An unchecked checkbox at sign-up and at purchase: "I agree to the Terms of Service and Privacy Policy", with links. Not pre-ticked, not bundled with marketing.
14. **Record acceptance.** Store user ID, document version, timestamp, and IP or device for each acceptance. Re-prompt when the terms materially change.
15. **Separate marketing consent.** Its own unchecked checkbox, worded plainly, stored with timestamp and source. Transactional emails do not need it; marketing does.
16. **Unsubscribe in every marketing email.** One-click link in the footer that works without logging in, honored within the legal window; plus List-Unsubscribe headers. Transactional emails are exempt but should link to notification settings.
17. **Parental consent.** If the app is directed at children or knowingly serves users under the applicable age (13 in the US under COPPA, 13 to 16 in the EU), get verifiable parental consent before collecting data, or set a minimum age at sign-up and enforce it. Mark `[!]` for the lawyer either way.

### C. User data: rights and minimization

18. **Access and deletion requests.** A self-service way (settings) and an email route to export their data and delete the account, completed within the legal window, with deletion propagated to sub-processors and backups on schedule. Apple and Google require in-app account deletion for apps with sign-up.
19. **Data retention limits.** A written schedule per data type (logs, analytics, backups, inactive accounts, support tickets) with automated deletion. Default: keep only as long as needed for the stated purpose.
20. **Stop collecting unnecessary data.** Remove fields, events, and permissions that nothing uses (birthday, gender, precise location, contacts, full address, raw IPs in analytics). Each remaining field has a reason in the privacy policy.
21. **Prevent unauthorized AI training on user data.** Check every AI or analytics provider's terms for training on submitted data and opt out or use the API tier that does not train; say in the policy whether and how user content is used for model training; do not train on user content without explicit opt-in consent.
22. **Audit third-party SDKs, analytics, and tracking.** List every SDK and script with what it collects, its purpose, and whether it is in the privacy policy and consent banner. Remove what is not intentional. On mobile, fill the App Store privacy nutrition labels and Google Play Data safety form from this list, and use the iOS App Tracking Transparency prompt for anything that tracks across apps.

### D. Honesty and dark patterns

23. **Remove fake countdown timers** and fake scarcity ("only 2 left") unless they are real and verifiable.
24. **Remove fake reviews and testimonials.** Only real, attributable reviews with permission; no AI-written "customer" quotes; disclose incentivized reviews.
25. **Remove unsupported claims.** "#1", "fastest", "guaranteed results", health or financial outcomes, and statistics need evidence or go.
26. **Remove false certification claims.** No SOC 2, ISO 27001, HIPAA, GDPR-certified, or PCI badges without the actual report or certificate. "GDPR compliant" as a badge is itself a claim to avoid.
27. **Remove dark patterns.** No pre-ticked boxes, confirm-shaming ("No, I don't want to save money"), hidden close buttons, forced continuity, misdirection, nagging, or asymmetric Accept/Reject buttons.
28. **Make subscriptions easy to cancel.** Cancellation is as easy as sign-up: in settings, online, no call required, no retention maze. In-app purchases link to the store's subscription management.
29. **Label AI-generated content.** Where the app shows text, images, audio, or video produced by AI, say so visibly, and disclose AI use in the terms. Do not present AI output as human-authored.

### E. Accessibility

30. **Color contrast.** Text at 4.5:1 against its background (3:1 for large text and UI components) in both light and dark themes. Check every token pair with a contrast checker; fix tokens, not individual screens.
31. **Alt text on images.** Every meaningful image has a description; decorative ones are hidden from assistive tech. (Wording and content-image rules: seo-technical-audit item 20. Here: decorative images, contrast, keyboard.)
32. **Keyboard navigation.** Every interactive element reachable and operable with Tab, Enter, Space, Escape, and arrows; visible focus ring; logical order; no keyboard traps; skip link on web. On mobile, every control has an accessibility label and role, and screen reader order makes sense.

### F. Licenses and intellectual property

33. **Customer logos.** No logo on the site without written permission; keep the permission on file.
34. **Image, font, and code licenses.** Every image, icon, illustration, animation, and font has a license that permits the use (commercial, app embedding, modification), recorded in a `docs/licenses.md` or `CREDITS` file with source, author, license, and attribution text where required. Replace anything unlicensed. lottie-animations records its asset licenses in this same file.
35. **Open-source license obligations.** Generate the dependency license list (`npx license-checker --summary` or equivalent), flag copyleft licenses (GPL, AGPL, SSPL) and anything with "unknown", include required notices in an in-app or website licenses page, and check that the app's own license is compatible.

## Report format

```
## Legal and compliance: <app>
Fixed in product (<n>): <item>: <what changed>
Documents drafted (<n>): <file>: <marked for legal review>
Not applicable (<n>): <item>: <reason>
Needs you or a lawyer (<n>): <item>: <exact question or action>
```

**Scoped runs.** If the caller names a scope, mark every out-of-scope item `[-] out of scope` and work only the rest.
