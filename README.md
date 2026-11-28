# FrontendNow

FrontendNow is a Nuxt 4 and Vue 3 conference program for the FrontendNow event.

## Requirements

Install a current Node.js release supported by Nuxt 4 and npm.

## Run locally

```bash
npm install
npm run dev
```

Nuxt prints the local URL when the development server starts.

## Build

```bash
npm run build
```

## Lint

```bash
npm run lint
```

Linting is also run by the Husky pre-commit hook.

## Routes

- `/` - Conference sessions with combined filters (search, track, day, level)
- `/speakers` - All speakers
- `/speakers/[id]` - Speaker profile with their sessions
- `/sessions/[id]` - Session detail page
- `/user-program` - Saved personal program

## Source structure

- `docs/schritt1/` - Planning and architecture deliverables
- `tokens/tokens.css` - Design tokens
- `src/app.vue` - Nuxt application entry
- `src/pages/` - File-based routes
- `src/components/base/` - Reusable UI components
- `src/components/features/` - Conference features
- `src/components/layout/` - Shared page layout
- `src/composables/` - Shared reactive state and logic
- `src/assets/conference-data.json` - Conference dataset

## Rendering

The app is statically generated (SSG) via `npm run generate`: the conference
dataset is a static JSON file checked into the build, so all session and
speaker pages are prerendered at build time. Filtering on the overview runs
client-side (CSR), because filter state is per-user interaction state that
only exists in the browser. The personal program is CSR-only and persists
in localStorage. Full reasoning per application part:
`docs/schritt2/01-rendering-strategie-adr.md`.

## AI Reflexion
### Katharina Ramer

#### i Was hat überrascht?
Positiv überrascht hat mich, wie präzise das AI-Tool auf unseren bestehenden Konventionen reagiert: Ich hatte im Prompt nur „verwende Design Tokens" angedeutet, und es setzte den Fokus-Ring tatsächlich über --focus-ring um, statt Hex-Werte zu hardcoden, und dachte sogar an die line-height-Vererbung, als es das p-Tag aus dem h3 zog. Negativ überrascht hat mich der umgekehrte Fall beim Session-Link: Der erste Vorschlag machte aus der :focus-visible-Regel nur einen Farbwechsel. Ohne den manuellen Tastatur-Test wäre das unauffällig durchgegangen, weil es optisch noch „irgendwie nach Feedback" aussah. Das hat mir gezeigt, dass die Qualität des AI-Outputs stark davon abhängt, wie detailliert der Prompt die Qualitätskriterien nennt, und dass ein automatisiert anmutender Vorschlag trotzdem geprüft werden will, gerade wenn Barrierefreiheit das Ziel ist.

#### ii Wo abgelehnt/verändert?
Bei der Barrierefreiheit der Session-Karten schlug das Tool für .session-link:focus-visible nur text-decoration: underline und einen Farbwechsel zu --color-text-secondary vor. Ich habe das bewusst erweitert um outline: 2px solid var(--focus-ring). Auslöser war der Tastatur-Test: Ein bloßer Farbwechsel ist als Fokus-Indikation zu schwach, weil er von Screenreader-unabhängigen Betrachtern shades of grey übersehen werden kann und das Kontrast-Risiko eingehen würde, das wir aus unserer Kontrastprüfung ohnehin kennen (purple-500 lag bei 2.7:1, das war unser dokumentiertes Grenzfall-Theme). Ich wollte die Systematik „eine Fokus-Stil über die ganze App" nicht für ein einzelnes Element aufbrechen. Der Fall war für mich ein gutes Beispiel, dass ich bei Design-Entscheidungen gegen AI-Vorschläge entscheide, wenn sie mir zu „einzelfall-haft" sind, statt die Konvention zu wahren.

#### iii Wo künftig kein AI?
Bei Design-Tokens und allem, was mit der Übereinstimmung zwischen Figma-Export und CSS zu tun hat, werde ich AI weiterhin bewusst nicht einsetzen. Unsere Token-Datei korrigiert systematisch Figma-Export-Artefakte (font-weight ohne Einheit, gerundete line-height, gekürzte Präfixe), die aus einem Tool kommen, dessen Verhalten sich bei jedem Reexport ändern kann. Ein AI-Tool kennt weder unsere Team-Konventionen noch die Historie dieser Fehler und würde beim „Aufräumen" eher neue Inkonsistenzen einführen, die wir erst spät in den Komponenten bemerken würde. Hier lohnt sich die manuelle, konventionsgetreue Pflege, weil ein einzelner falsch referenzierter Token sich durch die ganze Anwendung zieht und sich als Fehler erst spät zeigt. Außerdem ist die Architektur (primitive → semantic → component) bewusst so entschieden, dass braucht es keine Kreativität, sondern Beständigkeit, und da ist AI eher ein Risiko als ein Gewinn.

### Vincent Bernhart-Straberger

#### i Was hat überrascht?
Mich hat überrascht, wie schnell und oft auch direkt passend das AI-Tool Aufgaben umsetzt. Gerade bei klar beschriebenen Anforderungen kommt man dadurch rasch zu einem brauchbaren Ergebnis. Trotzdem sollte man die Vorschläge nicht ungeprüft übernehmen: Erst beim Durchsehen merkt man, ob die Lösung wirklich zu unserem Projekt und unseren Anforderungen passt.

#### ii Wo abgelehnt/verändert?
Ich habe vorgeschlagene Änderungen abgelehnt oder angepasst, wenn sie mir unnötig kompliziert vorkamen oder keinen echten Mehrwert boten. Manche Vorschläge wirkten wie eine Lösung auf der Suche nach einem Problem. In solchen Fällen habe ich abgewogen, ob die Änderung Verständlichkeit und Wartbarkeit tatsächlich verbessert, statt sie nur deshalb zu übernehmen, weil sie vom AI-Tool kam.

#### iii Wo künftig kein AI?
Bei UI-Tests möchte ich mich künftig nicht allein auf AI verlassen. Solche Tests können zwar offensichtliche Probleme aufdecken, erfassen aber oft nur oberflächlich, wie sich eine Oberfläche in der tatsächlichen Nutzung anfühlt. Interaktionen, Verständlichkeit und Barrierefreiheit sollten deshalb von Menschen geprüft werden – idealerweise auf unterschiedlichen Geräten und mit realistischen Nutzungsszenarien.

### Gemeinsame Reflexion
Wir sind uns einig, dass AI bei klar abgegrenzten Aufgaben schnell brauchbare Ergebnisse liefert, aber kein Vorschlag ohne Prüfung (Tastatur-Test, Lint-Gate, Lighthouse) übernommen werden darf. Nicht einig sind wir darin, wo die Grenze liegt: Katharina verzichtet bewusst auf AI bei Design-Tokens und Konventionsarbeit, Vincent sieht die Grenze eher beim UI-Testen und Nutzungsgefühl. Einig sind wir dagegen, dass diese Entscheidung immer bewusst und pro Fall fallen muss.