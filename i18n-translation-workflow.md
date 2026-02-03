# Translation Workflow Management at Scale

## How Major Companies Handle Localization

### Key Insights

1. **Cultural Adaptation > Direct Translation**
   - Airbnb changed brand name and payment methods per region
   - Spotify builds localized playlists, not just translated interfaces
   - Focus on user experience in cultural context

2. **Technology-Driven QA**
   - Spotify uses GPT Driver for multilingual UI validation across 38 locales
   - Automated testing catches layout issues from text expansion

3. **Scale Indicators**
   - Duolingo: 30+ languages
   - Airbnb: 190+ countries
   - Spotify: Region-specific personalized content

## Translation Management Systems (TMS)

### Comparison

| Tool | Best For | Key Features | Pricing |
|------|----------|--------------|---------|
| **Lokalise** | Developer teams | Git integration, CLI, OTA updates | From $120/mo |
| **Crowdin** | Open source, community | GitHub sync, in-context editor | Free tier available |
| **Phrase** | Enterprise | TMS + Translation, AI | Custom pricing |
| **Smartling** | Large scale | Neural MT, 20+ integrations | Enterprise |
| **Locize** | i18next users | Native i18next, CDN delivery | From $9/mo |

### Feature Matrix

| Feature | Lokalise | Crowdin | Phrase | Locize |
|---------|----------|---------|--------|--------|
| GitHub Sync | ✅ | ✅ | ✅ | ✅ |
| In-Context Editor | ✅ | ✅ | ✅ | ✅ |
| Machine Translation | ✅ | ✅ | ✅ | ✅ |
| Translation Memory | ✅ | ✅ | ✅ | ✅ |
| Branching | ✅ | ✅ | ✅ | ❌ |
| OTA Updates | ✅ | ❌ | ✅ | ✅ |
| CLI Tool | ✅ | ✅ | ✅ | ✅ |

## CI/CD Integration Workflow

### GitHub Actions Example

```yaml
name: Localization Sync

on:
  push:
    branches: [main]
    paths:
      - 'src/locales/**'

jobs:
  sync-translations:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Push to Lokalise
        uses: lokalise/github-action-lokalise-push@v1
        with:
          api_token: ${{ secrets.LOKALISE_API_TOKEN }}
          project_id: ${{ secrets.LOKALISE_PROJECT_ID }}
          file_pattern: 'src/locales/%LANG_ISO%/*.json'

  pull-translations:
    runs-on: ubuntu-latest
    if: github.event_name == 'schedule'
    steps:
      - uses: actions/checkout@v4

      - name: Pull from Lokalise
        uses: lokalise/github-action-lokalise-pull@v1
        with:
          api_token: ${{ secrets.LOKALISE_API_TOKEN }}
          project_id: ${{ secrets.LOKALISE_PROJECT_ID }}
          file_format: json
          output_dir: src/locales

      - name: Create PR
        uses: peter-evans/create-pull-request@v5
        with:
          title: 'chore: update translations'
          branch: translations-update
```

### Locize + i18next OTA Updates

```typescript
import i18n from "i18next";
import Backend from "i18next-locize-backend";

i18n.use(Backend).init({
  backend: {
    projectId: "your-project-id",
    apiKey: "your-api-key", // only for dev
    referenceLng: "en",
    version: "production",
  },
  saveMissing: process.env.NODE_ENV === "development",
});
```

## Continuous Localization Workflow

```
1. Developer adds new string
   ↓
2. CI pushes to TMS (on merge to main)
   ↓
3. Translators notified of new content
   ↓
4. Translation completed in TMS
   ↓
5. Automated PR created with translations
   ↓
6. Review & merge
   ↓
7. Deploy to production

Alternative (OTA):
5. Translations pushed to CDN
   ↓
6. App fetches new translations automatically
```

## Translation Memory & Glossaries

### Translation Memory
- Stores previously translated segments
- Suggests matches for similar text
- Reduces cost (100% match = no charge)
- Maintains consistency across projects

### Glossary Best Practices
- Define key terms early
- Include context and usage notes
- Mark terms that should NOT be translated
- Update glossary during onboarding

### Example Glossary Entry

```json
{
  "term": "Dashboard",
  "definition": "Main overview screen showing key metrics",
  "translation_de": "Dashboard",
  "note": "Keep as 'Dashboard' in German - commonly used anglicism",
  "context": "Navigation item and page title"
}
```

## Context for Translators

### Screenshot Integration
- Capture UI screenshots automatically
- Link to translation keys
- Show text in actual context

### Key Naming Convention

```json
// Good: descriptive keys
{
  "auth.login.button.submit": "Log In",
  "auth.login.error.invalid_credentials": "Invalid email or password",
  "dashboard.stats.total_users": "Total Users"
}

// Bad: non-descriptive
{
  "btn1": "Log In",
  "err1": "Invalid email or password",
  "label1": "Total Users"
}
```

### Developer Comments

```json
{
  "items_count": {
    "value": "{{count}} item",
    "_comment": "Pluralization - count is always a number"
  }
}
```

## Quality Assurance

### Automated Checks
- Missing translations
- Placeholder mismatch ({{name}} in source but not target)
- Character length violations
- Terminology consistency

### Manual Review
- Native speaker review
- In-context preview
- Functional testing in target locale

### Localization Testing Checklist
- [ ] All strings translated
- [ ] Dates/numbers formatted correctly
- [ ] Currency displays properly
- [ ] UI doesn't break with longer text
- [ ] RTL layout works (if applicable)
- [ ] Images/icons culturally appropriate
- [ ] Links point to localized content
