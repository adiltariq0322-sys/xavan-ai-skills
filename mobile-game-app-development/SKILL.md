# Mobile Game and App Development (Adil)

Use when: Adil asks to learn, build, debug or plan a mobile app or mobile game,
Flutter/Dart code, or DigiSkills Mobile Game lessons (MGD401 style). Flutter + Dart
cross-platform apps and 2D games: widgets, navigation, Riverpod state,
SharedPreferences/Sqflite, REST APIs, Firebase Auth/Firestore, Google Maps, Gemini
AI features, emulator testing, Play Store/App Store publishing.
Production standard (updated 2026-12-20): every client/portfolio app is built
optimized and production-ready — architecture, performance budget, security,
tests, CI and release gate below. Learning projects may skip gates only when
Adil explicitly says "sirf practice hai".
**Never attempt his quiz/exam for him** — open page, explain, he answers himself.

Source course: DigiSkills MGD401 (12 weeks). Live-session topics seen: Responsive UI,
Randomizer App, Navigation, SharedPreferences, Sqflite, Local Database.
Emulator test/debug is core.

## How to teach Adil
- Simple Roman Urdu/English, one step at a time. He prefers VS Code.
- Learn by building: every concept ends in a small runnable app/game.
- Save lesson summaries he sends if asked.

## Learning path (in order)
1. Dart basics: variables, functions, OOP, collections, async/await, null safety.
2. Flutter setup: SDK, VS Code extensions, Android emulator, flutter doctor, hot reload.
3. Widgets: Stateless vs Stateful, MaterialApp, Scaffold, Container, Row/Column, ListView, Stack.
4. Layouts + responsive UI: Expanded, Flexible, MediaQuery, LayoutBuilder.
5. Navigation: Navigator push/pop, named routes, passing data, bottom nav, tabs.
6. Forms + validation, TextField, buttons, snackbars, dialogs.
7. State: setState first, then Riverpod (providers, notifiers).
8. Local storage: SharedPreferences (small key-value), Sqflite (CRUD, tables, queries).
9. REST APIs: http package, JSON parsing, model classes, loading/error states.
10. Firebase: Auth (email/Google), Firestore CRUD, security rules basics.
11. Maps: google_maps_flutter, markers, current location, permissions.
12. AI feature: Gemini API chatbot in app (keys server-side/proxy, never hardcode secret in release).
13. Games: game loop Ticker/CustomPainter, sprites, collision, score, sound; Flame for 2D.
    Unity only if 3D/heavy game needed — say so plainly.
14. Testing: emulator + real device, debug console, breakpoints, profile mode.
15. Publish: icon, signing key, AAB, Play Console listing, privacy policy.
    iOS needs Mac + Apple account — flag cost, Adil free-only rule.

## Build workflow (every app/game)
- One-line goal + screens list. Smallest playable/usable version first.
- `flutter create app_name`; practice apps: lib/screens, lib/widgets, lib/models,
  lib/services. Production/client apps: feature-first structure (see below).
- UI first with dummy data, then state, then storage/API/Firebase.
- Run on emulator after each step; fix errors from first red line, not guesses.
- Test: empty state, no internet, wrong input, small screen, back button.
- Release: `flutter build apk --release` / `flutter build appbundle`.
- Portfolio: screenshots, demo video, GitHub README — only true features.

## Starter projects (portfolio order)
1. Randomizer / dice app — state + animation.
2. Todo app with Sqflite CRUD.
3. Weather/notes app with REST API + SharedPreferences.
4. Chat app with Firebase Auth + Firestore.
5. 2D game: tap/catch or snake with Flame — score, levels, game over, restart.
6. AI chatbot app (Gemini) — ties to Adil's AI Engineer profile.

## Rules
- Free tools only; never buy Play/App Store accounts, ads, or assets without Adil's yes.
- No copied game assets/music; own/free-license assets with credit.
- Monetization (ads/IAP) only after app works; explain AdMob/policy plainly first.
- Never claim published/earning without store receipt.

## Production architecture (client/portfolio apps)
- Feature-first folders, har feature apna ghar:
  ```
  lib/
    main_dev.dart / main_staging.dart / main_prod.dart   (entry points)
    app/            (MaterialApp, router, theme)
    core/           (errors, logging, utils, constants, network client)
    features/
      auth/  data/ (repository impl, DTOs)  domain/ (models, repo interface)
             presentation/ (screens, widgets, Riverpod providers/notifiers)
      home/  ...same shape
    shared/         (reusable widgets used by 2+ features)
  ```
- Riverpod is the state standard: providers for dependencies, Notifier/
  AsyncNotifier for screen state. UI kabhi direct API/DB call nahi karegi.
- Repository pattern: screen → provider/notifier → repository (interface) →
  data source (REST/Firebase/Sqflite). Data source badalna ho to UI nahi badalti.
  Models immutable; DTO (API JSON) aur domain model alag jab shape mukhtalif ho.
- Flavors/environments: dev / staging / prod alag entry point + alag Firebase
  project/API base URL. Config `--dart-define=API_URL=...` se, code mein hardcode nahi.
- **No secrets in app, kabhi nahi:** API keys, tokens, private keys app binary se
  nikal sakti hain. Secret wala kaam server/proxy par (Cloud Function, apna backend).
  `--dart-define` sirf non-secret config ke liye hai, secret ke liye nahi.
- Routing: go_router (deep links, typed routes, auth redirect guard) production mein;
  Navigator push/pop sirf chhoti practice apps mein.
- Dependency rule: naya package add karne se pehle pub.dev par maintenance, likes,
  last publish aur license check karo; dead package production mein nahi.

## Performance optimization (optimized app ka matlab)
Frame budget: **16ms per frame (60fps)** — is se zyada = jank, user ko rukawat mehsoos.
- `const` constructors har jagah jahan mumkin; widget chhota rakho taake rebuild chhota ho.
- Rebuild minimization: `Consumer` sirf usi hisse par jo badalta hai;
  `ref.watch(provider.select((s) => s.field))` se sirf zaroori field suno.
  Poori screen watch karna mana hai jab ek field chahiye.
- Lists: hamesha `ListView.builder` / `GridView.builder` (lazy), kabhi
  `Column(children: items.map(...))` lambi list ke liye nahi. `itemExtent`/
  `prototypeItem` jab height fix ho. Pagination: page size 20–50, scroll end par
  next page, loading footer.
- Images: `cached_network_image`, server par resize/compress (WebP), `cacheWidth`
  display size ke barabar, placeholder + error widget. Full-size photo thumbnail
  mein load karna sab se aam performance ghalti hai.
- Lazy loading: heavy screen/feature `deferred` import; data sirf tab load jab
  screen khule, app start par sab kuch nahi.
- Startup time: `main()` halka rakho — sirf zaroori init await karo, baqi
  first frame ke baad. Splash ke peeche lamba kaam chhupana hal nahi hai.
- Measure, guess nahi: profile mode (`flutter run --profile`) real device par,
  DevTools Performance/Timeline se jank frames dhoondo, Memory tab se leak check.
  Debug mode ki speed par kabhi faisla nahi — debug hamesha slow hota hai.
- App size: AAB (Play per-device split khud karta hai); APK dena ho to
  `--split-per-abi`; `--tree-shake-icons` default on rakho; unused assets/fonts
  hatao; badi images compress karo. Size budget neeche checklist mein hai.
- Animations: `AnimatedBuilder`/`ValueListenableBuilder` se sirf animated hissa
  rebuild; `Opacity` ki jagah `FadeTransition`, clipping kam se kam.
- Dispose har controller/subscription/timer `dispose()` mein — leak = slow app.

### Performance budget (production gate numbers)
- Cold start (tap → pehla usable frame): **< 2.5s** mid-range Android par.
- Scrolling/list: 60fps, profile mode mein jank frames **< 5%**.
- App download size (AAB se per-device): **< 30MB** target, 50MB se upar wajah likho.
- Memory: aam istemal mein **< 250MB**, screens band karne par wapas neeche aaye.
- API screen load: skeleton/loading **< 300ms** mein dikhe, data timeout 15s par error state.
Budget miss ho to pehle profile karo, phir fix — andaza laga kar optimize nahi karna.

## Code quality
- `analysis_options.yaml`: `flutter_lints` (ya very_good_analysis) on, warnings
  ko error samjho. `flutter analyze` clean hue baghair merge/release nahi.
- Null safety strict: `!` force-unwrap sirf wahan jahan guarantee likhi ho;
  `dynamic` sirf JSON boundary par, andar typed models.
- Error handling: har failure typed — `Result<T, Failure>` / sealed failure
  classes (NetworkFailure, AuthFailure, ValidationFailure...). UI ko raw
  exception ya English stack trace kabhi nahi dikhana; user ko saaf Roman
  Urdu/English message + retry button.
- Logging: `logger` package, levels (debug/info/warning/error); release build
  mein debug logs band; personal data (password, token, CNIC, phone) log mein kabhi nahi.
- Crash reporting: Firebase Crashlytics ya Sentry (free tier) har production
  app mein — client ko pata chalne se pehle Adil ko crash pata chale.
- Tests, teen level:
  - Unit: models, repositories (fake data source), notifiers, validators.
  - Widget: har screen ke loading/empty/error/data states render hon.
  - Integration: ek golden path (login → main kaam → logout) `integration_test`.
  Coverage ka number maqsad nahi; paisa/waqt wala flow (order, fee, booking)
  hamesha test ke andar ho.
- CI: GitHub Actions har push par `flutter analyze` + `flutter test` +
  debug build; red CI = merge nahi. Release build CI se, haath se nahi,
  taake "meri machine par chalta tha" wala masla khatam ho.
- Git: chhote commits, matlab wala message; `pubspec.lock` commit karo
  (neeche version pin dekho); `.env`/keystore kabhi commit nahi.

## Version pinning
- Har project ke README mein likho: `flutter --version` aur `dart --version`
  ka output, tareekh ke sath. Package tootay to pata chale kis version par bana tha.
- `pubspec.yaml` mein SDK constraint pin (`sdk: ^3.x.x`), dependencies caret
  range mein; `pubspec.lock` hamesha commit — client app mein exact versions lock.
- Flutter upgrade: pehle branch par, analyze + test + profile check, phir main.
  Release se ek din pehle SDK upgrade kabhi nahi.

## Security (production)
- Tokens/passwords: `flutter_secure_storage` (Keychain/Keystore) — **SharedPreferences
  mein token kabhi nahi**, wo plain text hai. SharedPreferences sirf theme/language
  jaisi ghair-hassas settings ke liye.
- API keys server proxy par (upar architecture dekho); Firebase web config app
  mein theek hai, asal hifazat Firestore/Storage **security rules** hain:
  har user sirf apna data parhe/likhe, rules test karke deploy karo,
  "allow read, write: if true" production mein kabhi nahi.
- Input validation dono taraf: app mein (UX ke liye) aur server/rules mein
  (hifazat ke liye). Client-side check akela kabhi kaafi nahi.
- Release build: `--obfuscate --split-debug-info=build/debug-info` — debug-info
  folder mehfooz rakho, crash report parhne ke liye chahiye hoga.
- Certificate pinning: sirf tab jab client ka apna backend ho aur certificate
  rotation ka plan ho; ghalat pinning = app band. Aam client app mein HTTPS +
  server rules kaafi hain, pinning ka waada soch kar karo.
- Permissions kam se kam: jo permission chahiye sirf wahi maango, wajah ke sath,
  istemal ke waqt maango (app khulte hi saari permissions nahi).
- Personal data: jo data zaroori nahi wo collect hi nahi; delete-account ka
  raasta app ke andar (Play ki shart hai jab account banta ho).

## UX production standard (har screen)
Har data wali screen ke **chaar states lazmi**: loading (skeleton/spinner),
empty (saaf paigham + agla action), error (wajah + retry), offline
(cached data ya saaf notice). Sirf "data aa gaya" wali screen production nahi hai.
- Responsive: chhota phone (360dp) se tablet tak, overflow kabhi nahi;
  `LayoutBuilder`/breakpoints, fixed pixel heights se bacho.
- Accessibility: `Semantics` labels icon buttons par, text scaling 1.3x par
  layout na tootay, touch target kam az kam 48dp, rang ka contrast kaafi ho.
- Dark mode: ThemeData light + dark dono, rang hardcode nahi — color scheme se.
- Localization: strings code mein bikhri hui nahi; EN + UR (Roman/Urdu script
  client ke hisab se) `flutter_localizations`/ARB ya easy_localization se.
  RTL layout Urdu script ke sath test karo.
- Splash + adaptive icon: har production app mein, client ki branding ke sath;
  default Flutter icon ke sath release kabhi nahi.
- Forms: keyboard type sahi (phone/email/number), autofill hints, error field
  ke neeche wahi jagah, submit par loading state aur double-tap guard.

## Release production
- Signing key: keystore banao, **do jagah backup** (password manager + alag drive).
  Key kho gayi to Play par app update hamesha ke liye band — ye baat client ko
  likh kar do. Play App Signing on rakho.
- Versioning: `version: 1.2.0+5` — naam user ke liye, `+build` har upload par barhao.
- Build: `flutter build appbundle --release --obfuscate --split-debug-info=...`
  Play ke liye AAB; direct APK sirf demo/testing ke liye.
- Play Console: data safety form sach ke sath, privacy policy ka live URL,
  target API level current, store listing (icon, feature graphic, screenshots
  asal app ke, short/full description). Jhooti screenshot/daawa kabhi nahi.
- Staged rollout: pehle internal testing track → 10% → 50% → 100%, har step par
  Crashlytics dekho. Seedha 100% release client app par nahi.
- iOS: Mac + Apple Developer account ($99/year) chahiye — cost pehle din batao,
  Adil free-only rule; client chahe to account client ke naam par.
- Release notes har version ke, Roman Urdu/English client ke hisab se.

## Client delivery — Xavan Flutter apps bechta hai
- Discovery pehle, code baad mein: client ka masla, users kon, screens list,
  data kahan rahega (Firebase/backend), offline chahiye ya nahi — likh kar sign-off.
- Screens list + features sign-off ke baad hi build; beech mein naya feature =
  naya estimate, muft mein scope nahi barhta.
- Demo: pehle chalne wala APK/TestFlight-style link ya video demo, asal data ke
  sath nahi — sample data saaf labelled. Client ko har milestone par dikhao,
  aakhir mein surprise nahi.
- Pricing: Flutter app ki **koi price abhi set nahi hai — invent mat karo.**
  Price Adil tay karega; tab tak estimate screens/backend/maintenance par banao
  aur Adil se confirm karke bhejo.
- Play/App Store account **client ke naam par** (uski app, uska account);
  Adil ko developer access mile. Account Adil ke naam par rakhna client ko bandhna hai.
- Handover docs: README (setup, versions, flavors), signing key handover likhit,
  Firebase/backend access list, privacy policy, "masla ho to kya karein" ek page.
- Maintenance: launch ke baad ka plan pehle din tay — crash monitoring, chhoti
  fixes, OS/API updates; muft hamesha-wali support ka waada kabhi nahi.

## School system — future Flutter app note
Smart School Management System abhi web par hai (azeem-school-system.vercel.app).
Flutter app bane to wahi backend/API istemal hoga, naya data model nahi:
- Parent app: parent sirf **apne bachay** ka data dekhega — school + guardian
  mobile + roll number + password/first code wala maujooda model; doosre bachon
  ke tabs dikhenge hi nahi.
- Owner view: sirf counts aur dates, kabhi bachay ka naam/mobile/fee nahi.
- Principal app: sirf apna school.
Ye teen rules app mein bhi utne hi sakht hain jitne web par — privacy test
(doosre parent ke account se login karke) release gate ka hissa hai.

## Production checklist — "ready hai" kehne se pehle gate
Sab tick hon tab hi app production-ready kahlayegi; ek bhi reh jaye to
Adil ko saaf batao konsa reh gaya, "ho gaya" nahi kehna.
- [ ] Feature-first structure, Riverpod, repository pattern; UI direct API/DB nahi
- [ ] dev/staging/prod flavors; koi secret app ke andar nahi
- [ ] `flutter analyze` clean; lints on; `!` force-unwrap justified
- [ ] Har screen: loading / empty / error / offline states maujood aur test hue
- [ ] Performance budget pass (startup <2.5s, jank <5%, size <30MB target)
      profile mode, asal device par napaa hua
- [ ] Lists builder + pagination; images cached/resized; const/rebuild audit
- [ ] Tokens secure storage mein; Firestore rules test hue; permissions kam se kam
- [ ] Crashlytics/Sentry live; release logs mein personal data nahi
- [ ] Unit + widget tests green; ek integration golden path; CI green
- [ ] Responsive 360dp–tablet, dark mode, text scaling 1.3x, semantics labels
- [ ] EN/UR localization (client ke hisab se), RTL test agar Urdu script hai
- [ ] Adaptive icon + splash client branding ke sath
- [ ] Signing key do jagah backup; version/build number sahi; AAB obfuscated
- [ ] Play data safety + privacy policy URL live; listing asal screenshots
- [ ] Internal track par test, phir staged rollout ka plan
- [ ] README mein flutter/dart versions; pubspec.lock committed
- [ ] Handover docs tayyar (client app ho to); maintenance plan tay

## DigiSkills lecture outline (124 topics)
Flutter/Dart, widgets, navigation, forms, ListView/GridView, animations, permissions,
REST/JSON, SharedPreferences, Sqflite CRUD, Firebase Auth/Firestore, Maps, Riverpod,
Flame Engine shooting game, Play Store publish, Git/GitHub, freelancing, portfolio.

## WsCube Flutter series — complete outcomes (transcripts verified 20 Dec 2026)
All 5 Hindi auto-transcripts fetched via yt-dlp and read/sampled; English subs
rate-limited (429). Outcomes from transcript + chapters, not copied text.

### Part 1 — Setup & first app (92h2XcvZ-vM)
Cross-platform value, Flutter vs React Native/Kotlin, SDK + PATH (Windows),
flutter doctor fixes, Android Studio/SDK, VS Code extensions, Xcode (Mac),
create/run first project, folder structure, emulator/physical device.
Pattern: `flutter create app_name`, `flutter doctor -v`, `flutter run`,
`void main() => runApp(const MyApp());`
Check: app runs on emulator, hot reload works, doctor clean for target platform.

### Part 2 — Dart complete (NftHOCT04Pk)
Variables/types, operators, functions/params/return, conditionals/loops,
null safety (?, !, ??, late), List/Map/Set + spread ..., OOP class/object,
polymorphism, inheritance, @override, abstract, mixins, encapsulation
(private _field, getter/setter), higher-order functions, arrow =>.
Patterns: typed over dynamic; named/required params; null-safe defaults;
model class with toMap/fromMap ready for DB/API.
Check: write small Dart programs without looking; explain scope, return vs print.

### Part 3 — Widgets core (YzXokQUNcoM)
Everything is a widget; widget tree; hot reload vs restart; Stateless vs Stateful;
Text/RichText, Google Fonts; Align/Center, Container/SizedBox, BoxDecoration,
Card; Padding/constraints; Row/Column, Wrap, ScrollView, Expanded/Flexible/Spacer;
Stack/Positioned; Image, CircleAvatar/ClipRRect; profile card; buttons,
GestureDetector/InkWell; TextField + controllers.
Patterns: MaterialApp > Scaffold; extract widgets, const constructors;
dispose controllers; constraints go down, sizes go up — fix overflow with
Expanded/ScrollView, never guess.
Check: profile card + login form from scratch, responsive small screen.

### Part 4 — Controls, lists, navigation, real UI (BhsOBI08-rw)
Radio, Checkbox, Switch, Dropdown, Slider with state; Colors/hex;
ListView vs Column vs ScrollView; GridView; Navigation push/pop, named routes,
arguments; Splash; custom widgets with data; list–detail UI; Hero animation.
Patterns: single source of truth for selected value; typed route arguments,
not dynamic maps; Hero tag unique per item.
Check: list → detail app, splash, Hero, back button correct.

### Part 5 — Theming, storage, Notes App (XUtowbnaN3k)
ThemeData/color scheme/text theme in one place; SharedPreferences small key-value;
SQLite setup, create/insert/fetch/update/delete; Notes App UI + CRUD.
Patterns: DB helper singleton, open once; toMap/fromMap;
where: 'id = ?', whereArgs: [id] — never string-interpolate SQL;
refresh list after write; SharedPreferences small data only, SQLite structured/many.
Check: Notes add/edit/delete/search, data survives restart.

### Combined mastery checklist (all 5)
- [ ] Setup from zero on Windows, doctor clean, emulator runs
- [ ] Dart OOP + null safety + collections fluent
- [ ] Any UI screen from widgets, no overflow, responsive
- [ ] Forms/controls with validation and state
- [ ] List/Grid + navigation + arguments + Hero
- [ ] Theme/design system app-wide
- [ ] SharedPreferences + SQLite CRUD + Notes app on GitHub
Next after series: REST API, Firebase Auth/Firestore, Riverpod, Maps, Flame game
(DigiSkills weeks 4–9).
