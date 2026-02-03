# German Legal Requirements for SaaS

## Overview

SaaS providers targeting German users must comply with Impressum, AGB (Terms), Datenschutz (Privacy), Widerrufsrecht (Cancellation), and EU regulations including GDPR, DSA, and Data Act.

## Impressum (Legal Notice)

### Requirements (§ 5 TMG)

Every commercial website must display:

```
Impressum

Firmenname GmbH
Musterstraße 123
12345 Berlin
Deutschland

Vertreten durch: Max Mustermann (Geschäftsführer)

Kontakt:
Telefon: +49 30 12345678
E-Mail: kontakt@firma.de

Registereintrag:
Handelsregister: Amtsgericht Berlin-Charlottenburg
Registernummer: HRB 123456

Umsatzsteuer-ID:
USt-IdNr. gemäß § 27a UStG: DE123456789

Verantwortlich für den Inhalt nach § 55 Abs. 2 RStV:
Max Mustermann
Musterstraße 123
12345 Berlin
```

### Implementation

```typescript
// app/impressum/page.tsx
export default function ImpressumPage() {
  return (
    <div className="max-w-3xl mx-auto py-12 px-4">
      <h1 className="text-3xl font-bold mb-8">Impressum</h1>

      <section className="mb-6">
        <h2 className="text-xl font-semibold mb-2">Angaben gemäß § 5 TMG</h2>
        <p>
          {company.name}<br />
          {company.street}<br />
          {company.postalCode} {company.city}<br />
          Deutschland
        </p>
      </section>

      <section className="mb-6">
        <h2 className="text-xl font-semibold mb-2">Vertreten durch</h2>
        <p>{company.ceo} (Geschäftsführer)</p>
      </section>

      <section className="mb-6">
        <h2 className="text-xl font-semibold mb-2">Kontakt</h2>
        <p>
          Telefon: {company.phone}<br />
          E-Mail: {company.email}
        </p>
      </section>

      <section className="mb-6">
        <h2 className="text-xl font-semibold mb-2">Registereintrag</h2>
        <p>
          Handelsregister: {company.court}<br />
          Registernummer: {company.registerNumber}
        </p>
      </section>

      <section className="mb-6">
        <h2 className="text-xl font-semibold mb-2">Umsatzsteuer-ID</h2>
        <p>
          USt-IdNr. gemäß § 27a UStG: {company.vatId}
        </p>
      </section>
    </div>
  );
}
```

## AGB (Terms and Conditions)

### Required Sections

1. **Geltungsbereich** (Scope)
2. **Vertragsschluss** (Contract Formation)
3. **Leistungsbeschreibung** (Service Description)
4. **Preise und Zahlung** (Prices and Payment)
5. **Laufzeit und Kündigung** (Term and Termination)
6. **Datenschutz** (Data Protection)
7. **Haftung** (Liability)
8. **Schlussbestimmungen** (Final Provisions)

### SaaS-Specific Clauses

```markdown
## 5. Verfügbarkeit und Support

5.1 Der Anbieter gewährleistet eine Verfügbarkeit der SaaS-Lösung
von 99,5% im Jahresmittel.

5.2 Geplante Wartungsarbeiten werden mindestens 48 Stunden im
Voraus angekündigt.

5.3 Support ist per E-Mail von Mo-Fr 9-17 Uhr (MEZ) verfügbar.

## 6. Datensicherheit

6.1 Der Anbieter führt regelmäßige Backups durch und speichert
diese verschlüsselt auf Servern in der EU.

6.2 Bei Vertragsende hat der Kunde das Recht auf Datenexport
gemäß Art. 20 DSGVO.

## 7. Data Act Compliance (ab Sep 2025)

7.1 Kündigungsfristen betragen maximal 2 Monate.

7.2 Der Kunde kann seine Daten jederzeit in einem gängigen
Format exportieren.

7.3 Es bestehen keine Lock-in-Klauseln.
```

## Datenschutzerklärung (Privacy Policy)

### Required Content (GDPR Art. 13/14)

```markdown
# Datenschutzerklärung

## 1. Verantwortlicher

Firmenname GmbH
[Kontaktdaten wie im Impressum]

Datenschutzbeauftragter: datenschutz@firma.de

## 2. Erhobene Daten

Wir verarbeiten folgende personenbezogene Daten:
- Bestandsdaten (Name, E-Mail, Adresse)
- Nutzungsdaten (besuchte Seiten, Zeitstempel)
- Zahlungsdaten (bei Käufen)

## 3. Rechtsgrundlagen

- Art. 6 Abs. 1 lit. a DSGVO (Einwilligung)
- Art. 6 Abs. 1 lit. b DSGVO (Vertragserfüllung)
- Art. 6 Abs. 1 lit. f DSGVO (Berechtigtes Interesse)

## 4. Empfänger der Daten

- Hosting: [Anbieter], Server in der EU
- Zahlungsabwicklung: Stripe (EU)
- E-Mail: [Anbieter]

## 5. Speicherdauer

- Vertragsdaten: Dauer des Vertrags + 10 Jahre (HGB)
- Analysedaten: 26 Monate
- Logdaten: 90 Tage

## 6. Ihre Rechte

- Auskunft (Art. 15 DSGVO)
- Berichtigung (Art. 16 DSGVO)
- Löschung (Art. 17 DSGVO)
- Einschränkung (Art. 18 DSGVO)
- Datenübertragbarkeit (Art. 20 DSGVO)
- Widerspruch (Art. 21 DSGVO)
- Beschwerde bei der Aufsichtsbehörde

## 7. Cookies

[Cookie-Banner mit Opt-in erforderlich]
```

### Cookie Consent Implementation

```typescript
// components/CookieConsent.tsx
'use client';

import { useState, useEffect } from 'react';

interface ConsentPreferences {
  necessary: boolean;
  functional: boolean;
  analytics: boolean;
  marketing: boolean;
}

export function CookieConsent() {
  const [showBanner, setShowBanner] = useState(false);
  const [preferences, setPreferences] = useState<ConsentPreferences>({
    necessary: true,
    functional: false,
    analytics: false,
    marketing: false,
  });

  useEffect(() => {
    const consent = localStorage.getItem('cookie_consent');
    if (!consent) setShowBanner(true);
  }, []);

  const saveConsent = (prefs: ConsentPreferences) => {
    localStorage.setItem('cookie_consent', JSON.stringify({
      preferences: prefs,
      timestamp: new Date().toISOString(),
      version: '1.0',
    }));

    // Send to server for audit
    fetch('/api/consent', {
      method: 'POST',
      body: JSON.stringify(prefs),
    });

    setShowBanner(false);
  };

  if (!showBanner) return null;

  return (
    <div className="fixed bottom-0 left-0 right-0 bg-white border-t shadow-lg p-6 z-50">
      <h3 className="text-lg font-semibold mb-2">Cookie-Einstellungen</h3>
      <p className="text-sm text-gray-600 mb-4">
        Wir verwenden Cookies, um Ihre Erfahrung zu verbessern.
      </p>

      <div className="space-y-2 mb-4">
        <label className="flex items-center">
          <input type="checkbox" checked disabled className="mr-2" />
          Notwendig (erforderlich)
        </label>
        <label className="flex items-center">
          <input
            type="checkbox"
            checked={preferences.functional}
            onChange={(e) => setPreferences({ ...preferences, functional: e.target.checked })}
            className="mr-2"
          />
          Funktional
        </label>
        <label className="flex items-center">
          <input
            type="checkbox"
            checked={preferences.analytics}
            onChange={(e) => setPreferences({ ...preferences, analytics: e.target.checked })}
            className="mr-2"
          />
          Analyse
        </label>
        <label className="flex items-center">
          <input
            type="checkbox"
            checked={preferences.marketing}
            onChange={(e) => setPreferences({ ...preferences, marketing: e.target.checked })}
            className="mr-2"
          />
          Marketing
        </label>
      </div>

      <div className="flex gap-4">
        <button
          onClick={() => saveConsent({ necessary: true, functional: false, analytics: false, marketing: false })}
          className="px-6 py-2 border rounded"
        >
          Nur Notwendige
        </button>
        <button
          onClick={() => saveConsent(preferences)}
          className="px-6 py-2 border rounded"
        >
          Auswahl speichern
        </button>
        <button
          onClick={() => saveConsent({ necessary: true, functional: true, analytics: true, marketing: true })}
          className="px-6 py-2 bg-blue-600 text-white rounded"
        >
          Alle akzeptieren
        </button>
      </div>
    </div>
  );
}
```

## Widerrufsrecht (Right of Withdrawal)

### B2C Requirement (14 Days)

```markdown
# Widerrufsbelehrung

## Widerrufsrecht

Sie haben das Recht, binnen vierzehn Tagen ohne Angabe von Gründen
diesen Vertrag zu widerrufen.

Die Widerrufsfrist beträgt vierzehn Tage ab dem Tag des Vertragsschlusses.

Um Ihr Widerrufsrecht auszuüben, müssen Sie uns

Firmenname GmbH
Musterstraße 123
12345 Berlin
E-Mail: widerruf@firma.de

mittels einer eindeutigen Erklärung (z.B. E-Mail) über Ihren Entschluss,
diesen Vertrag zu widerrufen, informieren.

## Folgen des Widerrufs

Wenn Sie diesen Vertrag widerrufen, haben wir Ihnen alle Zahlungen,
die wir von Ihnen erhalten haben, unverzüglich und spätestens binnen
vierzehn Tagen ab dem Tag zurückzuzahlen, an dem die Mitteilung über
Ihren Widerruf dieses Vertrags bei uns eingegangen ist.

## Muster-Widerrufsformular

(Wenn Sie den Vertrag widerrufen wollen, füllen Sie bitte dieses
Formular aus und senden Sie es zurück.)

An: Firmenname GmbH, [Adresse], [E-Mail]

Hiermit widerrufe(n) ich/wir (*) den von mir/uns (*) abgeschlossenen
Vertrag über die Erbringung der folgenden Dienstleistung:

- Bestellt am: __________
- Name des/der Verbraucher(s): __________
- Anschrift: __________
- Datum: __________
- Unterschrift (nur bei Papierform): __________

(*) Unzutreffendes streichen
```

### Opt-in for Immediate Access

```typescript
// components/CheckoutForm.tsx
function CheckoutForm() {
  const [agreedToWaiver, setAgreedToWaiver] = useState(false);

  return (
    <form>
      {/* Payment fields... */}

      <label className="flex items-start gap-2 mb-4">
        <input
          type="checkbox"
          checked={agreedToWaiver}
          onChange={(e) => setAgreedToWaiver(e.target.checked)}
          required
        />
        <span className="text-sm">
          Ich stimme zu, dass die Dienstleistung sofort beginnt, und
          nehme zur Kenntnis, dass ich mein Widerrufsrecht bei
          vollständiger Vertragserfüllung verliere.
        </span>
      </label>

      <button type="submit" disabled={!agreedToWaiver}>
        Kostenpflichtig bestellen
      </button>
    </form>
  );
}
```

## Digital Services Act (DSA)

### Requirements for Hosting Services

```typescript
// Report illegal content mechanism
// app/report/page.tsx

export default function ReportPage() {
  return (
    <form action={submitReport}>
      <h1>Illegale Inhalte melden</h1>

      <label>
        Art des Inhalts:
        <select name="contentType" required>
          <option value="hate_speech">Hassrede</option>
          <option value="illegal_products">Illegale Produkte</option>
          <option value="copyright">Urheberrechtsverletzung</option>
          <option value="other">Sonstiges</option>
        </select>
      </label>

      <label>
        URL des gemeldeten Inhalts:
        <input type="url" name="contentUrl" required />
      </label>

      <label>
        Beschreibung:
        <textarea name="description" required />
      </label>

      <button type="submit">Meldung absenden</button>
    </form>
  );
}
```

## Key Compliance Checklist

### Legal Pages
- [ ] Impressum (accessible from every page)
- [ ] Datenschutzerklärung (Privacy Policy)
- [ ] AGB (Terms and Conditions)
- [ ] Widerrufsbelehrung (for B2C)
- [ ] Cookie-Banner with granular consent

### Technical Implementation
- [ ] Cookie consent with opt-in
- [ ] Data export functionality (GDPR Art. 20)
- [ ] Account deletion capability (GDPR Art. 17)
- [ ] Consent audit logging
- [ ] Secure data storage (EU servers)

### Data Act (Sep 2025)
- [ ] Max 2-month notice period
- [ ] No lock-in clauses
- [ ] Data portability support
- [ ] Interoperability documentation

### DSA Compliance
- [ ] Illegal content reporting mechanism
- [ ] Transparency in content moderation
- [ ] Contact for authorities

## Generators and Resources

### Impressum Generators
- [eRecht24 Impressum Generator](https://www.e-recht24.de/impressum-generator.html)
- [IT-Recht Kanzlei](https://www.it-recht-kanzlei.de)

### Datenschutz Generators
- [Datenschutz-Generator.de](https://datenschutz-generator.de)
- [Trusted Shops](https://www.trustedshops.de)

### Legal Consultation
Always consult a German lawyer for final review, especially for:
- SaaS-specific terms
- B2B vs B2C distinction
- Industry-specific regulations

## Resources

- [YPOG DSA Guide](https://www.ypog.law/en/insight/digital-services-act)
- [Data Act Overview](https://www.gerrishlegal.com/blog/the-data-act-explained)
- [GDPR Text](https://dsgvo-gesetz.de/)
- [TMG Text](https://www.gesetze-im-internet.de/tmg/)
