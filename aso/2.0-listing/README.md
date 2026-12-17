# Dues 2.0 listing text, claims checked against the 2.0 code

**Status:** draft for the owner's approval. Nothing here has been pasted into App Store Connect.
**Checked:** 2026-12-17, against `pwndhull/Easy-bills-ios` `main` @ `79ae3ae` (the code that ships as 2.0.0).
**Starting point:** the 12 localized listings in that repo's `fastlane/metadata/<locale>/`, which match what App Store Connect accepted for 2.0.0 (commit `4fb412f`).

Each folder holds the six fields for one localization: `name`, `subtitle`, `keywords`, `promotional_text`, `description`, `release_notes`. Only the lines below changed; every other line was checked and kept.

## What changed, and why

| # | Line (all 12 locales unless noted) | Before | After | Evidence |
|---|---|---|---|---|
| 1 | Voice entry | "Dues fills in the name, amount, date and category" | English: fills in the amount, due date and category, and you check before saving. en-CA: amount and due date ("hydro" isn't a category keyword). Other 8 languages: fills in the amount; you check name, date and category | `ServicesVoiceParseService.swift`: `VoiceProxyURL` is empty in `bill-reminder-Info.plist`, so the on-device `localParse` always runs. It reads dates ("next Friday", month names), recurrence and categories from English words only. In other languages only the amount (digits) is reliable; the name becomes the transcript minus numbers |
| 2 | Voice example, ar-SA | "120 ريالًا" | "الكهرباء 120" | The Saudi riyal is not one of the 20 currencies (`ServicesPreferencesService.swift`). es-ES example now uses euros, es-MX pesos |
| 3 | Family Plan | "share bills with your household" | adds "(separate subscription)" and "up to 5 (other) people" | Family Plan is its own subscription (`family.monthly`, `family.annual`; `ServicesHouseholdService.swift`), not part of Dues Premium. `Household.maxMembers = 5`, plus the owner |
| 4 | Control Center | "from the widget, Control Center or Siri" | Control Center marked "iOS 18 and later" | `EasyBillsWidgetBundle.swift`: controls are behind `#available(iOS 18.0, *)`; the app supports iOS 17 |
| 5 | fr-FR subtitle | "Échéances, alertes et budget" | "Échéances, alertes et dépenses" (30 chars) | `ServicesBudgetService.swift` exists but no screen uses it, so there is no budget feature |

All fields stay within Apple's limits (name 30, subtitle 30, promo 170, description 4,000 characters; keywords unchanged from what App Store Connect accepted).

## Checked and kept (supported by the 2.0 code)
Reminders with days-before (0–30) and time · upcoming/overdue/paid views · one-tap paid · weekly, fortnightly, monthly, yearly, with the next cycle created on pay · split bills · Family Plan real-time sharing · Home Screen (small/medium/large) and Lock Screen widgets with quick add · Siri App Shortcuts · 9 categories as listed · 20 currencies as listed · 7 app languages · search, filter, sort, archive · income tracking · dark mode · Premium: unlimited bills (free 5 active + 5 archived), insights, CSV/JSON/PDF export, on-device AI assistant (FoundationModels) · no ad SDK, no bank login · Settings → Contact Support · privacy and terms URLs (`kisha1206.github.io/Dues-app/…`, both load, titled "· Dues", effective 30 Sep 2026, and match the links inside the app) · release notes (comma amounts via `AmountInput.parse`, income edit/delete menu, cloud-save alerts, Tell a Friend).

## Needs the owner
- **Free trial:** "with a free trial for new subscribers" rests on the app repo's `docs/STATUS.md` (9 Oct 2026: 1-week trial on both plans, 175 countries). Not visible from code; confirm it's still set in App Store Connect.
- **"We never sell your data" / "Every message is read":** your promises. The privacy policy says the same about data sales.
- **Voice in other languages:** the stronger claim can come back if the parser learns dates and categories in each language (or the voice proxy is turned on). That is an app change.
- **Saudi riyal / UAE dirham:** not in the currency list, which weakens the ar-SA listing. Adding them is an app change.
- **Keywords with "budget"** (en-*, de, es, pt-BR, ar, hi) were kept; they're search terms, not visible claims, but there is no budgeting screen.
- **Privacy label:** the live label declares coarse location; the privacy policy doesn't mention location. Firebase Analytics can infer coarse location from IP, so the label may be right and the policy may need a line.
