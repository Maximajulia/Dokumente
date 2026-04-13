# GSD — AureaVita App
**Get Your Shit Done | Stand: März 2026**

---

## Was wird gebaut

Eine mobile Health-App (iOS-first), die Blutbild-Daten analysiert, einen personalisierten **Gesundheits-Index** berechnet und daraus tägliche Ernährungs- & Rezeptempfehlungen ableitet.

**Kern-Loop:**
> Blutbild hochladen → KI analysiert Biomarker → Health-Index Score → personalisierter Ernährungsplan + Rezepte

---

## App-Struktur (28 Screens)

### Onboarding & Auth
| # | Screen | Beschreibung |
|---|---|---|
| 1 | **Splash / Welcome** | App-Start, Branding |
| 2 | **Registrierung** | E-Mail, Passwort, Apple Sign-In |
| 3 | **Login** | Wiederkehrende User |
| 4 | **Profil-Setup** | Name, Alter, Geschlecht, Ziele |
| 5 | **Allergietest** | Allergien & Unverträglichkeiten eingeben |

### Hauptnavigation (Bottom Tabs)
| # | Screen | Beschreibung |
|---|---|---|
| 6 | **Home** | Gesundheits-Index (88%), Biomarker-Signatur, Empfehlungen, Ernährungs-Ritual |
| 7 | **Analyse** | Detailiertes Blutbild, Tabs: Alle Werte / Wichtige Indikatoren / Trendbericht |
| 8 | **Plan** | Personalisierter Wochenplan basierend auf Blutbild & Zielen |
| 9 | **Rezepte** | Persönliche Rezepte mit Suche + Filter-Chips (Frühstück, Vegan etc.) |
| 10 | **Profil** | Persönliche Daten, Analyseverlauf, Einstellungen |

### Blutbild-Flow
| # | Screen | Beschreibung |
|---|---|---|
| 11 | **Blutbild Upload** | Laborbericht hochladen (PDF/Foto) oder manuell eingeben |
| 12 | **ML Analyse** | KI analysiert Blutbild, Lade-Screen + Ergebnis |
| 13 | **Biomarker Detail** | Einzelner Biomarker: Wert, Normbereich, Trend-Chart, Erklärung |

### Rezepte-Flow
| # | Screen | Beschreibung |
|---|---|---|
| 14 | **Rezept Detail** | Zutaten, Zubereitung, Nährwerte, Biomarker-Tags |

### Plan-Flow
| # | Screen | Beschreibung |
|---|---|---|
| 15 | **Plan Detail** | Tages- oder Wochenansicht, einzelne Mahlzeiten |

### Tracking-Flow
| # | Screen | Beschreibung |
|---|---|---|
| 16 | **Tracking** | Kalorien-Ring, Makros, Wasser, Aktivität |
| 17 | **Mahlzeit hinzufügen** | Rezept wählen oder manuell eingeben |

### Challenges
| # | Screen | Beschreibung |
|---|---|---|
| 18 | **Challenges** | Aktive & verfügbare Challenges (z.B. 7-Tage Eisen-Boost) |
| 19 | **Challenge Detail** | Challenge-Beschreibung, Fortschritt, Aufgaben |

### Coach
| # | Screen | Beschreibung |
|---|---|---|
| 20 | **Coach / Chat** | KI Health Coach (Claude), Kontext: Blutbild + Ziele |

### Profil-Flow
| # | Screen | Beschreibung |
|---|---|---|
| 21 | **Einstellungen** | Notifications, Datenschutz, Account |
| 22 | **Analyseverlauf** | Alle bisherigen Blutbilder im Überblick |
| 23 | **Erfolge / Fortschritt** | Erreichte Ziele, Streaks, Badges |

### Sonstige
| # | Screen | Beschreibung |
|---|---|---|
| 24 | **Notifications** | Push-Benachrichtigungen Übersicht |
| 25 | **Passwort Reset** | Passwort vergessen Flow |
| 26 | **Onboarding Step 2** | Gesundheitsziele vertiefen |
| 27 | **Onboarding Step 3** | Erste Blutbild-Erklärung / Tutorial |
| 28 | **Premium Upgrade** | Paywall / Abo-Ansicht |

---

## PHASE 1 — Fundament (Woche 1–2)

### Tech-Stack entscheiden
- [ ] Framework: **React Native (Expo)** vs. Flutter vs. Swift-only — Entscheidung treffen
- [ ] Backend: Supabase vs. Firebase (Auth + DB + Storage)
- [ ] KI/LLM: Claude API für Analyse-Texte & Coach-Funktion
- [ ] Rezept-Datenbank: Eigene vs. Spoonacular API vs. Edamam
- [ ] Design-System: Figma-Komponenten finalisieren (Farbe, Fonts, Spacing)

### Branding finalisieren
- [ ] ~~Design-Konzept wählen~~ → **Dark/Gold (AureaVita)** ✓
- [ ] App-Icon finalisieren (AureaVita Logo)
- [ ] Typografie festlegen (Inter vs. Serif für Headings?)
- [ ] Farbpalette dokumentieren (HEX-Werte aus Figma exportieren)

### Projekt-Setup
- [ ] Repo anlegen (GitHub/GitLab)
- [ ] Dev-Umgebung einrichten (Expo / RN CLI)
- [ ] Ordnerstruktur definieren (`/screens`, `/components`, `/hooks`, `/api`)
- [ ] CI/CD basic setup (EAS Build für iOS TestFlight)

---

## PHASE 2 — MVP Core (Woche 3–6)

### Auth & Onboarding
- [ ] Registrierung / Login (Email + Apple Sign-In)
- [ ] Onboarding-Flow: Name, Alter, Geschlecht, Ziele
- [ ] Erster Blutbild-Upload-Prompt

### Blutbild-Upload & Analyse
- [ ] PDF/Foto-Upload für Laborberichte
- [ ] OCR-Parsing der Blutwerte (Google Vision API oder AWS Textract)
- [ ] Manuelle Eingabe als Fallback
- [ ] Biomarker-Mapping (Normwerte je Alter/Geschlecht)
- [ ] **Health-Index Algorithmus** entwickeln (0–100% Score aus Biomarkern)
- [ ] Unterstützte Biomarker definieren:
  - Eisen (Fe), Vitamin D, Glukose (nüchtern)
  - Hämoglobin, Folsäure, Triglyzeride
  - Cholesterin (LDL/HDL), TSH (optional)

### Home Screen
- [ ] Health-Index Anzeige (Kreis-Gauge mit Score + Label)
- [ ] Personalisierter Tagesgruß ("Guten Morgen, Anna.")
- [ ] 2 kuratierte Empfehlungs-Karten (aus Biomarker-Analyse)
- [ ] "Details anzeigen" → Analyse-Screen
- [ ] Letzter Analyse-Status (Datum)

### Analyse-Screen
- [ ] Biomarker-Übersicht (Karten mit Status: optimal/niedrig/erhöht)
- [ ] Trend-Chart je Biomarker (Verlauf über Zeit)
- [ ] Detail-Ansicht je Biomarker:
  - Erklärungstext (was bedeutet dieser Wert?)
  - Ernährungs-Empfehlung
  - Rezeptvorschlag

---

## PHASE 3 — Rezepte & Empfehlungen (Woche 7–9)

### Rezept-Datenbank
- [ ] Mindest-Content: 50 Rezepte zum Launch
- [ ] Rezept-Kategorien: Energieboost, Eisenreich, Vitamin-D-Quellen, Proteinreich, Anti-Entzündung
- [ ] Rezept-Schema: Name, Bild, Kalorien, Makros, Zutaten, Zubereitung, Biomarker-Tags
- [ ] Biomarker → Rezept Mapping-Logik (wenn Fe niedrig → eisenreiche Rezepte priorisieren)

### Empfehlungs-Engine
- [ ] Regel-basierte Empfehlungen (v1, kein ML nötig):
  - Niedriger Vitamin-D → Lachs, Eier, angereicherte Produkte
  - Niedriges Eisen → Spinat, Linsen, rotes Fleisch
  - Hohe Triglyzeride → Omega-3-reiche Lebensmittel
- [ ] Tagesplan generieren: Frühstück + Mittagessen + Abendessen basierend auf Profil
- [ ] KI-generierte Erklärungstexte (Claude API) für Empfehlungen

### Tracking-Screen
- [ ] Kalorien-Tracker (Ring-Anzeige: verbraucht / Ziel)
- [ ] Makro-Tracking (Kohlenhydrate, Protein, Fett — Progress-Bars)
- [ ] Wasser-Tracker (Gläser-Icons)
- [ ] Aktivität (Schritte, verbrannte Kalorien — HealthKit-Integration iOS)
- [ ] Mahlzeiten-Tagebuch (Frühstück / Mittagessen / Abendessen / Snacks)
- [ ] Mahlzeit hinzufügen: Rezept wählen oder manuell eingeben

---

## PHASE 4 — Coach & Polish (Woche 10–12)

### AI Health Coach (TigerSense / AureaVita Coach)
- [ ] Chat-Interface (Nachrichten-UI)
- [ ] Claude API Integration mit Kontext:
  - Aktueller Health-Index
  - Biomarker-Werte
  - Ernährungs-Ziele
- [ ] System-Prompt entwickeln (medizinisch korrekt, motivierend, kein Arzt-Ersatz-Disclaimer)
- [ ] Sprache: Deutsch primary, Englisch optional

### Profil-Screen
- [ ] Persönliche Daten (Name, Alter, Gewicht, Größe)
- [ ] Analyseverlauf (alle bisherigen Blutbilder)
- [ ] Ziele setzen (Gewichtsverlust, Energie, Immunsystem, etc.)
- [ ] Benachrichtigungs-Einstellungen
- [ ] Premium-Upgrade CTA (wenn Freemium-Modell)

### Premium Analysis Screen
- [ ] "Your Premium Analysis" Screen mit Tabs: Auswertung / Blutbild / Upload
- [ ] Vitalsystem Score + personalisierte Protokolle
- [ ] Detailed Blood Analysis mit Trend-Charts

---

## PHASE 5 — Launch-Vorbereitung (Woche 13–14)

### App Store
- [ ] Apple Developer Account (99$/Jahr)
- [ ] App Store Screenshots erstellen (alle Phone-Größen)
- [ ] App Store Beschreibung (DE + EN)
- [ ] Privacy Policy + Terms of Service
- [ ] Datenschutz-Konzept (Gesundheitsdaten = sensibel! DSGVO)
- [ ] TestFlight Beta mit 10–20 Testnutzern
- [ ] App Review Submission

### Marketing & Monetarisierung
- [ ] Business Model festlegen:
  - Option A: Freemium (1 Analyse gratis, Abo für unbegrenzt)
  - Option B: Einmalig 9,99€ + monatliche Analysen
  - Option C: Abo 9,99€/Monat
- [ ] Landing Page erstellen
- [ ] Waitlist aufbauen (vor Launch)

---

## Entscheidungen ✅

| Bereich | Entscheidung |
|---|---|
| Design | Dark/Gold (AureaVita) |
| App-Name | AureaVita |
| Plattform | iOS + Android (React Native / Expo) |
| Abo | 9,99€/Monat + Jahres-Option |
| Trial | 7 Tage kostenlos |
| Sprachen | Deutsch + Englisch |
| Rezept-DB | Externe API (Spoonacular / Edamam) |
| MVP Scope | Alle 28 Screens |
| Allergietest | Upload wie Blutanalyse (OCR-basiert) |
| Challenges | Tägliche Aufgaben + Social (User lösen gemeinsam) |
| Biomarker | Makro + Mikronährstoffe (aus Tracking & Blutbild) |
| Texte/Content | KI-generiert (Claude API, DE + EN) |
| Team | Internes Team |
| Launch-Termin | Offen |

## Tech-Stack ✅

| Bereich | Entscheidung |
|---|---|
| Framework | React Native + Expo |
| Backend | Supabase (EU-Server Frankfurt) |
| Auth | Supabase Auth |
| Datenbank | Supabase PostgreSQL |
| OCR / Blutbild-Parsing | OpenAI Vision API |
| KI / Texte / Coach | Claude API (Anthropic) |
| Rezept-API | Spoonacular / Edamam |
| Payment / Abo | RevenueCat |

## Offene Punkte — Vor Launch klären ⚠️

| Punkt | Priorität |
|---|---|
| DSGVO: Anwalt/Datenschutzbeauftragten einschalten, EU-Server sicherstellen | 🔴 Kritisch |
| Medizinischer Disclaimer: Rechtsberatung einholen | 🔴 Kritisch |

---

## Kritische Risiken

- **Medizinische Haftung**: App darf keine Diagnosen stellen. Disclaimer nötig. Rechtsberatung empfohlen.
- **OCR-Qualität**: Laborberichte sind sehr unterschiedlich formatiert → manuelle Eingabe als solides Fallback.
- **DSGVO**: Blutbild-Daten sind Gesundheitsdaten (Art. 9 DSGVO) → erhöhte Anforderungen an Datenschutz und Datenspeicherung (Server in EU!).
- **App Store Review**: Health-Apps werden strenger geprüft. Disclaimer + keine Diagnose-Claims.

---

## Definition of Done — MVP

Ein funktionierender MVP ist fertig wenn:

- [ ] User kann Blutbild hochladen oder Werte manuell eingeben
- [ ] Health-Index Score wird berechnet und angezeigt
- [ ] Mindestens 3 Biomarker-basierte Empfehlungen werden angezeigt
- [ ] Mindestens 20 Rezepte sind durchsuchbar und filterbar
- [ ] Kalorien-Tracking funktioniert für einen vollen Tag
- [ ] App läuft stabil auf iPhone (iOS 16+)
- [ ] 5 echte Beta-User haben die App eine Woche genutzt und Feedback gegeben

---

---

## PHASE 6 — UX-Optimierungen & Strukturbereinigung

> Bevor neue Screens gebaut werden, wird das bestehende Fundament solider gemacht.
> Ziel: Nutzerführung klarer, Navigation schlanker, KI-Logik echter.

### Navigation verschlanken
- [ ] Tabs von 6 auf 5 reduzieren: **Wissen + Rezepte → "Entdecken"-Tab** zusammenfassen
- [ ] Tab-Icons überarbeiten (ggf. Ionicons oder eigene SVGs statt Unicode-Zeichen)
- [ ] Tab-Reihenfolge final festlegen: Home / Analyse / Plan / Entdecken / Profil

### HomeScreen – aktiver gestalten
- [ ] „Deine heutige Aufgabe"-Karte ganz oben einbauen
  - Beispiel: *„Frühstück noch nicht getrackt · Empfehlung: Power Oats mit Beeren"*
  - Karte verschwindet, sobald Mahlzeit getrackt wurde (State-basiert)
- [ ] Quick-Actions-Leiste: Mahlzeit erfassen / Blutbild aktualisieren / Check-in
- [ ] Leerer Zustand definieren (kein Blutbild vorhanden → Onboarding-CTA statt 88%-Score)

### AnalyseScreen – Trends sichtbar machen
- [ ] Mini-Trendlinie (Sparkline) je Biomarker-Karte einbauen
- [ ] Farbkodierung: grün = verbessert, rot = verschlechtert, grau = unverändert
- [ ] „Letzte Analyse vs. heute"-Vergleich als Badge (z.B. „+5 seit Oktober")

### TrackingScreen vs. PlanScreen – klare Trennung
- [ ] **Plan** = ausschließlich vorausschauend (Was esse ich heute/diese Woche?)
- [ ] **Tracking** = ausschließlich rückblickend (Was habe ich gegessen?)
- [ ] Empfehlungskarten aus TrackingScreen entfernen → gehören in Plan

### PlanScreen – dynamische KI-Logik
- [ ] Mock-Daten (WEEK_PLAN) durch echte Logik ersetzen
- [ ] Kalorienanpassung bei Trainingseinheit: +kcal & +Protein tatsächlich berechnen
- [ ] Mahlzeiten-Timing-Shift bei langem Termin tatsächlich umsetzen
- [ ] Aktivitätsdaten von GeraeteScreen in Plan-Berechnung einbeziehen

### Blutbild-Upload – Leer-Zustand-Flow
- [ ] Beim ersten App-Start ohne Blutbild: aktiver Guide-Flow statt leerer Screen
- [ ] Schritt-für-Schritt-Erklärung: Was ist ein Blutbild? Wo bekomme ich es? Wie lade ich hoch?
- [ ] CTA: „Jetzt Blutbild hochladen" prominent auf HomeScreen wenn kein Wert vorhanden

---

## PHASE 7 — Neue Screens: Hoch priorisiert 🔴

### Screen: Täglicher Check-in
- [ ] Morgen-Check-in Screen (30 Sekunden, modal oder eigener Screen)
- [ ] Felder: Schlafqualität (1–5), Energie-Level (1–5), Stress-Level (1–5), Stimmung (Emoji-Auswahl)
- [ ] Ergebnis wird an KI-Plan übergeben (z.B. wenig Energie → leichtere Mahlzeiten)
- [ ] Reminder: Push-Notification morgens um konfigurierbare Uhrzeit
- [ ] Verlauf: Check-in-Historie im ProfilScreen sichtbar

### Screen: Körpermessungen & Fortschritt
- [ ] Eingabe: Gewicht, Körperfett (%), Taillenumfang, BMI (auto-berechnet)
- [ ] Verlaufsgrafik: Gewicht über Zeit (Linien-Chart, letzten 30 / 90 Tage)
- [ ] Zielbereich einzeichnen (z.B. Zielgewicht als horizontale Linie)
- [ ] Gesundheits-Index (88%) im Zeitverlauf als zweite Grafik
- [ ] Einstieg: vom ProfilScreen + Quick-Link auf HomeScreen

### Screen: Einkaufsliste
- [ ] Automatisch aus aktivem Wochenplan generieren (alle Zutaten der Mahlzeiten)
- [ ] Gruppierung nach Supermarkt-Kategorien: Gemüse, Protein, Milchprodukte, Getreide, Sonstiges
- [ ] Mengenangaben kumuliert (z.B. „Spinat: 400g" wenn in 3 Mahlzeiten)
- [ ] Abhak-Funktion (Item als erledigt markieren)
- [ ] Manuelle Einträge hinzufügen
- [ ] Einstieg: Button im PlanScreen „Einkaufsliste generieren"

---

## PHASE 8 — Neue Screens: Mittlere Priorität 🟡

### Screen: Supplements / Ergänzungsmittel
- [ ] Basierend auf aktuellen Blutwerten: Supplement-Empfehlungen (z.B. Eisen-Kapsel, Vitamin-D-Tropfen)
- [ ] Je Supplement: Dosierungsempfehlung, beste Einnahmezeit, Kombinations-Hinweise (z.B. Eisen + Vitamin C)
- [ ] Warnungen: Wechselwirkungen mit Medikamenten (Disclaimer!)
- [ ] „Bereits einnehmend"-Tracking: User kann aktive Supplements markieren
- [ ] Einstieg: von AnalyseScreen und HomeScreen

### Screen: Laborwerte-Verlauf (Erweiterung Analyseverlauf)
- [ ] Timeline aller hochgeladenen Blutbilder (Datum, Health-Index, Anzahl Biomarker)
- [ ] Auswählbar: Einzelnen Biomarker über mehrere Analysen hinweg verfolgen
- [ ] Chart: Verlaufslinie mit Normbereich-Hintergrundfarbe (grüner Bereich = optimal)
- [ ] Verbesserungs-Badge: „Eisen: +12 μg/dL seit letzter Analyse"
- [ ] Export: PDF-Bericht der letzten Analyse (für Arztbesuch)

### Onboarding – Ziel-Setup vertiefen
- [ ] Konkrete Gesundheitsziele abfragen: Energie steigern / Gewicht halten / Muskeln aufbauen / Schlaf verbessern / Immunsystem stärken
- [ ] Priorität der Ziele (1. Priorität, 2. Priorität)
- [ ] Ziele sind editierbar im ProfilScreen
- [ ] Ziele fließen in Empfehlungs-Engine ein (beeinflussen Rezept- und Plan-Priorisierung)

---

## PHASE 9 — Nice-to-have 🟢

### Dark / Light Modus
- [ ] System-Präferenz automatisch übernehmen
- [ ] Manueller Toggle in Einstellungen
- [ ] Alle bestehenden Screens auf beide Modi testen

### Arzt-Export (PDF-Bericht)
- [ ] PDF generieren: Health-Index, alle Biomarker-Werte, Trend, Empfehlungen
- [ ] Teilen via iOS Share-Sheet (per E-Mail, AirDrop etc.)
- [ ] Design: professionelles Layout, AureaVita-Branding, Disclaimer-Fußzeile

### Community / Social (später)
- [ ] Rezepte teilen (Screenshot oder In-App)
- [ ] Gemeinsame Challenges starten
- [ ] Anonymer Vergleich: „Nutzer mit ähnlichem Eisenwert essen oft…"
- [ ] Datenschutz: vollständig opt-in, keine Daten ohne explizite Zustimmung

---

## Phasen-Übersicht (gesamt)

| Phase | Inhalt | Priorität |
|---|---|---|
| 1 | Fundament & Tech-Stack | ✅ Abgeschlossen |
| 2 | MVP Core (Auth, Home, Analyse) | 🔄 In Arbeit |
| 3 | Rezepte & Empfehlungen | 🔄 In Arbeit |
| 4 | Coach & Polish | 🔄 In Arbeit |
| 5 | Launch-Vorbereitung | ⏳ Ausstehend |
| 6 | UX-Optimierungen & Strukturbereinigung | ⏳ Neu |
| 7 | Neue Screens: Täglicher Check-in, Fortschritt, Einkaufsliste | ⏳ Neu |
| 8 | Neue Screens: Supplements, Laborverlauf, Onboarding-Ziele | ⏳ Neu |
| 9 | Nice-to-have: Dark Mode, PDF-Export, Community | ⏳ Neu |

---

*Zuletzt aktualisiert: 2026-03-24 — Phasen 6–9 aus Claude-Einschätzung eingearbeitet*
