[spike_story_template (1).md](https://github.com/user-attachments/files/25392991/spike_story_template.1.md)
- [Spike Story Template](#spike-story-template)
  - [Offline Dataset Schemas + JSON Loader + Validation](#offline-dataset-schemas--json-loader--validation)
  - [Location Permission + Fallback Strategy (Nearest Features)](#location-permission--fallback-strategy-nearest-features)
  - [Google Maps Deep Links Reliability (No Embedded Map)](#google-maps-deep-links-reliability-no-embedded-map)
  - [Council + TSY Deep Link Verification (Top Links)](#council--tsy-deep-link-verification-top-links)
  - [Accessibility Baseline Checklist (Flutter)](#accessibility-baseline-checklist-flutter)
  - [iOS Smoke Test Mid Sprint (Confidence Check)](#ios-smoke-test-mid-sprint-confidence-check)

# Spike Story Template

A spike is a **time-boxed research task** used to reduce uncertainty or risk.
It focuses on learning, not delivering production features.

---

## Offline Dataset Schemas + JSON Loader + Validation

**Background / Context** 

We rely on offline datasets (POIs, stops, car parks, EV chargers, council services). If schemas differ or data is messy (missing coordinates/categories), “nearest” and filtering will break and the demo will look unreliable. 

**Question to Answer** 

Can we define one consistent JSON schema per dataset and load/validate it in Flutter without crashes? 

**Time-Box** 

- **Maximum time allowed:** 3 hours 

**Tasks / Investigation** 

- Define schemas for pois.json, stops.json, car_parks.json, ev_chargers.json, council_services.json 
- Implement a shared JSON loader (assets: models) with error handling 
- Add basic validation rules (required fields, coordinates range, category enum) 
- Create 20–50 clean sample entries per dataset 

**Expected Outcome** 

At the end of the spike, we expect: 

- A proof of concept (may be throw away) 
- A clear recommendation 
- Identification of blockers or risks 
- Comparison of options 

**Findings / Notes** 

**Recommendation / Next Steps** 

Based on this spike, we recommend: 

- Use a shared DataRepository pattern + strict model parsing 
- Keep v1 datasets small/curated, expand after demo 

**Owner** 

- **Responsible team member:** Zahra (with Alex + Amaani input)

## Location Permission + Fallback Strategy (Nearest Features)

**Background / Context** 

Nearest-stop/nearest-POI/nearest-parking is a MUST. On emulators or devices, location permission can be denied or unavailable. If nearest features crash or show nothing, the app feels broken. 

**Question to Answer** 

How do we implement “nearest” reliably when location is denied/unavailable, and what fallback UX should we show? 

**Time-Box** 

- **Maximum time allowed:** 2 hours 

**Tasks / Investigation** 

- Test geolocator/location plugin on Android emulator and one real device if possible 
- Implement logic: if permission denied: use fallback coords (Sheffield city centre) 
- Add UX message: “Turn on location to improve nearest results” 
- Verify distance sorting works with fallback coords 

**Expected Outcome** 

At the end of the spike, we expect: 

- A proof of concept (may be throw away) 
- A clear recommendation 
- Identification of blockers or risks 
- Comparison of options 

**Findings / Notes** 

**Recommendation / Next Steps** 

Based on this spike, we recommend: 

- Default fallback coordinates and never block browsing 
- Add a small banner message when using fallback mode 

**Owner** 

- **Responsible team member:** Amaani (support Alex) 

## Google Maps Deep Links Reliability (No Embedded Map)

**Background / Context** 

We are not embedding Google Maps. The main navigation experience depends on “Open in Google Maps”. If links fail or behave differently across devices, the demo breaks. 

**Question to Answer** 

Which link format is most reliable for opening directions/viewing a pin across Android/iOS? 

**Time-Box** 

- **Maximum time allowed:** 2 hours 

**Tasks / Investigation** 

- Test options: 
- [https://www.google.com/maps/search/?api=1&query=lat,lng](https://www.google.com/maps/search/?api=1&query=lat,lng) 
- [https://www.google.com/maps/dir/?api=1&destination=lat,lng](https://www.google.com/maps/dir/?api=1&destination=lat,lng) 
- geo:lat,lng?q=label (Android) 
- Confirm fallback: if Google Maps app not installed → open browser map 
- Document the chosen standard in LinkService 

**Expected Outcome** 

At the end of the spike, we expect: 

- A proof-of-concept (may be throw-away) 
- A clear recommendation 
- Identification of blockers or risks 
- Comparison of options 

**Findings / Notes** 

**Recommendation / Next Steps** 

Based on this spike, we recommend: 

- Use Google “https” links for cross-platform reliability 
- Keep all link building in a single LinkService 

**Owner** 

- **Responsible team member:** Alex (support Shahnaz) 

## Council + TSY Deep Link Verification (Top Links)

**Background / Context** 

Council services and transport are MUST, but we’re using deep links. If URLs are wrong/outdated, users hit dead pages and the demo looks unprofessional. 

**Question to Answer** 

Which council/TSY links should we use for the “Top 10” actions, and do they open correctly? 

**Time-Box** 

- **Maximum time allowed:** 2 hours 

**Tasks / Investigation** 

- Pick Top 10 council actions (waste, report issue, housing, council tax, benefits, etc.) 
- Verify each link opens correctly on mobile browser (Android) and record any redirects 
- Identify TSY links to journey planner / stop info pages (or a consistent entry link) 
- Add verified links into council_services.json and transport link builder 

**Expected Outcome** 

At the end of the spike, we expect: 

- A proof of concept (may be throw away) 
- A clear recommendation 
- Identification of blockers or risks 
- Comparison of options 

**Findings / Notes** 

**Recommendation / Next Steps** 

Based on this spike, we recommend: 

- Store URLs centrally and keep them curated 
- Add a fallback “Search on council site” link if a specific page changes 

**Owner** 

- **Responsible team member:** Joy (support Zahra) 

## Accessibility Baseline Checklist (Flutter)

**Background / Context** 

Accessibility is a MUST from the client. If we leave it until the end, we risk failing key requirements (scalable text, contrast, screen reader support). 

**Question to Answer** 

What is the minimum set of Flutter changes needed to meet the Sprint 1 accessibility baseline across all screens? 

**Time-Box** 

- **Maximum time allowed:** 2 hours 

**Tasks / Investigation** 

- Define “Accessibility DoD” checklist for all Trello cards 
- Confirm approach for scalable text (Theme/TextScaleFactor) and persistence 
- Confirm approach for high contrast theme toggle 
- Identify where semantics labels are required (nav, buttons, list items) 
- Add 2-language i18n setup plan (English + 1) 

**Expected Outcome** 

At the end of the spike, we expect: 

- A proof of concept (may be throw-away) 
- A clear recommendation 
- Identification of blockers or risks 
- Comparison of options 

**Findings / Notes** 

**Recommendation / Next Steps** 

Based on this spike, we recommend: 

- Build Settings toggles early and apply globally 
- Add semantics as each screen is built (not after) 

**Owner** 

- **Responsible team member:** Shahnaz (support Joy) 

## iOS Smoke Test Mid Sprint (Confidence Check)

**Background / Context** 

The app must be available on iOS and Android. Even if you mainly demo Android, iOS blockers discovered late can be painful. 

**Question to Answer** 

Can the app compile and run on iOS simulator with current plugins (url_launcher, location, shared_preferences)? 

**Time-Box** 

- **Maximum time allowed:** 1.5 hours 

**Tasks / Investigation** 

- Run iOS build on Xcode simulator 
- Identify plugin config issues (Info.plist permissions, etc.) 
- Record fixes needed + add tasks if required 

**Expected Outcome** 

At the end of the spike, we expect: 

- A proof of concept (may be throw away) 
- A clear recommendation 
- Identification of blockers or risks 
- Comparison of options 

**Findings / Notes** 

**Recommendation / Next Steps** 

Based on this spike, we recommend: 

- Fix any plist permission strings early 
- If iOS is blocked, document and proceed with Android demo 

**Owner** 

- **Responsible team member:** Zahra

> A spike is successful if it reduces uncertainty — not if it produces perfect code.
