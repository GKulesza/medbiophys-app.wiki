# Known Issues

[[Home]] · [[Release-Notes]] · [[Frequently-Asked-Questions]] · [[Support]]

Documented limitations in **MedBioPhys 1.0.0 (build 59)**.

---

## Store availability

| Item | Notes |
|------|-------|
| App Store listing | Coming soon — see [[Home]] |
| Google Play listing | Coming soon — see [[Home]] |
| In-app privacy link | Appears when a published policy URL is included in the release build; wiki copy at [[Privacy-Policy]] |

---

## Calendar and programmes

| Issue | Notes |
|-------|-------|
| Incomplete schedule coverage | Strongest coverage for **English Division** and related tracks; other programmes may show an empty calendar |
| Official programme names | Labels such as `LEKARSKI (STACJONARNE)` and `ENGLISH DIVISION` are official UMB names, not fully localized |
| Programme catalog | Programme list is bundled with the app, not updated via content sync |

---

## Localization

| Issue | Notes |
|-------|-------|
| Rules tab (ES / EO / ISV) | Some document-type labels may appear in English |
| Resource titles | Some book and link names remain English in non-English locales |
| Niche programme regulations | Body text may be Polish where translation is not yet available |
| Feedback email template | Mailto subject and body are English |
| Map buttons | "Google Maps" and "Apple Maps" are brand names |
| Contact (Glagolitic) | Some proper nouns or alt text may remain in Latin script |

English and Polish are the most complete for Home, About, Contact, Practice, and LearnMap.

---

## Current limitations

| Item | Status |
|------|--------|
| User accounts / login | Not planned for the current app generation |
| Cloud sync of LearnMap or notes | Device-local only |
| Study Companion / Learning Path | Not implemented; see [[Roadmap]] |
| First-run onboarding tour | Not implemented |
| In-app open-source licenses page | Not implemented; see [[Open-Source-Licenses]] |
| Crash reporting service | Not integrated |
| Beta PIN / access control | Not implemented |

---

## Content and sync

| Issue | Notes |
|-------|-------|
| LearnMap not in sync manifest | LearnMap updates require a new app version |
| News by language | Polish news appears only when the app language is Polish |
| HTTPS images in markdown | External image URLs show a placeholder by design |
| Missing manifest update | Editing GitHub without updating `manifest.json` does not reach users — see [[For-Lecturers]] |

---

## Platform behavior

| Issue | Notes |
|-------|-------|
| Mailto without mail client | Feedback may appear to do nothing if no email app is configured |
| Landscape on iPhone | Supported, but the layout is designed for portrait |
| Desktop builds | Not distributed to students |

---

## Recently resolved (version 1.0.0)

- Practice tasks available in all seven editorial locales
- LearnMap titles localized per language
- Hero taglines and practice legend for Spanish, Esperanto, and Interslavic
- Android package and iOS privacy manifest for store submission

---

## Report a new issue

Use in-app **Feedback** with steps to reproduce. See [[Support]].

---

## See also

- [[Frequently-Asked-Questions]]
- [[Release-Notes]]
- [[Roadmap]]
