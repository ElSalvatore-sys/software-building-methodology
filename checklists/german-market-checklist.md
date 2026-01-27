# German Market Checklist

**Requirements for Launching a SaaS in Germany**

---

## Overview

This checklist covers all legal, technical, and business requirements for launching a SaaS product in the German market. Germany has specific requirements beyond standard GDPR compliance.

---

## 1. Legal Requirements

### Impressum (Legal Notice)

**Required by:** Telemediengesetz (TMG) § 5

Every commercial website must display an Impressum. Missing or incomplete Impressum can result in fines up to €50,000.

#### Required Information
- [ ] Full company name with legal form (GmbH, UG, etc.)
- [ ] Full postal address (no P.O. box)
- [ ] Email address for contact
- [ ] Phone number (debated, but recommended)
- [ ] Managing director(s) / Geschäftsführer name(s)
- [ ] Commercial register entry (Handelsregister)
  - Register court (Amtsgericht)
  - Register number (HRB/HRA)
- [ ] VAT identification number (USt-IdNr.)
- [ ] Responsible for content (§ 55 Abs. 2 RStV)

#### Optional/Conditional
- [ ] Professional chamber membership (if regulated profession)
- [ ] Professional title and country of grant
- [ ] Supervisory authority (if regulated)
- [ ] Capital stock (for AG/KGaA)

#### Impressum Template
```markdown
## Impressum

**[Company Name] GmbH**
[Street Address]
[Postal Code] [City]
Deutschland

**Kontakt:**
E-Mail: info@example.de
Telefon: +49 XXX XXXXXXX

**Vertretungsberechtigter Geschäftsführer:**
[Name]

**Registergericht:** Amtsgericht [City]
**Registernummer:** HRB XXXXX

**Umsatzsteuer-Identifikationsnummer:**
DE XXXXXXXXX

**Verantwortlich für den Inhalt nach § 55 Abs. 2 RStV:**
[Name]
[Address]
```

### Placement
- [ ] Accessible from every page (footer link)
- [ ] Maximum 2 clicks from homepage
- [ ] Clearly labeled ("Impressum" or "Legal Notice")
- [ ] Not hidden or obscured

---

## 2. Privacy (Datenschutz)

### Datenschutzerklärung (Privacy Policy)

**Required by:** DSGVO (GDPR) Art. 13, 14

- [ ] Must be in German for German users
- [ ] Must cover all data processing activities
- [ ] Must name the data protection officer (if applicable)

#### Required Sections
- [ ] Name and contact of data controller
- [ ] Data Protection Officer contact (if required)
- [ ] Purposes of processing
- [ ] Legal basis for processing (DSGVO Art. 6)
- [ ] Recipients of data
- [ ] Transfer to third countries (if applicable)
- [ ] Retention periods
- [ ] User rights (access, rectification, erasure, etc.)
- [ ] Right to lodge complaint with supervisory authority
- [ ] Automated decision-making (if applicable)

#### Service-Specific Sections
- [ ] Web hosting provider
- [ ] Analytics tools (with consent)
- [ ] Cookie usage
- [ ] Newsletter service
- [ ] Payment processing
- [ ] Social media integrations
- [ ] Contact forms

### Data Processing Agreement (Auftragsverarbeitung)
- [ ] DPA signed with all sub-processors
- [ ] Sub-processor list available
- [ ] Technical and organizational measures documented

---

## 3. Cookie Compliance

### TTDSG (Telekommunikation-Telemedien-Datenschutz-Gesetz)

Since December 2021, Germany has stricter cookie requirements via TTDSG § 25.

#### Consent Requirements
- [ ] **Prior consent required** for non-essential cookies
- [ ] Consent must be **voluntary**
- [ ] Consent must be **informed**
- [ ] Consent must be **unambiguous**
- [ ] **Reject must be as easy as Accept**
- [ ] No dark patterns

#### Cookie Banner Requirements
- [ ] Clear explanation of what cookies are used
- [ ] List of all cookie categories
- [ ] Equal prominence for Accept/Reject buttons
- [ ] No pre-checked boxes
- [ ] Link to detailed cookie policy
- [ ] Ability to change consent later

#### Cookie Categories
| Category | Consent Required | Example |
|----------|------------------|---------|
| Essential | No | Session, CSRF |
| Functional | Yes | Language preference |
| Analytics | Yes | PostHog, GA |
| Marketing | Yes | Ad tracking |

#### Technical Implementation
```typescript
// Cookie consent implementation
const cookieCategories = [
  { id: 'essential', name: 'Notwendig', required: true },
  { id: 'functional', name: 'Funktional', required: false },
  { id: 'analytics', name: 'Statistik', required: false },
  { id: 'marketing', name: 'Marketing', required: false },
]

// Only load analytics if consent given
if (getConsent('analytics')) {
  loadPostHog()
}
```

---

## 4. Business-to-Consumer (B2C)

### Widerrufsrecht (Right of Withdrawal)

**Required by:** BGB § 355, Fernabsatzrecht

If selling to consumers (B2C), you must provide:

- [ ] 14-day withdrawal period
- [ ] Widerrufsbelehrung (withdrawal instruction)
- [ ] Muster-Widerrufsformular (withdrawal form)

#### Widerrufsbelehrung Template
```markdown
## Widerrufsrecht

Sie haben das Recht, binnen vierzehn Tagen ohne Angabe von Gründen
diesen Vertrag zu widerrufen.

Die Widerrufsfrist beträgt vierzehn Tage ab dem Tag des Vertragsabschlusses.

Um Ihr Widerrufsrecht auszuüben, müssen Sie uns ([Company], [Address],
[Email]) mittels einer eindeutigen Erklärung (z.B. ein mit der Post
versandter Brief oder E-Mail) über Ihren Entschluss, diesen Vertrag
zu widerrufen, informieren.

[...]
```

#### Exceptions for Digital Products
- [ ] Immediate access provision with consent
- [ ] Acknowledgment of loss of withdrawal right
- [ ] Confirmation on durable medium

### Price Transparency

**Required by:** PAngV (Preisangabenverordnung)

- [ ] Prices include VAT (Bruttopreise)
- [ ] VAT rate displayed (19% or 7%)
- [ ] "inkl. MwSt." label
- [ ] Total price clearly visible
- [ ] Any additional costs disclosed

### Button Labeling

**Required by:** BGB § 312j Abs. 3

The final purchase button must be labeled:
- [ ] "Zahlungspflichtig bestellen" or
- [ ] "Kaufen" or
- [ ] Equivalent clear wording

**NOT allowed:** "Weiter", "Bestellen", "Absenden"

---

## 5. Business-to-Business (B2B)

### AGB (Allgemeine Geschäftsbedingungen)

For B2B, terms are more flexible but still need:

- [ ] Terms accessible before contract conclusion
- [ ] Terms incorporated into contract
- [ ] No surprising clauses (§ 305c BGB)
- [ ] Balanced liability provisions

### Invoicing Requirements

**Required by:** UStG § 14

German invoices must contain:
- [ ] Full company name and address (both parties)
- [ ] Tax number or VAT ID
- [ ] Invoice date
- [ ] Sequential invoice number
- [ ] Service description
- [ ] Service date/period
- [ ] Net amount
- [ ] VAT rate and amount
- [ ] Gross amount

---

## 6. Payment Methods

### Popular German Payment Methods
- [ ] Credit/Debit cards (Visa, Mastercard)
- [ ] SEPA Direct Debit (Lastschrift)
- [ ] PayPal
- [ ] Klarna (Sofort, Pay Later)
- [ ] Giropay
- [ ] German bank transfer (Überweisung)

### Payment Provider Configuration
```typescript
// Stripe payment method types for Germany
const paymentMethods = [
  'card',
  'sepa_debit',
  'klarna',
  'giropay',
  'paypal', // via Stripe
]
```

### SEPA Direct Debit Requirements
- [ ] SEPA mandate collection
- [ ] Mandate reference number
- [ ] Creditor identifier (Gläubiger-ID)
- [ ] Pre-notification (Vorabankündigung)

---

## 7. Technical Requirements

### Language Support
- [ ] German language option available
- [ ] All legal pages in German
- [ ] Error messages in German
- [ ] Email templates in German
- [ ] Support in German

### Data Residency
- [ ] Consider EU/German hosting for sensitive data
- [ ] Document data transfers outside EU
- [ ] Standard contractual clauses if needed

### Accessibility
- [ ] BITV 2.0 compliance (for public sector)
- [ ] WCAG 2.1 AA recommended for private sector

---

## 8. Tax Compliance

### VAT (Umsatzsteuer)
- [ ] 19% standard rate applied
- [ ] 7% reduced rate (where applicable)
- [ ] Reverse charge for B2B EU sales
- [ ] OSS registration (if cross-border B2C)

### Record Keeping
- [ ] 10-year retention for invoices
- [ ] GoBD compliant record keeping
- [ ] Audit trail for changes

---

## 9. Marketing Requirements

### Email Marketing
**Required by:** UWG § 7

- [ ] Double opt-in for newsletters
- [ ] Clear unsubscribe option
- [ ] Company identification in emails
- [ ] No misleading subject lines

### Social Media
- [ ] Impressum also on social profiles
- [ ] Clear distinction: editorial vs. advertising

### Advertising
- [ ] No misleading claims
- [ ] Clear marking of advertising
- [ ] Influencer marketing disclosed

---

## 10. Domain & Technical

### Domain Registration
- [ ] .de domain considered
- [ ] WHOIS data accurate
- [ ] Admin-C with German address (recommended)

### Hosting
- [ ] EU hosting preferred
- [ ] German hosting for sensitive industries
- [ ] Backup location documented

---

## Checklist Summary

| Category | Items | Complete |
|----------|-------|----------|
| Impressum | 12 | [ ] |
| Datenschutz | 15 | [ ] |
| Cookie Consent | 10 | [ ] |
| B2C Requirements | 8 | [ ] |
| B2B Requirements | 4 | [ ] |
| Payments | 8 | [ ] |
| Technical | 5 | [ ] |
| Tax | 5 | [ ] |
| Marketing | 6 | [ ] |
| Domain | 4 | [ ] |
| **Total** | **77** | [ ] |

---

## Resources

### Official Sources
- DSGVO (German GDPR): https://dsgvo-gesetz.de/
- TMG: https://www.gesetze-im-internet.de/tmg/
- TTDSG: https://www.gesetze-im-internet.de/ttdsg/
- BGB: https://www.gesetze-im-internet.de/bgb/
- UStG: https://www.gesetze-im-internet.de/ustg_1980/

### Supervisory Authorities
- BfDI (Federal): https://www.bfdi.bund.de/
- State authorities: Landesdatenschutzbeauftragte

### Archon RAG Search
```bash
# For German compliance
rag_search_knowledge_base(query="German GDPR Impressum", source_id="e2c23ac5-8649-4a4f-a492-f4549c50ab6d")

# For German payments
rag_search_knowledge_base(query="SEPA Klarna Germany", source_id="31cff735-02b7-437b-9979-6edbcd8d730c")
```

---

## Legal Disclaimer

This checklist is for informational purposes only and does not constitute legal advice. Consult with a German lawyer (Rechtsanwalt) for your specific situation.

---

*Checklist Version: 1.0*
