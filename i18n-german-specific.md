# German Localization Requirements

## Date Format

**Standard: DD.MM.YYYY** (periods as separators)

| Format | Example | Use Case |
|--------|---------|----------|
| Short | 24.01.2026 | Forms, tables |
| Medium | 24. Jan. 2026 | UI display |
| Long | 24. Januar 2026 | Documents |
| Full | Freitag, 24. Januar 2026 | Formal documents |

```typescript
const dateFormatter = new Intl.DateTimeFormat("de-DE", {
  day: "2-digit",
  month: "2-digit",
  year: "numeric"
});
dateFormatter.format(new Date()); // "24.01.2026"
```

## Number Format

**Standard: Period for thousands, comma for decimals**

| Number | German Format | English Format |
|--------|--------------|----------------|
| 1234.56 | 1.234,56 | 1,234.56 |
| 1000000 | 1.000.000 | 1,000,000 |

```typescript
const numberFormatter = new Intl.NumberFormat("de-DE");
numberFormatter.format(1234567.89); // "1.234.567,89"
```

## Currency (Euro)

**Symbol placement: After amount with space (100 €)**

```typescript
const currencyFormatter = new Intl.NumberFormat("de-DE", {
  style: "currency",
  currency: "EUR"
});
currencyFormatter.format(99.99); // "99,99 €"
```

## Address Format

```
Recipient Name
Street Name House Number
Postal Code City
Country (for international)
```

**Example:**
```
Max Mustermann
Musterstraße 123
10115 Berlin
Deutschland
```

- Postal code: 5 digits, precedes city
- No comma between postal code and city
- Country code for international: DEU

## Phone Number Format

**Domestic:** 0 + Area Code + Number
**International:** +49 + Area Code (no leading 0) + Number

| City | Area Code | Example |
|------|-----------|---------|
| Berlin | 030 | 030 1234567 → +49 30 1234567 |
| Munich | 089 | 089 1234567 → +49 89 1234567 |
| Hamburg | 040 | 040 1234567 → +49 40 1234567 |
| Mobile | 01xx | 0151 1234567 → +49 151 1234567 |

## Formal vs Informal Address (Sie/Du)

### Use "Sie" (formal) for:
- Business communications
- Customer-facing content
- Official documents
- Unknown/older recipients
- Traditional industries (banking, law, government)

### Use "Du" (informal) for:
- Youth-oriented products
- Startup/tech culture
- Social media (sometimes)
- Internal team communication (modern companies)

### Examples

| English | Formal (Sie) | Informal (Du) |
|---------|--------------|---------------|
| "Enter your email" | "Geben Sie Ihre E-Mail ein" | "Gib deine E-Mail ein" |
| "Your account" | "Ihr Konto" | "Dein Konto" |
| "Welcome back" | "Willkommen zurück" | "Willkommen zurück" |

**Recommendation:** Default to "Sie" for B2B and general consumer apps.

## Legal Requirements

### Impressum (Mandatory)

Required for ALL commercial websites. Must include:
- Company name and legal form
- Full postal address
- Contact info (email + phone)
- Commercial register number (if registered)
- VAT ID (Umsatzsteuer-ID): DE + 9 digits
- Responsible person for content

**Placement:** Footer link labeled "Impressum", accessible from every page

**Penalty for non-compliance:** Up to €50,000

### Privacy Policy (Datenschutzerklärung)

Required under GDPR/DSGVO. Must include:
- What data is collected
- Purpose of collection
- Legal basis for processing
- Data retention periods
- User rights (access, deletion, portability)
- Contact for data protection officer

### Cookie Consent

Required before setting non-essential cookies:
- Clear accept/reject options (equal prominence)
- Granular consent by category
- No pre-checked boxes
- Easy withdrawal mechanism

## BFSG Accessibility (June 28, 2025)

Web accessibility mandatory for:
- E-commerce sites
- Banking services
- Telecommunications
- Transportation booking

**Required:** WCAG 2.1 Level AA compliance

## VAT (Umsatzsteuer)

- Standard rate: 19%
- Reduced rate: 7% (books, food, certain services)
- VAT ID format: DE123456789

## E-Invoicing (2025+)

- B2B e-invoicing mandatory from 2025
- Must use CEN-standard compliant formats
- Archive in original format

## Localization Challenges

### Compound Words
German creates long compound words:
- "Datenschutzgrundverordnung" (GDPR)
- "Geschwindigkeitsbegrenzung" (speed limit)

**UI Impact:** Allow more space for German text (30-40% expansion)

### Grammatical Cases
4 cases affect articles and adjectives:
- Nominativ: der Benutzer (the user - subject)
- Akkusativ: den Benutzer (the user - object)
- Dativ: dem Benutzer (to the user)
- Genitiv: des Benutzers (of the user)

### Grammatical Gender
3 genders affect all nouns:
- Masculine: der Tisch (the table)
- Feminine: die Lampe (the lamp)
- Neuter: das Buch (the book)

**Translator guidance needed for all nouns!**
