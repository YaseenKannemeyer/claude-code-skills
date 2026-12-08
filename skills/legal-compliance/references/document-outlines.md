# Document outlines

Fill each outline with facts from the codebase scan and the owner's answers. Keep plain language; short sections; an effective date; a visible "Draft for legal review" line at the top until the owner removes it. Never invent an entity name, address, registration number, or certification.

## Privacy policy

1. Who we are: legal entity, address, contact email, data protection contact if required.
2. What we collect, grouped: account data, content you create, payment data (and that card numbers are held by the processor, not us), usage and device data, data from third-party sign-in, support messages.
3. Why we use it, with the legal basis where required (contract, consent, legitimate interest, legal obligation).
4. Who we share it with: the sub-processors list (link), payment providers, legal requests. State plainly that data is not sold.
5. AI and model training: whether user content is sent to AI providers, which, and whether it is used for training (and that it is not, unless opt-in).
6. Cookies and tracking: categories, consent, how to change choices, link to cookie policy if separate.
7. International transfers: where data is stored and processed, the safeguard used.
8. Retention: per data type, and what happens on account deletion.
9. Your rights: access, correction, deletion, portability, objection, withdrawal of consent, complaint to a regulator; how to exercise them (settings page and email); response time.
10. Children: minimum age; what happens if a child's data is found.
11. Security: a short, honest description (encryption in transit and at rest, access controls). No certification claims unless held.
12. Changes to this policy: how users are told.
13. Effective date and version.

## Terms of service

1. Who we are and acceptance (by creating an account or using the service).
2. Eligibility: minimum age, geographic limits.
3. Accounts: accurate information, credential security, one person per account, our right to suspend for breach.
4. The service: what it is, that it may change, beta features.
5. Acceptable use: a short list of prohibited conduct (illegal content, abuse, scraping, circumventing limits, reverse engineering where enforceable).
6. User content: ownership stays with the user; license granted to us only to operate the service; our takedown process; no AI training without consent.
7. Payments and subscriptions: prices, taxes, billing period, auto-renewal with notice, how to cancel, refund policy (link), price-change notice, in-app purchases follow store terms.
8. Intellectual property: ours stays ours; feedback license.
9. Third-party services and links.
10. AI-generated content: that outputs may be inaccurate and are labelled; user responsibility for use.
11. Termination: by the user (delete account) and by us (breach, legal), effect on data.
12. Disclaimers and limitation of liability, in plain language, to the extent the law allows.
13. Governing law and dispute resolution (owner's choice; lawyer to confirm).
14. Changes to terms: notice and re-acceptance when material.
15. Contact and effective date.

## Refund policy

1. What is refundable and within how many days.
2. How to request (email or form), what to include, response time.
3. Subscriptions: cancellation stops renewal; no partial-period refunds unless stated; trial rules.
4. App store purchases: refunds go through Apple or Google; how to request there.
5. Exceptions: abuse, chargebacks.
6. Contact.

## Cookie policy (if separate from the privacy policy)

1. What cookies and similar technologies are.
2. Table: name, provider, purpose, category (strictly necessary, functional, analytics, marketing), duration.
3. How to manage consent in the app and in the browser.
4. Effective date.

## Sub-processors list

A table: provider, purpose (hosting, database, email, analytics, payments, AI), data processed, location, DPA link or status. Plus how customers are notified of changes (date of last update and a mailing list or page).

## Acceptance record (schema)

`terms_acceptances`: `user_id`, `document` (terms, privacy, marketing), `version`, `accepted_at`, `ip_or_device`, `source` (signup, checkout, settings). Write one row per acceptance; never update in place.

## Data retention schedule (table to include in the policy or an internal doc)

| Data | Kept for | Then | Why |
| --- | --- | --- | --- |
| Account and profile | life of account + 30 days | deleted | service |
| Server logs | 30 days | deleted | security |
| Analytics events | 14 months | aggregated or deleted | product |
| Backups | 30 days rolling | overwritten | recovery |
| Support tickets | 2 years | deleted | legal |
| Payment records | as required by tax law | deleted | legal obligation |
