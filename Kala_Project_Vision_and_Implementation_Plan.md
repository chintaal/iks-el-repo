# Kāla: Universal Panchāṅga and Indian Astronomy Explorer

## Project vision and executable implementation specification

**Working title:** Kāla · काल · ಕಾಲ  
**Prepared:** 7 December 2026  
**Status:** Planning specification; no application or astronomical engine has been built or validated by this document.  
**Primary audience:** Lead developer, coding agents, astronomy/calendrical reviewers, and Sanskrit/Kannada content reviewers.  
**Product form:** One browser workspace, one application pathname, laptop first, English first.

### The product decision

Build an interactive observatory, calendar workbench, and learning environment. A user selects a time, place, and named tradition; sees the resulting Panchāṅga beside the corresponding celestial geometry; and can inspect how every result was obtained. They can compare practices, explore historical hypotheses, and move from a local sunrise to traditional cosmological time cycles without losing the distinction between a physical calculation and a textual model.

The central architecture is **one astronomical foundation with independently versioned calendar, observance, historical-model, and educational modules**. “Universal” means an extensible system capable of representing differences faithfully. Coverage must be a published inventory of supported traditions, rather than an untestable claim to contain everything ever written in India.

Use **React + TypeScript + Vite**, **Three.js through React Three Fiber**, and **Python + FastAPI** around a pure calculation package. Start with local, pinned JPL ephemeris data accessed through Skyfield. Implement Panchāṅga rules in the project's own reviewed domain layer. Keep online reference lookup outside the runtime calculation path.

### How a coding agent should use this package

1. Read this specification and `Agent_Start_Here.md`.
2. Import `Implementation_Backlog.csv`; preserve requirement IDs and task dependencies.
3. Use `Source_Register.csv` as the initial research queue, checking source terms and exact computational conventions before implementing them.
4. Complete the M0 source and contract gate, then build the first working journey described below.
5. Record implementation evidence against each acceptance condition. An attractive placeholder does not close a computational requirement.

## 1. Vision, audience, and success criteria

### 1.1 The experience to create

On opening the application, the user sees the selected location, the current civil and traditional dates, the five Panchāṅga elements, and a luminous Earth–Moon–Sun scene. Selecting a tithi highlights the relevant angular relationship. Moving time across its calculated boundary changes both the scene and the calendar label. Selecting another practice reveals which settings change the result and which astronomical quantities remain shared.

The same workspace can then show a local sky, the shadow of a gnomon, an astronomical manuscript's computational method, a proposed date for a historical or traditional event, or a hierarchy of yugas. Each view has a short explanation, a deeper mathematical explanation, and a source trail.

Primary audiences are IKS students, curious general readers, teachers, calendar enthusiasts, and researchers comparing documented conventions. Optional Jyotiṣa modules serve people interested in traditional interpretive systems. They carry their own explanatory category and source references.

### 1.2 Product outcomes

- Explain how the Sun, Moon, observer location, and calendar conventions produce a daily Panchāṅga.
- Make regional and textual differences visible and understandable.
- Cover the supplied Unit 3 topics at an explicitly declared depth.
- Support meaningful date exploration, including BCE dates, within each feature's validated range.
- Make Sanskrit terminology approachable in English, Devanagari, and Kannada script.
- Provide a coherent, visually memorable application that remains useful without WebGL.
- Make calculations reproducible: the same input and versioned data produce the same result.

### 1.3 Non-negotiable design rules

1. Numerical results come from deterministic code, never from a language model's generated answer.
2. Every active profile names its computational conventions and source version.
3. Conflicting traditions remain separate results in a comparison view.
4. UI language, Sanskrit script, observer location, and calendar practice are independent choices.
5. Every visualization uses the same timestamp and model provenance as its displayed data.
6. Historical event claims retain their attribution and uncertainty.
7. Cosmological-scale displays use symbolic arithmetic; they do not extrapolate orbital ephemerides over millions of years.
8. All shipped controls work, or clearly state that their capability is unavailable.

## 2. Syllabus coverage and scope boundaries

### 2.1 Evidence used

The uploaded **IKS Unit 3 Notes(1).pdf** is a 46-page teaching document. Its first page supplies the Unit 3 topic list. References below use physical PDF page numbers starting at 1. It anchors coverage, but its simplified explanations are not sufficient as implementation specifications. [S01]

An official RVCE 2022-scheme common-course syllabus for **HS271TA**, published within the CSE Cyber Security fourth-year book, independently lists related Unit II material on number systems, units of measurement, zero, and Piṅgala. This is corroboration for the common course, not verification that every detail of the user's particular CSE syllabus edition is identical. M0 must record that match or retain this limitation. No additional unit notes were supplied. [S02]

### 2.2 Traceable coverage matrix

| ID | Supplied pages | Topic | Required product treatment | Completion level |
|---|---:|---|---|---|
| IKS-01 | 1–5 | Arithmetic, place value, zero, signed numbers, roots, progressions | Stepwise Math Lab with input/output and checked examples | Interactive curriculum |
| IKS-02 | 5–8 | Geometry, Śulba constructions, areas, approximations, shadows | Shadow triangle tied to the Sun; construction and approximation lessons | Interactive curriculum |
| IKS-03 | 8–11 | Jyā/kojyā, trigonometric tables, interpolation, Kerala methods | Circle/half-chord visualizer and numerical error comparison | Interactive curriculum |
| IKS-04 | 11–16 | Algebra, equations, kuṭṭaka, composition, cakravāla | Named algorithms with source conventions, steps, and residual checks | Interactive curriculum |
| IKS-05 | 16–19 | Piṅgala, guru/laghu, prastāra, naṣṭa, uddiṣṭa, meru | Metre enumeration, rank/unrank, combinatorial diagrams | Interactive curriculum |
| IKS-06 | 19–21 | Calendar basis, year/month types, pakṣa, intercalation | Today panel, calendar comparisons, explanatory timeline | Computed and explained |
| IKS-07 | 19–23 | Five-year yuga and longer cycles | Source-specific time-unit and cycle explorer | Symbolic computation |
| IKS-08 | 21–23 | Āryabhaṭīya, its four sections and astronomical ideas | Text/scholar atlas; at least one checked historical numerical lesson | Documented; selected computations |
| IKS-09 | 23 | Siddhāntic texts and mathematicians | Registry covering named texts and scholars; executable models added individually | Full catalog; incremental engines |
| IKS-10 | 23–26 | Five Panchāṅga limbs | Named intervals, transition times, local-day attribution, geometry | Core validated computation |
| IKS-11 | 8, 11, 26–28 | Śaṅku, gola, nāḍīvalaya, cakra, turiya, ghaṭī, phalaka, dhī and dhruva yantras | Catalog every named instrument; gnomon, armillary sphere and water clock interactive first | Catalog plus selected simulations |
| IKS-12 | 28 | Jantar Mantar observatories and major instruments | Map/timeline, original explanatory models, geometric source notes | Educational collection |
| IKS-13 | 26–28 | Jyotiṣa and auspicious-time traditions | Optional interpretations and rule explanations with attributed conventions | Documented; selected rules |
| IKS-14 | 28–38 | Metalworking, Wootz, iron/steel, alloys and related techniques | Optional IKS Heritage collection with verified process diagrams | Educational coverage |
| IKS-15 | 38–40 | Lost-wax casting | Interactive process sequence | Educational coverage |
| IKS-16 | 40–43 | Dyes and painting | Pigment/process explorer | Educational coverage |
| IKS-17 | 43–46 | Perfumes | Historical extraction/blending process cards | Educational coverage |
| IKS-18 | Related Unit II | Number systems, units, language and knowledge frameworks | Time-unit conversions; linguistic glossary; evidence/method explanations | Confirm edition in M0 |

The heritage collection gives the remaining Unit 3 topics a home without complicating the astronomical engine. It should be hidden by default in the everyday calendar workspace and available through the Learning collection.

Seed the scholar/text catalog from the notes with Āryabhaṭa/Āryabhaṭīya; Varāhamihira/Pañcasiddhāntikā; Bhāskara I; Brahmagupta/Brāhmasphuṭasiddhānta; Lalla/Śiṣyadhīvṛddhidatantra; Bhāskara II/Līlāvatī/Bījagaṇita; Mādhava; Nīlakaṇṭha Somayājī; Sūryasiddhānta; Pauliśasiddhānta; Romakasiddhānta; Śulba Sūtras; Piṅgala/Chandaḥśāstra; Vedāṅgajyotiṣa; Tantrasaṅgraha; and Yuktibhāṣā. Name the four Āryabhaṭīya sections: Gītikāpāda, Gaṇitapāda, Kālakriyāpāda, and Golapāda. Catalog inclusion is a syllabus requirement; historical attribution and numerical implementation remain separately reviewed. [S01]

Seed mathematical lessons with the Bakhshali root approximation (p3), Āryabhaṭa's sine-difference table and Bhāskara I's sine approximation (p9), and the Kerala π/sine/cosine series material (p10). Each lesson needs a checked procedure and attribution before publication. [S01]

### 2.3 Coverage must be measurable

For each item, track separate flags: `catalogued`, `documented`, `computed`, `validated`, `interactive`, and `localized`. A card about Sūryasiddhānta does not mean a Sūryasiddhānta engine exists. A complete English glossary does not mean the complete Kannada interface exists.

Publish a coverage panel. A “Unit 3 curriculum complete” release requires every matrix row to meet its promised educational depth. “All historical systems implemented” is never inferred from that badge.

### 2.4 Source correction queue

Before coding examples, resolve these issues in a short editorial ledger:

- The notes' page 18 example equates decimal 5 with binary `011`; ordinary binary `011` is 3. Historical prosody also requires a declared enumeration convention.
- Page 19's 366-day sāvana year must be attached to a particular model, not used as a universal conversion.
- Distinguish sidereal and tropical years, new/full-moon instants and named tithi intervals, and equal nakṣatra sectors and stellar asterisms.
- The stated average intercalation interval is explanatory, not an algorithm for inserting leap months.
- Verify historical priority claims, manuscript dates, instrument geometry, and mathematical attributions independently before publication.

These are implementation-quality controls arising from the supplied teaching material. They do not prevent using the material to organize the curriculum. [S01]

## 3. Product modules and functional requirements

### 3.1 Module inventory

| Bundle | User-facing purpose | Initial state | Target |
|---|---|---|---|
| Core Panchāṅga | Five limbs, daily timeline, rise/set, month and year labels | Enabled | Pilot |
| Sky and Illumination | Globe, phases, local sky, angle/ray overlays | Enabled; lazy loaded | Pilot |
| Regional Calendars | Presets, month/year rules, comparison | One primary profile; more selectable | Beta |
| Time Cycles | Traditional units, yugas, eras, symbolic large-scale navigation | Available | Beta |
| Historical Explorer | Attributed event hypotheses and BCE celestial scenes | Available when historical adapter validated | Beta/expansion |
| Observances and Jyotiṣa | Festivals, muhūrta conventions, chart-related teaching | Optional | Beta/expansion |
| Mathematics Lab | Algorithms and geometry linked to the curriculum | Optional | Curriculum release |
| Yantra Lab | Instruments, shadows, time measurement | Optional | Pilot example; curriculum expansion |
| IKS Heritage | Remaining Unit 3 technologies and processes | Optional | Curriculum release |
| Sources and Methods | Provenance, explanations, coverage and model status | Always accessible | Pilot |

Subscription-like selection means enabling packs and saving preferences. Billing, checkout, accounts, and commercial subscriptions are separate future decisions and are not required to deliver this product.

### 3.2 Daily calendar requirements

**FR-01 Time and location.** Allow Now, arbitrary civil date/time, previous/next day, event stepping, a named city list, manual coordinates, elevation, and a declared time basis. Suggest Bengaluru for the initial local preset; do not require browser geolocation. Changes update all panels coherently.

**FR-02 Five limbs.** Show vāra, tithi, nakṣatra/pāda, nitya-yoga, and karaṇa. Include the current value, value at the selected sunrise, ending time, subsequent interval, and an explanation. Clearly distinguish these projections when they differ.

**FR-03 Extended day.** Include Sun/Moon rise and set, solar noon, day/night length, lunar illumination, pakṣa, lunar/solar month, rāśi, ṛtu, ayana convention, saṃvatsara, and selected eras. Return absence of a rise/set event explicitly.

The event browser should also grow to include conjunctions, oppositions, equinoxes, solstices, saṅkrānti, retrograde intervals and solar/lunar eclipses. Ship only phenomena with implemented geometry and validation. Eclipse visibility is location-specific and needs its own module; a new/full Moon alone is not sufficient.

**FR-04 Timeline.** Display all relevant intervals across the local sunrise day, including events after midnight. Offer ordinary next-day timestamps as the default and an optional traditional extended-hour notation with a legend.

**FR-05 Calendar browsing.** Day, fortnight, month, and year perspectives remain panels in the same workspace. Month cells show concise information; selecting one opens the shared inspector and timeline.

**FR-06 Search.** Support names, terms, scholars, instruments, dates, and reviewed historical scenarios. Search aliases include plain ASCII, IAST, Devanagari, and Kannada forms. Keep date search and historical-claim search distinguishable.

### 3.3 Tradition and comparison requirements

**FR-07 Profile configuration.** Select a named preset, inspect its resolved rules, and save a custom derivative. Preserve the original profile ID/version and list overrides. Display expert options progressively.

**FR-08 Packs.** Enable/disable content and display bundles, explain dependencies, and persist choices locally. Hiding a panel must not disable computations required by another visible feature.

**FR-09 Compare.** Pin two or three profiles side by side. Support a controlled comparison where only one setting changes and a preset comparison where several conventions differ. Show a difference explanation rather than only different numbers.

**FR-10 Observances.** Produce festival and auspicious-time results from reviewed, versioned rules. Expose the day-selection rationale, including anchor windows and tie-breaks. Distinct community rules can yield multiple labeled dates.

**FR-11 Jyotiṣa extensions.** Teach grahas, rāśis, nakṣatras, lagna, mean/true lunar nodes, chart conventions and selected muhūrta methods. Later modules may add source-specific varga, daśā and bala calculations. Each gets its own verified specification; they are not automatically covered by a planet-position API. Interpretive statements are labeled as traditional interpretations, separately from measured or calculated astronomy.

In the physical diagram, Rāhu and Ketu are orbital-node markers rather than luminous planetary spheres. Optional traditional symbolic depictions should be identified as such.

### 3.4 Exploration and learning requirements

**FR-12 Celestial scenes.** Provide Earth–Moon–Sun, globe, local horizon, angular wheels, and instrument modes. All use one shared time/location state and reproducible snapshot.

**FR-13 Explanations.** Hover/focus gives a short definition. Click/tap pins an inspector with a worked example, formula or rule, applicable assumptions, and source. A “show in scene” action highlights the object or angle being explained.

**FR-14 Time hierarchy.** Navigate small units, daily/seasonal cycles, eras, and named cosmological hierarchies. Different textual models may be compared. The interface states when it switches to a symbolic representation.

**FR-15 Historical navigation.** Search an event, choose an attributed date hypothesis, inspect assumptions, and render the resulting conditional scene. Support date ranges and alternative hypotheses.

**FR-16 Curriculum labs.** Every promised interactive lesson includes input controls, an explanation, an output, a verified example, and a link back to the corresponding syllabus item.

**FR-17 Languages/scripts.** Ship complete English UI first with reviewed key Sanskrit terms in IAST, Devanagari and Kannada script. Add complete Kannada UI next, then Hindi and other reviewed languages. Script switching must be available without changing the interface language.

**FR-18 Share/export.** Share a versioned workspace URL; export a result/profile JSON and a readable snapshot. Include time, location, active profile, engine version and limitations on screenshots and reports. Optional ICS export of modern events is later work; it must retain timezone and provenance notes.

## 4. Configurable paddhatis without conflicting defaults

### 4.1 Separate the configuration axes

| Axis | Examples | What it controls |
|---|---|---|
| Astronomical provider | Modern JPL/Skyfield; a specified historical reconstruction | Positions, time-model and frame transformations |
| Sidereal reference | Named/versioned ayanāṃśa; explicitly defined custom model | Nirayana longitudes and dependent calculations |
| Calendar structure | Amānta, pūrṇimānta, named solar-calendar rules | Month boundaries, naming and year starts |
| Daily boundary | A specified sunrise convention; civil midnight view | Daily attribution |
| Observance practice | Reviewed community/regional rule collection | Festival and muhūrta selection |
| Era/cycle convention | National Śaka, traditional Śaka, Vikrama, Kali, Kollam | Year counts and epoch interpretation |
| Observer | Coordinates, elevation, horizon and clock assumptions | Local visibility and time presentation |
| Interface | English/Kannada/etc.; Sanskrit script; digits | Presentation only |
| Visible content | Sky, mathematics, heritage, historical packs | Workspace organization |

“Drik” still needs all relevant numerical conventions. “Siddhāntic” identifies a family, not one calculation formula. A modern engine with a historical label is not a reconstructed historical method.

### 4.2 Initial regional inventory

Begin with a carefully documented **Karnataka amānta** preset and a **North Indian pūrṇimānta** comparison profile. Add Maharashtra and Andhra–Telangana variants separately, Gujarat's year-start conventions, Tamil solar, Kerala/Kollam, Bengal, Assam, and Odisha profiles. Add the Indian national Śaka civil calendar as a separate comparison mode. PAC's regional calendar tables demonstrate multiple families and different month/year boundaries; they are useful inventory evidence, not a substitute for each local rule specification. [S05]

Subsequent packs can cover Kashmir/Saptarṣi, Punjabi/Bikrami and specified Nanakshahi versions, Jain and Buddhist era/calendar traditions, Nepali calendars, and other documented practices. These are research items until their rules and fixtures are accepted. Do not equate every named tradition with the Hindu lunisolar algorithm.

### 4.3 Resolution and conflict policy

Profiles are immutable, versioned data. `resolve(profile, overrides)` returns a fully specified configuration, capabilities, conflicts, and a deterministic hash. There is no hidden “last toggle wins” behavior.

- Compatible display modules may share a workspace.
- One calculation lane has one resolved calendar profile and one provider context.
- Incompatible profiles create separate lanes or a configuration error.
- A custom profile is visibly marked custom and retains its parent lineage.
- A deleted or upgraded preset does not silently alter a saved historical result; offer a migration and comparison.
- Every pack advertises `draft`, `documented`, `experimental`, or `validated` status and applicable date ranges.

The current user interface language must never select a religious practice automatically. Kannada interface text, Sanskrit rendered in Kannada script, and a Karnataka calendar preset are three independent things.

## 5. Astronomical and Panchāṅga calculation design

### 5.1 Time representation

Use a domain `Instant` based on a two-part Julian Date with a mandatory time-scale discriminator. Adopt TT as the canonical domain scale and convert explicitly to TDB for ephemeris evaluation. Modern requests may also use UTC ISO strings. Use UT1 for Earth rotation, with a versioned ΔT/Earth-orientation model. Keep the civil calendar, timezone, local solar-time convention, and astronomical time scale separate. Future civil-time outputs must declare the adopted leap-second/Earth-orientation assumptions; a supported date interval is not a guarantee of one-second future clock accuracy.

For BCE inputs, store astronomical year numbering internally and BCE/CE labels externally: internal 0 corresponds to 1 BCE, and −1 to 2 BCE. Both proleptic Gregorian and proleptic Julian are retrospective labels when used before their historical adoption. Julian Date is a continuous count and must not be confused with the Julian calendar.

Avoid Python `datetime` or JavaScript `Date` as the universal domain representation. They remain convenient adapters for supported modern ranges. Ancient scenarios need an explicit clock assumption because tzdb is not a reconstruction of every historical civil time. [S17]

### 5.2 Modern provider and historical provider

For the pilot, certify a deliberately limited modern interval, proposed **1900–2100**, using a pinned compatible kernel and transform pipeline. The actual loaded kernel segment bounds must be checked at startup. A compact kernel is not assumed to cover the full range of its parent solution.

JPL DE440 covers approximately 1550–2650; DE441 extends to astronomical years −13200 through +17191. A historical adapter may use appropriate DE441 segments, with separate checks on bodies and coordinate transformations. This is computational coverage, not a promise of identical precision throughout that interval. Keep large kernels server-side. [S07]

Skyfield provides the modern astronomical foundation; the project still owns time policy, profile logic, ayanāṃśa definitions, Panchāṅga rules, and historical validation. Its documented geocentric and observer-specific computations are useful building blocks. [S11]

Swiss Ephemeris is an optional alternative adapter only after the project's licensing choice is resolved. Its author specifies AGPL or a professional license; do not import it as an unexamined dependency. [S10]

### 5.3 Five-limb mathematical contract

The following formulas are implementation expressions of standard angular definitions. Let `wrap(x)` return degrees in [0, 360), and let `S` and `M` be geocentric solar/lunar ecliptic longitudes using the same declared apparent/geometric and equinox convention. Let `A(t)` be the selected ayanāṃśa. [S04]

```text
S_sid = wrap(S - A(t))
M_sid = wrap(M - A(t))
E = wrap(M - S)

tithi_ordinal = floor(E / 12) + 1                  # 1..30
nakshatra_ordinal = floor(M_sid / (360/27)) + 1     # 1..27
yoga_ordinal = floor(wrap(M_sid + S_sid)/(360/27))+1
karana_half_index = floor(E / 6)                  # 0..59
```

Apply half-open intervals `[start, end)`: an exact transition belongs to the next interval. Pakṣa and fortnight day follow from the tithi ordinal. Vāra is resolved through the selected sunrise-day rule, while civil weekday remains available separately.

`E` is the projected ecliptic-longitude difference, not the three-dimensional separation `acos(dot(sunDirection, moonDirection))`. Lunar latitude makes these different. Draw the tithi arc on the ecliptic projection. Calendrical new/full-Moon events solve longitude differences of 0°/180°; they do not require exact spatial alignment.

Karaṇa requires a name mapping rather than 60 unique labels. The first half-index is Kiṃstughna; indices 1–56 cycle through Bava, Bālava, Kaulava, Taitila, Gara, Vaṇija and Viṣṭi; the final three are Śakuni, Catuṣpāda and Nāga. Verify spelling and table indexing against a reviewed name source. [S20]

A useful invariant follows directly: applying the same ayanāṃśa to both longitudes cancels in `M − S`. Changing only ayanāṃśa must not change tithi or karaṇa, although it can change nakṣatra and yoga.

### 5.4 Event finding and daily assignment

Build a shared angular-event solver:

1. Compute an unwrapped driving angle over a bounded search interval.
2. Use an adaptive scan with a documented maximum step to bracket every crossed threshold.
3. Solve each bracket with Brent or bisection until the numerical timing criterion is met.
4. Re-evaluate the state on both sides and reject missed, duplicated, or out-of-order event timestamps. A generic planetary solver must handle reverse crossings and tangencies: real retrograde motion is not an error. Use monotonic assumptions only for specifically justified quantities and intervals.
5. Return the complete interval list; derive active-now and active-at-sunrise projections from it.

Do not estimate the entire day from one midnight sample, assume constant lunar speed, or infer events from animation frames. A solver converging within one second is a numerical property; it does not establish one-second physical or historical accuracy.

Use a buffered multi-day window to detect a tithi spanning two sunrises or occurring entirely between consecutive sunrises. Preserve the true events even if a daily label skips or repeats. For civil-day navigation in DST zones, obtain local boundaries from the timezone adapter rather than adding 86,400 seconds.

### 5.5 Sunrise and local sky policy

Store the chosen limb/center convention, refraction model, semidiameter handling, elevation, horizon/terrain treatment and polar policy. Do not apply refraction twice. Moonrise additionally requires topocentric geometry and appropriate angular size.

Geodetic elevation affects observer position. Horizon depression is a separate assumption about visible surrounding terrain. A Bengaluru observer around 920 m above the reference datum must not automatically receive the horizon dip of an unobstructed sea-level view.

A concrete benchmark trap: PAC documents a solar-center threshold of −47 arcminutes, whereas Skyfield's common standard sunrise convention uses approximately −50 arcminutes. Matching one source requires its specified convention and location. Never patch a mismatch with an arbitrary fixed minute offset. [S04, S12]

Return `no_sunrise`, `no_sunset`, or `no_crossing` where applicable. A traditional high-latitude fallback is a separately selected rule, never a fabricated observation.

### 5.6 Months, solar ingresses, and eras

Compute conjunctions, oppositions and sidereal solar ingresses before assigning calendar labels. Amānta/pūrṇimānta month naming, leap/omitted-month cases and regional ingress cutoffs require explicit rules. A no-ingress lunation and a two-ingress lunation cannot be handled by a fixed “add a month every N months” timer. An old published treatment documents these structural differences; production rules need edition-specific review and current local fixtures. [S19]

Store year-start rules and elapsed/current-year semantics for every era. Do not convert all eras by adding a constant to the Gregorian year. The north/south usages of the sixty-year cycle also need separate conventions. [S06]

Distinguish equinox/solstice-based seasonal geometry from a traditional saṅkrānti-based ayana label. If both are shown, explain their definitions rather than forcing them to coincide.

### 5.7 Festival rules

Implement a small declarative rule language with typed, allowlisted operations. A rule record contains calendar and community profile, month interpretation, tithi/nakṣatra conditions, anchor window, overlap policy, previous/next-day tie-breaks, adhika policy, source locator, version, reviewer and fixtures.

Evaluation returns a decision trace: candidate days, relevant intervals, applied predicates, chosen date, and unresolved alternatives. Do not execute downloaded code. Do not reduce Janmāṣṭamī or Ekādaśī to a single tithi number without the source-specific day-selection rules.

## 6. Historical dates and traditional time cycles

### 6.1 The Krishna-birth journey

The requested feature should exist as this explicit workflow:

1. Search **Krishna's birth**.
2. Open a collection of identifiable published/traditional date proposals.
3. Select a proposal, or enter a custom research hypothesis.
4. Inspect its author/tradition, source, date notation, location hypothesis, time basis and uncertainty.
5. Choose **View the sky for this proposed date**.
6. See the conditional Sun/Moon/local-sky calculation and the selected calendar interpretation.
7. Compare another proposal without changing or erasing the first one's provenance.

The registry must not silently present a chosen proposal as a historically established birthday. A conventional Kali-era epoch is a different concept and must have a separate record. No precise Krishna date is asserted by this plan.

### 6.2 Historical accuracy is feature-specific

A date can be inside an ephemeris while its local sky remains uncertain. Earth rotation, date interpretation, location, textual chronology and reference-frame models introduce separate limitations. JPL's Horizons documentation illustrates the scale of the problem: around 3000 BCE it estimates uncertainty in UT conversion at about four hours. This is not a universal error bar for every ancient scenario; it demonstrates why a second-by-second local-sky claim needs qualification. [S08]

Store distinct uncertainty categories. If a date/time uncertainty range crosses sunrise or an aṅga boundary, return the alternative outcomes instead of one falsely definitive label. Where the uncertainty is not quantitatively established, say so rather than inventing a numeric confidence percentage.

Use long-term precession/obliquity and appropriate ΔT adapters where required. Modern defaults are not presumed valid over the entire kernel range. A historical starfield needs an epoch, catalog, proper-motion policy and demonstrated range. Until available, offer Sun/Moon geometry with optional clearly illustrative stars.

The scene reconstructs modelled celestial conditions. It does not know the day's weather, ancient buildings, exact terrain visibility, or what a historical observer actually witnessed.

### 6.3 Cycle explorer

Represent small time units and larger cycles as a source-specific graph. Each edge has a conversion kind, source text/edition/verse, context, and unit basis. Fixed textual ratios use rational arithmetic; event-defined and seasonal intervals require the selected date, location and model where applicable. Thirty tithis per lunar month does not assign every tithi a fixed number of SI seconds. Include nimeṣa, kāṣṭhā, kalā, ghaṭikā/nāḍī, muhūrta, prahara/yāma, day, pakṣa, māsa, ṛtu, ayana, year, five-year yuga, saṃvatsara cycles, mahāyuga, manvantara and kalpa as appropriate to the chosen text.

A familiar Sūryasiddhānta-related model uses 4:3:2:1 yuga lengths, totaling 4,320,000 years, and 1,000 such cycles in a kalpa after accounting for the stated junction periods. Āryabhaṭīya has different divisions, including equal quarters and a 1,008-yuga kalpa. These must be separate selectable graphs. Hayashi's source-based research provides an initial index to the original passages. [S13]

| Cycle in the familiar 4:3:2:1 model | Stated years, including its prescribed dawn/dusk portions |
|---|---:|
| Kṛta | 1,728,000 |
| Tretā | 1,296,000 |
| Dvāpara | 864,000 |
| Kali | 432,000 |
| Complete mahāyuga | 4,320,000 |

Treat these as quantities within that textual model. Do not add its dawn/dusk portions a second time or apply the table to every author. [S13]

For a “Where are we now?” view, state the named epoch, year convention, elapsed/current count and source. Do not derive all traditional year counts from a naked `currentYear + constant` expression.

Use arbitrary-precision integers/rationals for huge counts and serialize large numbers as decimal strings. The cosmological view is a symbolic time diagram. Moving to it changes the representation; physical planetary animation stops when no supported physical model applies.

## 7. Three.js visual system

### 7.1 Scene inventory

| Scene | Objects and overlays | What the user learns | Acceptance evidence |
|---|---|---|---|
| Earth–Moon–Sun | Sun direction, Earth, Moon, orbital planes, rays, elongation arc | Phase, tithi, relative motion | Phase and tithi agree with the same backend snapshot |
| Illuminated Earth | Rotating globe, terminator, subsolar marker, latitude grid, observer | Day/night, solar altitude, seasons, incidence | Equinox/solstice geometry and local solar labels agree |
| Local sky | Horizon dome, cardinal directions, ecliptic, Sun/Moon, optional stars | Altitude, azimuth, rising/setting and apparent paths | Known observer-position fixtures; no false ancient star precision |
| Panchāṅga wheel | Independent sector layers and angle markers | Why tithi, nakṣatra and yoga use different relationships | Exact events change the correct sector |
| Yantra workspace | Gnomon/shadow, armillary rings, water-clock model | Observation and traditional measurement | Geometry and readings checked against analytic examples |
| Time hierarchy | Nested intervals/rings with model labels | Human and cosmological time scales | Exact integer/rational relationships; visible symbolic mode |

Scene modes are coordinated views of selected data. They are not independent clocks or mutually inconsistent simulations.

### 7.2 Geometry and illumination contract

Define a coordinate protocol before writing scene code. Every snapshot includes origin, axes, handedness, units, frame/equinox, time scale, epoch, observer and geometric/apparent meaning. A documented adapter maps the astronomy frame into Three.js axes. Reuse it for meshes, labels, trajectories and picking.

Use geometric vectors for the physical system diagram and apparent topocentric directions for the observer sky. The user may compare them, but the application must label the distinction. If a calendar uses geocentric longitudes, moving the observer cannot quietly replace those with topocentric values.

For lunar illumination, let the phase angle at the Moon be the angle between Moon-to-Sun and Moon-to-observer vectors. The illuminated fraction is `(1 + cos(phaseAngle))/2` in the spherical model. The rendered bright limb must face the same projected Sun direction. Ordinary lunar phases are not caused by Earth's shadow; eclipse shading belongs to a separate geometric condition.

For the Earth globe, calculate normalized direct solar incidence using `max(0, dot(surfaceNormal, sunDirection))`. Show altitude, zenith angle and normalized incidence separately from artistic pixel brightness. Actual ground irradiance would additionally require atmospheric/weather models and is outside the initial scope.

Calculate illumination, angle overlays and measurements from the authoritative astronomical vectors. Never recompute them from mesh coordinates after enlarging bodies or compressing distances in Teaching scale. Keep the tithi's projected longitude arc distinct from the actual spatial phase geometry.

Use a physically coherent lighting pipeline with explicit texture color spaces. Tone mapping, bloom and atmosphere are presentation choices and must not change the numerical measurements. Three.js documents why linear lighting and sRGB display/texture handling must be distinguished. [S15]

### 7.3 Scale and navigation

Provide **Teaching scale** and **Physical scale** modes. Teaching scale compresses distances and enlarges small bodies with a persistent scale label. Physical scale preserves the declared relationships and offers camera presets because a useful view may not show every body clearly at once.

Semantic zoom uses discrete representations: local instrument, observer sky, Earth globe, Earth–Moon–Sun system, calendar cycles, historical timeline, symbolic cosmology. Preserve the selected instant where meaningful; explain when a representation uses a symbolic cycle position instead.

Controls include reset camera, compass/orientation, object focus, zoom buttons, play/pause, speed, step to next event, and a draggable timeline. Do not require dragging or scroll-wheel skill for an essential task.

### 7.4 Explain-on-hover design

A tooltip answers “What is this?” in one or two sentences. The pinned inspector answers “How is it calculated?”, “Which tradition is this?”, “Why did it change?”, and “What is the source?” Use short worked examples and highlight the corresponding scene geometry.

Tooltips must work on keyboard focus, remain available when the pointer enters them, and be dismissible. The W3C hover/focus guidance provides the relevant behavior. [S16]

### 7.5 Rendering policy

Use on-demand rendering while idle, continuous rendering only during animation or interaction, and suspension when the tab is hidden. Reuse geometry/materials, instance stars/ticks, limit post-processing, provide quality tiers and lazy-load scenes. R3F's official performance guidance describes the underlying mechanisms. [S14]

Render-loop updates should use animation references rather than trigger React rerenders every frame. Fetch bounded sample windows and interpolate only for display. Exact event transitions and user-visible aṅga labels remain tied to authoritative calculated events. On scrubbing, cancel stale requests and never combine cards from one response with a scene from another.

Provide a useful SVG/Canvas-2D fallback with the same cards, timeline, angles and explanation controls. Handle WebGL context loss by preserving workspace state and offering recovery/fallback.

## 8. One-page UI, visual direction, and accessibility

### 8.1 Workspace layout

Use one application pathname `/`. Views such as Today, Sky, Compare, Time Explorer and Learning are tabs or panels inside the mounted workspace. API routes do not count as user-interface navigation routes.

At a 1440 × 900 laptop viewport:

- A compact top bar holds date/time, place, Now, profile and language controls.
- A collapsible left panel holds bundles, view modes and selected comparison profiles.
- The central region combines the scene with concise data cards.
- A resizable right inspector holds explanations, formulas, sources and comparison details.
- A bottom timeline controls time and shows exact events.

At 1280 × 720, collapse one side panel and prioritize the selected task. At narrower sizes, use stacked content and simplified graphics. Keep every essential action available even when the visual arrangement changes.

Use query/hash state for shareable selections, with a schema version. Browser back/forward restores meaningful changes. Save camera movement at interaction end; do not add history entries on every animation frame. Long custom profiles use validated JSON export or an optional persisted share record.

### 8.2 Art direction

Use an observatory aesthetic: deep navy/charcoal backgrounds, warm solar gold, cool lunar silver, restrained teal for measurements, and clear neutral surfaces for reading. Offer a light reading mode. Traditional motifs may frame learning content, but avoid placing decoration behind data or making meaning depend on cultural familiarity.

Use substantial typography, generous spacing and clear visual hierarchy. The Sun/Moon scene is the focal point; formulas and advanced settings reveal progressively. Motion should explain a relationship, not run continuously merely to appear lively.

Define design tokens for background, surface, text, focus, Sun, Moon, selected angle and warning/uncertainty states. Verify their contrast in both themes. A legend and pattern/label alternative must accompany color comparisons.

### 8.3 Accessibility requirements

Target WCAG 2.2 AA, plus an explicit reduced-motion policy. Ensure keyboard operation, visible focus, semantic tabs, resize/text zoom support, non-color cues and accessible names. Every important object-selection action has an equivalent DOM list or button.

Provide meaningful text summaries: for example, selected time, Moon illumination, Sun altitude and active calendar intervals. Announce changes after discrete user actions; do not flood a screen reader with frame-by-frame time updates. The same explanations and numerical outputs must remain available with WebGL disabled.

### 8.4 Target user journeys by release

1. **Pilot — Understand today:** open Bengaluru, inspect the five limbs, select a term, see its geometry and source.
2. **Pilot — Understand change:** jump to the next tithi boundary, scrub across it and observe the exact update.
3. **Pilot — Understand differences:** compare two month conventions for the same instant; inspect the differing labels and rules.
4. **Pilot — Understand sunlight:** select a city, move through a day, compare local altitude, shadow and globe illumination.
5. **Beta — Understand scale:** move from a day to a month/year and into a named symbolic time hierarchy.
6. **Beta/expansion — Investigate a proposed date:** choose a historical claim, inspect its assumptions and compare its conditional sky with another claim.

## 9. Language and Sanskrit content architecture

### 9.1 Independent settings

Store `uiLocale`, `sanskritScript`, `numeralSystem`, and `calendarProfileId` independently. Suggested initial values are English, IAST with optional dual-script glosses, Latin digits, and an explicitly named Karnataka-oriented profile.

Use stable glossary IDs. A glossary record contains the English label/definition, IAST lemma, Devanagari form, Kannada-script Sanskrit form, aliases, source, reviewer, and linked explanation. Interface translations are separate records. BCP 47 distinguishes language and script; relevant tags include `en`, `kn`, `sa-Deva`, `sa-Knda`, and `sa-Latn`. [S18]

### 9.2 Starter glossary examples

These illustrative forms should be checked by the language reviewer before shipping.

| English context | IAST | Devanagari | Kannada script |
|---|---|---|---|
| Panchāṅga | pañcāṅga | पञ्चाङ्ग | ಪಂಚಾಂಗ |
| Lunar-day interval | tithi | तिथि | ತಿಥಿ |
| Weekday | vāra | वार | ವಾರ |
| Lunar mansion/sector | nakṣatra | नक्षत्र | ನಕ್ಷತ್ರ |
| Nitya-yoga term | yoga | योग | ಯೋಗ |
| Half-tithi term | karaṇa | करण | ಕರಣ |
| Time | kāla | काल | ಕಾಲ |

Sanskrit in Kannada script must not be labeled as a Kannada translation. Likewise, translating a month name does not implement a different regional calendar.

### 9.3 Delivery sequence

- Foundation: externalize every UI string; use complete English copy and reviewed core glossary forms.
- Beta when review is complete: Kannada UI, including controls, errors, explanations and date/number formatting; retain explicit English fallback for incomplete educational content. Complete Kannada UI is a curriculum-release commitment.
- Expansion: Hindi, then Tamil, Telugu, Marathi, Bengali, Malayalam and other languages when full workflows have been reviewed.

Use i18next/react-i18next with English fallback and namespace loading. Its fallback system is useful for controlled partial coverage; missing keys must not leak into production UI. [S21]

Self-host appropriately licensed Indic fonts, such as reviewed Noto families. Test Kannada/Devanagari conjunct shaping, mixed-script baselines, diacritics, line breaking, copy/paste and search normalization. Avoid letter spacing or forced uppercase on Indic text. Translation and transliteration can be assisted by tools, but publication requires review of technical terms and quotations.

## 10. Data sourcing, ingestion, and reproducibility

### 10.1 Calculate, import, or curate

| Data | Preferred method | Runtime role |
|---|---|---|
| Sun/Moon/planet positions | Compute from pinned ephemeris kernels | Authoritative numerical input |
| Aṅga boundaries, rise/set, ingresses | Calculate with versioned functions | Authoritative derived events |
| Calendar and festival conventions | Curate reviewed rules from cited publications/practices | Interpretation engine |
| Reference Panchāṅga values | Import small permitted samples with original metadata | Validation fixtures |
| Time-unit/cosmological relationships | Curate text/edition-specific rational graphs | Symbolic calculations |
| Historical event proposals | Curate attributed claims and uncertainty | Scenario catalog |
| Glossary, scholar and instrument content | Author concise original explanations with citations | Learning content |
| Earth/Moon textures and meshes | Original or license-verified assets | Presentation only |
| Cities and timezones | Small licensed seed dataset; expand if needed | Observer input |

Core calendar calculations must work when reference websites are unavailable. Scraping an existing calendar does not provide a reproducible universal engine or adequate historical coverage.

### 10.2 Initial sources

Use JPL/NAIF for kernels and astronomical reference material; Skyfield documentation for adapter behavior; IMD/PAC for documented Panchāṅga comparison conventions and terminology; source-based scholarship and original editions for historical rules; and official technical documentation for the software stack. The attached notes determine curriculum coverage. [S01–S13]

The PAC preface describes a multilingual modern scientific Panchāṅga containing both calendar and astronomical fields, making it a useful national reference baseline. Local observance policies still require their own review. [S03]

### 10.3 Ingestion pipeline

1. Add the source to a manifest with canonical URL, publisher, access date and intended use.
2. Check actual reuse terms. Public readability does not imply unrestricted redistribution of tables, scans, translations, images or code.
3. Prefer downloadable datasets/files or documented APIs. Scrape public HTML only where permitted and needed.
4. Fetch into an immutable staging area using bounded requests, retry/backoff and checksums.
5. Preserve file version, exact pages/verses/table cells, locale, station, time convention and rounding.
6. Extract into a normalized candidate dataset. Keep raw evidence separate from reviewed rules.
7. Validate schema, duplicates, units, coverage and sample values. Human-review OCR-derived mathematical constants.
8. Promote atomically to a versioned dataset; retain the previous version for reproducibility and rollback.

JPL's API policy currently requires one request at a time, caching/reuse, backoff, an application-specific User-Agent and no direct embedding in websites. Use it for controlled server-side ingestion or validation rather than interactive browser calls. [S09]

Do not use authenticated/private or paywalled sources without access authorization. A source that cannot be reused can still be recorded as a bibliographic reference, while its corresponding asset remains unavailable.

### 10.4 Provenance and content governance

Every calculation records provider/library version, kernel checksum, time-model and timezone-data versions, resolved profile/rule-set version, input hash, applicable range, and limitations. Every explanatory rule records its source locator and review status.

Corrections create new rule versions and fixtures. A review queue distinguishes a numerical bug, a convention difference, a translation issue and a historical dispute. Do not change a formula merely to match a popular website without resolving which convention produced the disagreement.

Retain required credits for kernels, fonts, maps and textures. Per-artifact terms must be checked; “NASA data” is not a universal license label. NAIF publishes kernel/toolkit usage rules that the ingestion task must read. [S23]

## 11. Technical architecture

### 11.1 Recommended stack

| Layer | Choice | Reason |
|---|---|---|
| Application | React, TypeScript, Vite | One-page workspace and typed component contracts |
| 3D | Three.js, React Three Fiber, selected Drei helpers | Declarative integration with controlled low-level rendering |
| 2D and UI | SVG, accessible headless components, Tailwind/CSS tokens | Clear diagrams and usable fallback |
| Client state | Zustand; TanStack Query | Separate workspace state from remote numerical data |
| Language | i18next/react-i18next, reviewed Unicode fonts | Independent locale/script delivery |
| Service | Python, FastAPI, Pydantic | Astronomy ecosystem and typed HTTP contracts |
| Domain | Pure Python packages; Skyfield, NumPy/SciPy where useful | Deterministic reusable calculations and numerical solving |
| Local persistence | SQLite plus local preference storage | Low-friction development |
| Shared deployment | PostgreSQL; file/object storage for kernels/assets | Structured metadata and durable data artifacts |
| Cache/jobs | In-process bounded cache initially; Redis/worker only if needed | Avoid premature operational complexity |
| Verification | pytest/Hypothesis, Vitest, Playwright, axe plus manual review | Numerical properties and real user workflows |

This is a design recommendation, not a claim that the libraries implement all required calendar traditions. Pin compatible stable versions at implementation time. Do not build both a Node/Express and a Python service for the same numerical responsibility. A Node-only stack is possible, but would require a separate engine decision and validation plan.

FastAPI's OpenAPI/JSON Schema support makes a generated TypeScript client practical. Treat that generated contract as the integration boundary. [S22]

### 11.2 Modular monolith

Keep the initial service as one deployable application with separate modules:

| Module | Responsibility |
|---|---|
| `time_core` | BCE/CE, calendar notation, Julian Date, time-scale and clock adapters |
| `astronomy` | Provider interfaces, kernels, frames, vectors and apparent positions |
| `event_solver` | Angular thresholds, rise/set, extrema and interval queries |
| `panchanga` | Five-limb classification and local-day projections |
| `calendar_profiles` | Month/year naming, regional rules and profile resolution |
| `observances` | Declarative festival/muhūrta evaluation and decision traces |
| `historical_models` | Edition-specific reconstructed algorithms |
| `chronology` | Historical claim/scenario records and uncertainty handling |
| `time_cycles` | Rational unit graphs and symbolic cycle counts |
| `learning` | Glossary, syllabus mapping, lessons, scholar/instrument catalog |
| `api` | Validation, serialization, caching and HTTP errors |

Domain functions must run without FastAPI from a CLI and tests. Computed outputs remain language-neutral IDs and values; the presentation layer supplies locale-specific wording.

Suggested repository areas are `apps/web`, `services/api`, `packages/kala_core`, `content`, `profiles`, `data/manifests`, `data/fixtures`, `scripts`, and `docs/decisions`. Put small reviewed content and rule files in Git. Store large binary kernels outside ordinary source history, referenced by manifest and checksum.

### 11.3 Main data flow

The client submits time/place/profile choices. The API validates and resolves them, checks feature ranges, obtains astronomical events from the provider/domain layer, applies calendar and observance rules, and returns one immutable result envelope. The browser derives cards, 2D diagrams and 3D scenes from that envelope and bounded samples. Sources/content are loaded independently by stable IDs.

Define an immutable `calculationContextId`/hash covering the time interpretation, observer, provider/model versions and resolved profiles. Day, comparison and sky endpoints accept or derive and echo that context; each response has its own result ID. The client rejects responses with mismatched contexts. Keep a previous complete snapshot visible during loading with an explicit loading state; do not display a mixture of old and new results.

### 11.4 API contract

| Endpoint | Purpose | Required behavior |
|---|---|---|
| `GET /v1/capabilities` | Feature ranges, models, languages, statuses | Distinguish provider range from validated product range |
| `GET /v1/profiles` | Available named profiles | Include version, sources and review status |
| `POST /v1/profiles/resolve` | Resolve preset plus overrides | Return full config, hash and conflicts |
| `POST /v1/panchanga/day` | Calculate a civil date and/or sunrise day | Return all intervals, projections and provenance |
| `POST /v1/calendar/range` | Bounded month/year view | Explicit limits; reuse cached events |
| `POST /v1/compare` | Compare up to three profiles | Reuse shared computation and explain differences |
| `POST /v1/sky/samples` | Vectors/orientations for a bounded interval | Frame, units, interpolation policy and exact event anchors |
| `POST /v1/cycles/convert` | Traditional unit and hierarchy queries | Source model and rational/BigInt-safe output |
| `GET /v1/historical-scenarios` | Attributed scenario search | No unqualified event-date assertions |
| `GET /v1/content/{id}` | Glossary/lesson/source-linked content | Locale, fallback and review metadata |
| `GET /v1/sources/{id}` | Bibliography and provenance | Stable source/version identity |
| `POST /v1/jobs` | Later bulk exports/research queries | Bounded async execution; only add when needed |
| `GET /v1/jobs/{id}` | Later job status and result retrieval | Return queued/running/succeeded/failed/cancelled state and result/error reference |

Return structured errors such as `OUTSIDE_KERNEL_RANGE`, `OUTSIDE_VALIDATED_RANGE`, `TIME_BASIS_REQUIRED`, `PROFILE_CONFLICT`, `MISSING_RULE_SOURCE`, and `UNSUPPORTED_HISTORICAL_FRAME`. A normal polar absence is a result status, not necessarily a server error.

### 11.5 Illustrative modern request

The profile ID below is a proposed identifier, not an already validated preset.

```json
{
  "civilDate": {"year": 2026, "month": 12, "day": 7,
                "calendar": "gregorian"},
  "selectedInstant": {"kind": "utc", "iso": "2026-12-07T06:30:00Z"},
  "observer": {"latitudeDeg": 12.9716, "longitudeDeg": 77.5946,
               "elevationM": 920, "zoneId": "Asia/Kolkata"},
  "profile": {"id": "karnataka-amanta-drik", "version": "1.0.0"},
  "include": ["angas", "riseSet", "calendarLabels", "expandedSources"]
}
```

Observer defaults are illustrative city coordinates/elevation and must be editable and sourced before shipping. A historical request uses a discriminated `timeSpec` with astronomical year, calendar label, time basis, uncertainty and model choices rather than pretending to be a modern UTC string.

The requested day window and selected instant are separate fields. If no selected instant is supplied, return intervals and the sunrise projection only; never implicitly use server-now. Essential provenance and context/version identifiers are mandatory in every result. `include` only controls optional expanded details. Scene-sample requests echo the calculation context and declare their requested time window.

### 11.6 Core records

| Record | Essential fields |
|---|---|
| `SourceRecord` | ID, URL, publisher, title, edition/date, locator, checksum, rights status, review status |
| `SyllabusItem` | Topic, source pages, promised depth, linked features, coverage flags |
| `Observer` | Coordinates, elevation, horizon policy, clock basis, place source |
| `TimeSpec` | Civil/astronomical form, calendar, scale, timezone or local-time basis, uncertainty |
| `ResolvedProfile` | Provider, ayanāṃśa, sunrise, month/year/observance rules, versions, hash |
| `AstronomicalSnapshot` | Instant, frame, origin, units, vectors, angles, Earth orientation, metadata |
| `EventInterval` | Type, ordinal/name ID, start/end instants, source-model provenance |
| `PanchangaResult` | Result ID, requested window, complete intervals, active/sunrise projections, labels |
| `RuleTrace` | Inputs, predicates, candidate days, decisions, source locators |
| `HistoricalClaim` | Attributed title, proponent/tradition, proposed date/range, location, evidence status |
| `TimeScaleDefinition` | Text/edition/context, conversion kind (`fixed_ratio`, `event_defined`, `seasonal`), ratios/event links, epoch, symbolic scope |
| `TraditionalModel` | Epoch, constants, tables, corrections, meridian, supported outputs and fixtures |
| `ValidationFixture` | Independent reference, input, convention, expected output, tolerance, rationale |

### 11.7 Persistence, caching and operations

Cache computations by canonical time/window, observer parameters, resolved profile hash, provider/kernel, time-model and rule versions. Do not include UI locale in an otherwise language-neutral numerical cache key. Do not silently round coordinates for speed; any quantization needs a documented error budget.

Use anonymous local preferences first. Accounts become useful for syncing saved research scenarios, but are not a prerequisite. Avoid retaining precise personal location unless needed for a requested saved profile.

Deploy static frontend assets through a CDN and one containerized FastAPI service with read-only mounted kernels, a writable bounded cache, and PostgreSQL when sharing is required. Add a worker for long range computations only after the synchronous budget is exceeded. Log timings, result IDs, model versions and errors; avoid unnecessary personal input logging.

Protect source ingestion with an allowlist, URL validation, size limits and isolated processing. Sanitize imported Markdown/HTML and reject executable rule payloads. Set limits on date windows, sample counts, profiles per comparison and expensive batch requests. Back up authored content, source manifests and database records. Keep dataset promotion atomic.

## 12. Validation and quality gates

### 12.1 Numerical verification

Use independent reference fixtures with matched epoch, frame, apparent/geometric convention, station and rounding. JPL fixtures test astronomical transformations; PAC fixtures test selected published calendar conventions. Agreement between two programs using the same underlying kernel is a useful implementation check, not independent proof of the underlying physical model.

Proposed modern targets are ≤1 arcsecond disagreement for selected Sun/Moon angular fixtures after conventions are matched, and ≤1 second solver convergence for exact event brackets. These are engineering acceptance targets to validate over the released range. They must not be advertised as universal observational accuracy.

Published times rounded to a minute must be compared at their published precision and rule convention. A fixture must record why its tolerance is appropriate. Investigate discrepancies before widening it.

### 12.2 Required edge cases and invariants

| Area | Required cases |
|---|---|
| Time | BCE/CE boundary, astronomical year zero, Julian/Gregorian round trips, explicit reform/cutoff behavior |
| Local clocks | Half-hour timezone, DST gap/fold, day length changes, ancient local-time basis |
| Angles | 0°/360° wrap, every aṅga boundary, exact boundary ownership, no missing intervals |
| Daily labels | Before sunrise, post-midnight events, omitted/repeated sunrise tithi |
| Months | Adhika, kṣaya, amānta/pūrṇimānta naming, solar ingress near each regional cutoff |
| Eras | Each supported year boundary and elapsed/current convention |
| Visibility | No sunrise/no sunset, elevation/horizon convention, moonrise and parallax |
| Historical | Feature range checks, uncertain clock/date crossing boundaries, source-specific epoch |
| Profiles | No shared mutable state; explicit conflicts; reproducible hash and version replay |
| Language | Locale/script changes leave numerical output unchanged |
| Visuals | New/full/quarter Moon, equinox/solstice, correct bright limb, Sun/shadow relationship |

Property tests should include aṅga ordinal bounds; positive, ordered, nonoverlapping intervals; round-trip time conversions; tithi/karaṇa invariance under a common ayanāṃśa change; and stable results across presentation settings.

### 12.3 Experience verification

Test complete journeys with Playwright in declared Chromium, WebKit and Firefox builds, plus a separate check in actual current Safari on the M1 baseline. Playwright WebKit is not proof that the exact Safari release passed. Include keyboard-only use, text zoom, reduced motion, WebGL unavailable/context loss, and a screen-reader review of essential data. Automated accessibility scans complement manual checks.

Visual validation must compare numerical scene relationships, not just screenshots. A beautiful image can still have the Moon's bright side facing the wrong direction.

### 12.4 Proposed performance budgets

These are initial targets, not measurements. Reference laptop: MacBook Air M1, 1440 × 900 and 1280 × 720 test viewports. Specify browser version and a reproducible network/server profile in the report.

| Measure | Initial target |
|---|---|
| Usable first 2D workspace | ≤3 seconds on defined broadband profile |
| Initial application JS | ≤500 KiB gzip, excluding lazy 3D chunks/assets |
| Initial 3D scene assets | ≤5 MiB compressed; higher quality on demand |
| Main control response | ≤100 ms perceived response |
| Warm daily API | p95 ≤250 ms on declared server |
| Cold ordinary daily calculation | p95 ≤2 seconds on declared server |
| Standard interactive scene | ≥45 fps target; ≥30 fps low-power fallback |
| Idle canvas | No unnecessary continuous frame loop |
| Browser memory | Starting target ≤300 MiB for standard workspace |

Measure first, then adjust budgets with a documented reason. Backend batch work, historical kernels and high-resolution assets must not enter the first-screen critical path.

## 13. Implementation roadmap and staffing

### 13.1 Staged delivery

The following durations are estimates for one capable lead using coding agents and periodic domain review. They are not guarantees, and parallel work means milestone durations should not simply be summed.

| Milestone | Estimate | Work | Exit gate |
|---|---|---|---|
| M0 — Sources and contracts | 3–5 working days | Coverage map, source/rights register, engine decision, time/profile/API contracts, fixture design | No unresolved foundational model ambiguity concealed in code |
| M1 — Numerical core | 1–2 weeks | Time adapters, kernel loader, positions, event solver, five limbs, sunrise policy, CLI | Reproducible modern fixtures and boundary tests pass |
| M2 — Functional workspace | 1–2 weeks, overlaps M1 | Single-page shell, date/place controls, cards, timeline, inspector, 2D view | First complete live-data journey works with keyboard |
| M3 — Visual observatory | 1–2 weeks | Globe, phases, rays/angles, playback, sampled-data bridge, fallback | Visual relationships agree with numerical fixtures |
| M4 — Regional comparison | 1–3 weeks; minimal subset joins pilot | First two reviewed month-convention profiles and comparison for pilot; expand to 3–4 profiles, eras and observances in beta | Each enabled profile has sources and edge-case fixtures |
| M5 — History and time scales | 1–3 weeks | BCE input, historical provider capability, scenario registry, uncertainty and cycle graphs | Conditional historical scenes and symbolic/physical boundaries are explicit |
| M6 — Curriculum and languages | 2–4+ weeks | Math/instrument labs, full topic catalog, heritage cards, Kannada UI | Promised curriculum depth and linguistic review gates pass |
| M7 — Release hardening | About 1 week | Browser, accessibility, performance, reproducibility, deployment and documentation | Release evidence and known limitations are published |

Plan for a compelling modern pilot in **4–6 weeks**, a controlled-scope beta in **8–12 weeks**, and broader regional/historical/curriculum depth over **4–6 months or more**. Complete implementation of many historical astronomical schools is a continuing research program, not a credible single sprint promise.

### 13.2 Concrete release scope

**Pilot:** one documented modern primary profile, one comparison profile, all five limbs, rise/set, day timeline, bilingual-script glossary basics, globe/phases, 2D fallback, provenance and one gnomon lesson. Advertise the validated modern date range.

The pilot exit gate explicitly includes the minimal M4 work: first two reviewed profiles, their lunar-month naming rules and the comparison endpoint/UI. The remaining M4 profile/era/observance expansion can follow. Do not claim the comparison journey complete before that dependency is finished.

**Beta:** three or four fully reviewed regional profiles, a reviewed festival subset, source-specific time cycles, historical scenario infrastructure with validated selected windows, and polished English plus Kannada-script terminology. Full Kannada UI ships only when its workflows are complete.

**Curriculum release:** all supplied Unit 3 topics covered at the matrix's declared depth; broader math/yantra lessons; complete Kannada interface; further regional packs; at least one authentically reconstructed historical numerical method.

**Research expansion:** additional historical engines, community observance collections, large-scale star reconstruction, more languages and calendar traditions. Every extension repeats the source, fixture, review and range process.

### 13.3 Parallel work allocation

| Role | Responsibility | Inputs/dependencies |
|---|---|---|
| Lead/integration agent | Contracts, architecture decisions, merge sequencing, cross-system verification | Maintains source of truth and acceptance ledger |
| Astronomy agent | Time, provider adapters, event solving, numerical fixtures | Frozen time/frame contracts and sources |
| Calendar/content agent | Profile rules, observances, syllabus map, glossary, historical claims | Profile schema and domain review |
| Frontend/graphics agent | Workspace, timeline, 2D/3D scenes, accessibility and performance | Generated API client and snapshot fixtures |
| Astronomy/calendrical reviewer | Resolve conventions and accuracy/range assertions | Independent source passages and test results |
| Practice/language reviewers | Regional observances, Sanskrit/Kannada forms and translations | Traceable rule and content changes |

Coding agents can work in parallel after interfaces stabilize. Review expertise is the likely bottleneck as breadth grows. Obtain it early instead of waiting until every regional rule has already been coded.

### 13.4 Required resources

Use a development machine capable of running the frontend, Python service and local tests; an M1-class laptop for graphics acceptance; persistent storage sized for chosen kernels and source artifacts; a modest CPU server for initial deployment; and a source/asset catalog with rights information. No GPU backend is required for ordinary ephemeris and calendar calculations.

Reserve reviewer time for initial convention decisions, each regional profile, historical-model constants, and the Kannada/Sanskrit release. Budget discussions should follow a measured prototype and actual hosting/kernel choices rather than speculative infrastructure estimates.

## 14. Coding-agent execution procedure

### 14.1 First work session

1. Create the repository layout and record architecture decisions for provider, time representation, range policy, profiles and scripts/locales.
2. Import the attached notes into the private research workspace and map all syllabus IDs; do not republish the uploaded file by default.
3. Check the common-course syllabus match and record the result.
4. Research and register the exact kernel, software licenses, a baseline ayanāṃśa definition and one sunrise policy.
5. Define typed domain records and the OpenAPI contract before independent frontend/backend branches diverge.
6. Create a source-backed fixture set for ordinary days, angular boundaries and one local-day edge case.
7. Implement a CLI that produces real five-limb values and provenance for a declared modern date/place.
8. Expose the same result through FastAPI and connect the simplest frontend cards.

The first demo must use real calculations. Temporary mocks are acceptable only for isolated UI development and must be visibly flagged, excluded from accepted numerical demonstrations, and tracked for replacement.

### 14.2 Task completion contract

Every implementation task returns changed files, decisions, commands/checks performed, acceptance evidence, remaining limitations and the next unblocked task. Update the backlog with `todo`, `in_progress`, `blocked`, `review`, or `done`.

For a calculation feature, “done” requires a cited rule/model, pure implementation, range checks, meaningful tests and visible provenance. For a UI feature, it requires live integration, loading/error states, keyboard operation and a verified fallback where relevant. For a content pack, it requires source locators, rights status, review status and truthful coverage flags.

Do not broaden the stack or add authentication, billing, a social network, an AI chatbot or microservices unless a later requirement establishes the need. The requested deliverable is a coherent scientific/cultural explorer; the primary challenge is modelling and explanation.

### 14.3 Priority backlog clusters

The CSV contains concrete task IDs, dependencies and acceptance conditions. Execute these clusters in order:

1. **Research/contracts:** source inventory, coverage, time/profile/scene records and reference fixtures.
2. **Engine:** kernel/time adapters, frame transforms, events, five limbs, rise/set and day projections.
3. **Integration:** API envelopes, generated client, workspace shell, cards/timeline and inspector.
4. **Visualization:** coherent globe/phases, playback, numerical scene checks and 2D fallback.
5. **Traditions:** month rules, era rules, profile comparison and limited reviewed observances.
6. **History/cycles:** BCE support, scenario provenance, historical range/uncertainty, textual graphs.
7. **Curriculum/localization:** mathematics, instruments, heritage, reviewed scripts and Kannada UI.
8. **Release:** scientific review, accessibility, performance, reproducible deployment and coverage report.

### 14.4 Pasteable agent kickoff

> Build the Kāla single-page Panchāṅga and Indian astronomy application from the accompanying specification and backlog. Start with M0 and the modern numerical core, then complete the live-data journey from date/place selection to five-limb results, a tithi explanation, synchronized Sun–Moon geometry, and profile comparison. Use React/TypeScript/Three.js and Python/FastAPI with a standalone deterministic calculation package. Keep physical astronomy, calendar conventions, observance rules, historical claims, and symbolic time cycles separate and versioned. Research exact source conventions before encoding them. Never silently fabricate a missing algorithm, precise historical date, translation, or fixture. Expose unsupported features honestly. Continue through the ordered backlog, updating evidence and limitations, and keep the first deployment scope controlled. Use the full document for numerical, accessibility, language, provenance and acceptance requirements.

## 15. Risks, decisions, and release acceptance

### 15.1 Main risks and mitigations

| Risk | Consequence | Required response |
|---|---|---|
| Unbounded “universal” scope | Attractive but unfinished project | Maintain capability inventory and staged releases |
| Confusing conventions with numerical errors | Unexplained disagreements | Match station, frame, time and rule metadata before debugging |
| Unsupported historic precision | Misleading ancient local skies | Feature-specific ranges, explicit uncertainty and conditional scenarios |
| One global time-unit model | Incorrect cross-text conversions | Source-specific rational graphs |
| Hardcoded festival dates | Incorrect regional observances | Versioned rule traces and practitioner review |
| Visuals diverge from calculations | Scientifically wrong explanation | Shared immutable snapshots and numeric scene assertions |
| Unreviewed scraped content | Incorrect constants or reuse problems | Staging, source locators, rights metadata and review |
| Too much rendering on laptops | Slow startup and battery drain | Lazy loading, on-demand rendering and useful 2D mode |
| Incomplete language toggle | Mixed or misleading interface | Coverage tracking, reviewed terminology and explicit fallback |

### 15.2 Decisions that are already made in this plan

- One-page laptop workspace and English-first implementation.
- React/TypeScript/Three.js frontend and FastAPI/Python calculation service.
- A modular monolith with independently testable domain functions.
- Compute astronomy locally from versioned data; use reference scraping only for permitted ingestion/verification.
- Profile-based differences with comparison lanes.
- Separate interface locale, Sanskrit script and calendrical practice.
- Conditional historical reconstruction and symbolic cosmological visualization.
- Sources, tests and coverage status are part of the product.

### 15.3 Research decisions to close during implementation

Choose the exact kernel and dependency versions; the initial ayanāṃśa definition; the verified primary regional practice; the first observance rules; scholarly editions for historical methods; historical clock/precession/ΔT adapters; permitted visual assets; and the initial language reviewers. These do not require stopping the overall build: keep affected features draft while unaffected core work proceeds.

### 15.4 Release acceptance checklist

- Every visible calculation has a source/model, convention and reproducible version.
- The first complete journey works using live data and preserves synchronized time/place/profile.
- Supported date ranges and unavailable capabilities are exposed in the UI and API.
- Numerical, calendar, historical, visual and language invariants pass.
- Regional/festival differences have an explanation rather than an unexplained discrepancy.
- BCE inputs and ancient scenarios do not silently use modern IST or unsupported frame models.
- Sanskrit script changes do not alter numerical results; full-language toggles match their published coverage.
- Keyboard, text-only/2D, reduced-motion and screen-reader workflows are verified.
- Performance has been measured on the declared laptop/browser baseline.
- Source/asset rights, credits, deployment instructions and known limitations are documented.
- The coverage report distinguishes the shipped pilot, curriculum coverage and future research modules.

## 16. Sources and implementation references

These sources were inspected during planning on 7 December 2026. They support the cited facts and source selection; unlabelled architecture choices, budgets and schedules are proposals. Access does not by itself establish redistribution permission. Recheck mutable documentation and terms during implementation.

| ID | Source | Use |
|---|---|---|
| S01 | User-supplied *IKS Unit 3 Notes(1).pdf*, 46 pages | Curriculum anchor and page-level coverage; private attachment |
| S02 | [RVCE 2022-scheme fourth-year common-course syllabus](https://oldback.rvce.edu.in/sites/default/files/8.%20CY%20IV%20year_compressed.pdf), HS271TA, physical PDF p9 | Unit II/III corroboration; exact CSE edition still to verify |
| S03 | [IMD/PAC Rashtriya Panchang preface](https://packolkata.imd.gov.in/panchang/en/preface) | Published fields, scientific basis and languages |
| S04 | [IMD/PAC explanation](https://packolkata.imd.gov.in/panchang/en/explanation) | Aṅga definitions and explicit comparison conventions |
| S05 | [IMD/PAC regional calendars](https://packolkata.imd.gov.in/panchang/en/regional-calendars) | Regional inventory and differing month/year boundaries |
| S06 | [IMD/PAC chronological eras](https://packolkata.imd.gov.in/panchang/en/eras) | Era and sixty-year-cycle variants |
| S07 | [JPL planetary and lunar ephemerides](https://ssd.jpl.nasa.gov/planets/eph_export.html) | DE440/DE441 ranges, frames and data access |
| S08 | [JPL Horizons manual](https://ssd.jpl.nasa.gov/horizons/manual.html), long-term ephemerides and time conversion | Historical transforms, body ranges and ancient UT uncertainty |
| S09 | [JPL SSD API fair-use policy](https://ssd-api.jpl.nasa.gov/) | Bounded server-side ingestion requirements |
| S10 | [Swiss Ephemeris author documentation/licensing](https://www.astro.com/swisseph/swephinfo_e.htm) | Optional adapter licensing decision |
| S11 | [Skyfield documentation](https://rhodesmill.org/skyfield/) | Python astronomy foundation |
| S12 | [Skyfield almanac computation](https://rhodesmill.org/skyfield/almanac.html) | Rise/set, events, rounding and observer handling |
| S13 | [Takao Hayashi, The Units of Time in Ancient and Medieval India](https://doi.org/10.18732/H2HT0H), *History of Science in South Asia* 5.1 (2017), 1–116; [institutional full text](https://cahc.jainuniversity.ac.in/assets/cached_papers/rni/time-2015-haya-time-units-ancient-india.pdf) | Text-specific time-unit/cycle definitions and original-text locators |
| S14 | [React Three Fiber scaling performance](https://r3f.docs.pmnd.rs/advanced/scaling-performance) | Idle rendering, instancing, reuse and level of detail |
| S15 | [Three.js color management](https://threejs.org/manual/pages/color-management.html) | Coherent lighting/color pipeline |
| S16 | [W3C WCAG 2.2 hover/focus guidance](https://www.w3.org/WAI/WCAG22/Understanding/content-on-hover-or-focus.html) | Accessible explanatory interactions |
| S17 | [IANA timezone theory](https://data.iana.org/time-zones/theory.html) | Limits of historical civil-time reconstruction |
| S18 | [W3C language tags](https://www.w3.org/International/articles/language-tags/index.en.html) | Language/script separation |
| S19 | [S. K. Chatterjee, Indian Calendars](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/S0252921100105901), DOI 10.1017/S0252921100105901 | Calendar structures and regional rule differences; verify historical generalizations separately |
| S20 | [IMD/PAC tithi/nakshatra names table](https://packolkata.imd.gov.in/panchang/en/tithi-nakshatra) | Names and karaṇa table; orthographic review still required |
| S21 | [i18next fallback documentation](https://www.i18next.com/principles/fallback) | Locale/fallback implementation |
| S22 | [FastAPI features](https://fastapi.tiangolo.com/features/) | OpenAPI/JSON Schema integration |
| S23 | [NAIF rules](https://naif.jpl.nasa.gov/naif/rules.html) | Kernel/toolkit terms, attribution and redistribution review |
| S24 | [Skyfield license](https://github.com/skyfielders/python-skyfield/blob/master/LICENSE) | Dependency license record |

### Final direction

Build the coherent modern observatory first, with one fully specified calendar practice and a real comparison. Preserve the wider vision through strong module contracts, a source-backed coverage inventory and truthful capability labels. This makes the project useful early while providing a sound path toward the much broader Indian astronomical, mathematical and timekeeping collection envisioned here.

