# Publishing to the App Stores (AI, MCP, and skills)

Researched 10 Nov 2026 for Selah (`app.selahword.audio`). This page lists tools that exist and what they cannot do. It is not a promise that an agent can ship Selah to production review by itself.

Related issues: [#94](https://github.com/neiljaywarner/selah_prototype_audio_13sep2026/issues/94) (application id), [#194](https://github.com/neiljaywarner/selah_prototype_audio_13sep2026/issues/194) (Play Console pipeline), [#245](https://github.com/neiljaywarner/selah_prototype_audio_13sep2026/issues/245) (App Links), [#263](https://github.com/neiljaywarner/selah_prototype_audio_13sep2026/issues/263) (Play signing SHA-256).

## What is already true

- Android application id and iOS bundle id target `app.selahword.audio` (#94).
- Tester builds are debug-signed. Production `https://selahword.web.app/.well-known/assetlinks.json` currently lists only that debug certificate. App Links verify for those installs. A Play-signed install will not verify until the Play app-signing SHA-256 is added (#263).
- This Mac does not have Xcode installed, so a local `flutter build ios` cannot run here. Android release builds and Firebase App Distribution already work from this machine.
- There is no official Google Play MCP and no official Apple App Store Connect MCP. The servers below are community projects sitting on the official HTTP APIs.

## Official APIs and fastlane

These are the stable surfaces. An agent should call them through a lane or a CI job, not by inventing a console click-path.

| Piece | What it actually does | Source |
| --- | --- | --- |
| fastlane `supply` (`upload_to_play_store`) | Uploads an APK or AAB, listings, screenshots, and track assignments to Google Play. Google requires at least one binary to be uploaded in the Play Console by a human before `supply` can upload later builds. | [supply](https://docs.fastlane.tools/actions/supply/) |
| fastlane `deliver` (`upload_to_app_store`) | Uploads iOS metadata, screenshots, and a binary to App Store Connect, and can submit for review if you explicitly ask it to. | [deliver](https://docs.fastlane.tools/actions/deliver/) |
| fastlane `match` | Stores encrypted iOS certificates and profiles in a private git repo so CI can sign without a developer clicking Xcode. Needs `MATCH_PASSWORD` and an Apple account that can create the certs the first time. | [match](https://docs.fastlane.tools/actions/match/) |
| fastlane `pilot` | Uploads a build to TestFlight. | [pilot](https://docs.fastlane.tools/actions/pilot/) |
| fastlane `snapshot` and `screengrab` | Drive simulators or emulators and capture store screenshots. `frameit` puts them in device frames. | [snapshot](https://docs.fastlane.tools/actions/snapshot/), [screengrab](https://docs.fastlane.tools/actions/screengrab/) |
| Flutter + fastlane | Flutter's own continuous-delivery guide is the supported way to wrap `flutter build` in lanes. | [Flutter CD](https://docs.flutter.dev/deployment/cd), [fastlane Flutter](https://docs.fastlane.tools/getting-started/cross-platform/flutter/) |
| Google Play Developer Publishing API | Android Publisher API v3. Uploads bundles, assigns tracks (`internal`, `alpha`, `beta`, `production`), and edits listings inside a draft "edit" that does nothing until it is committed. Auth is a Google Cloud service account that a human invites in Play Console. | [Getting started](https://developers.google.com/android-publisher/getting_started), [API overview](https://developer.android.com/google/play/developer-api) |
| Play App Signing | Play re-signs the app users install. The SHA-256 on that certificate is not the upload key and not the debug key. | [Use Play App Signing](https://support.google.com/googleplay/android-developer/answer/9842756) |
| App Store Connect API | Apple's REST API for users, TestFlight, metadata, and review submissions. Auth is an API key (issuer id, key id, and a `.p8` file) created by an Account Holder or Admin. | [App Store Connect API](https://developer.apple.com/app-store-connect/api/) |
| Firebase App Distribution | Ships APKs to named testers before any store. fastlane has a first-party plugin. This is the right stepping stone, and Selah already uses it for `core-testers`. | [fastlane + App Distribution](https://firebase.google.com/docs/app-distribution/android/distribute-fastlane) |

## MCP servers an agent can actually install

None of these are published by Google or Apple. Treat them as wrappers. A wrapper with a production-track tool can submit a release if the credential you give it is allowed to.

| Server | Status as of this research | Link |
| --- | --- | --- |
| `lyderdev/fastlane-mcp-server` (also published as `fastlane-mcp` on PyPI) | Community. Exposes build, `match`, and metadata upload through `deliver` / `supply` / `snapshot`. Small project. | [GitHub](https://github.com/lyderdev/fastlane-mcp-server) |
| `pampas93/fastlane-mcp` | Community. Android tools include `android_upload_to_internal`, `android_upload_to_production`, and listing image upload. iOS tools include TestFlight and App Store upload. | [GitHub](https://github.com/pampas93/fastlane-mcp) |
| `silviosotelo/mobile-release-mcp` | Community. Flutter, fastlane, Shorebird, and store status in one server, including `beta_android` and `release_ios`. | [GitHub](https://github.com/silviosotelo/mobile-release-mcp) |
| `devinwang/google-play-developer-mcp` | Community. Large wrapper of Android Publisher API v3 (uploads, tracks, listings, reviews). Not an official Google server. | [GitHub](https://github.com/devinwang/google-play-developer-mcp) |
| `Jang-myoung-gyoon/google-play-mcp` | Community. Smaller: deploy to a track, promote, in-app products. | [GitHub](https://github.com/Jang-myoung-gyoon/google-play-mcp) |
| `lusky3/play-store-mcp` | Community. Deploy, promote, halt a rollout, listings, reviews. | [GitHub](https://github.com/lusky3/play-store-mcp) |
| `erayendes/app-store-connect-mcp` (Heimdall) | Community. Generated from Apple's OpenAPI spec. Runs locally and reads the key from the macOS Keychain. The project says it is not affiliated with Apple. | [GitHub](https://github.com/erayendes/app-store-connect-mcp) |
| `SardorbekR/appstore-connect-mcp` (`asc-mcp`) | Community. Generic client for the App Store Connect API, with a read-only mode. | [GitHub](https://github.com/SardorbekR/appstore-connect-mcp) |
| `JoshuaRileyDev/app-store-connect-mcp-server` | A widely starred community server. A November 2026 review says the owner archived it on 26 Feb 2026. Do not depend on an archived server. | [Review](https://www.rifty.ai/labs/app-store-connect-mcp) |

Cursor skills are instructions, not store credentials. A skill can tell an agent to run `fastlane supply` on the internal track and to stop before production. It cannot replace the Apple or Google account.

## CI that does not need Xcode on this Mac

- **Codemagic** builds Flutter on Codemagic's own Mac and Linux machines and can publish to Play and App Store Connect. The first Play binary still has to be uploaded by a person; later builds can go to a track you name. Docs: [Google Play](https://docs.codemagic.io/flutter-publishing/publishing-to-google-play/), [App Store Connect](https://docs.codemagic.io/flutter-publishing/publishing-to-app-store/). Prefer `track: internal` and do not enable "submit to App Store review" until Neil says so.
- **Xcode Cloud** builds Apple platforms only and can hand a build to TestFlight. It does not build the Android half of Selah. It can be set up from App Store Connect, so this Mac's missing Xcode does not by itself block a cloud iOS build, but the Apple Developer Program membership, the bundle id `app.selahword.audio`, and signing still have to exist. Docs: [Xcode Cloud](https://developer.apple.com/xcode-cloud/).
- **GitHub Actions** plus fastlane is the same idea if we would rather not add another vendor. The runner for iOS must be `macos-latest`. Android can be `ubuntu-latest`.

## What a human still has to do

An agent must not click through these, and no API key removes them.

- Create and pay for the Google Play developer account and the Apple Developer Program membership. Complete identity, tax, and banking.
- Turn on 2FA. Apple API keys are created by an Account Holder or Admin. Play service accounts are invited by a Play Console admin. See the [Play API getting-started](https://developers.google.com/android-publisher/getting_started) page.
- Upload the first Play binary by hand. `supply` refuses to be the first upload ([supply docs](https://docs.fastlane.tools/actions/supply/)).
- If the Play account is a **personal** account created after 13 November 2023, run a closed test with at least 12 testers opted in continuously for 14 days, then apply for production access. Organization accounts and older personal accounts are not under that particular rule. Source: [Play Console Help](https://support.google.com/googleplay/android-developer/answer/14151465). Google lowered the count from 20 to 12 in December 2024.
- Fill in Data safety (Play) and App Privacy details (Apple), content rating, ads declaration, and the store listing text. Those questionnaires are account-holder statements. Agents can draft the words. A person submits them.
- Create the Apple distribution certificate and the first provisioning profile. After that, `match` can replay them. This Mac cannot create them until Xcode, or a Codemagic Mac builder with an App Store Connect API key, is available.
- Accept App Review and Play policy rejections. No tool is allowed to argue with the reviewer on its own.

## Recommendation for Selah

1. Stay on Firebase App Distribution for testers. The script `scripts/distribute_android_release.sh` already targets the new Android app. Add the fastlane `firebase_app_distribution` plugin only when we want that script expressed as a lane. Do not give an agent a second set of credentials for the same job.
2. When Neil wants Play, add fastlane `supply` aimed at the **internal** track only, run from Codemagic or GitHub Actions. The service-account JSON stays in the CI secret store. The lane must not call production, and it must not commit the edit, unless the workflow was started by Neil for that track.
3. Do not install a Play or App Store MCP that has a production-upload tool until the credential is scoped to internal testing and the agent instructions say to stop and ask. A read-only App Store Connect key is fine later for "is the build processed?" A key that can submit for review is not.
4. iOS waits on an Apple Developer account plus either Codemagic or Xcode Cloud. Do not block Android on the missing local Xcode.
5. Screenshots: `screengrab` for Android once an emulator lane exists. `snapshot` for iOS only after a Mac builder exists. A person checks the frames before they are uploaded.
6. Never auto-submit to Play production or App Store review. The agent prepares the internal build and the draft listing. Neil submits.

## Risks

- A Play service-account JSON or an Apple `.p8` in the git repo is a release credential. They stay in CI secrets or the macOS Keychain.
- `match`'s git repo plus `MATCH_PASSWORD` is the signing identity. Losing the password means new certs.
- Community MCP servers change or get archived. Pin a commit. Prefer the official API through fastlane when the MCP and the lane disagree.
- A tool named `android_upload_to_production` or `release_ios` will do that if the model calls it. The default lane for Selah is internal or TestFlight, and production is a separate, explicit Neil approval.

## Fastlane vs GitHub Actions vs Codemagic and named scripts (rps, derry, merry, sip)

Follow-up research, 10 Nov 2026 (America/Chicago), for Selah's actual setup: solo Flutter, Android first, package `app.selahword.audio`, no Xcode on this Mac, already on GitHub and Firebase App Distribution, with AI agents in the loop. This section does not change the rules above. The first Play upload, developer accounts, store review, and production submit still need Neil.

### What each release tool actually is

These are different layers, not three interchangeable CI products. Fastlane is the automation library. GitHub Actions and Codemagic are places that can run a build.

| Tool | Role | What it realistically saves | What it still cannot do |
| --- | --- | --- | --- |
| [fastlane](https://docs.fastlane.tools/actions/supply/) | Open-source release script (Ruby). Latest gem observed: 2.241.2 (26 Oct 2026 on [RubyGems](https://rubygems.org/gems/fastlane/versions/2.241.2)). Actively maintained. | **Play:** `supply` / `upload_to_play_store` uploads an AAB/APK, listings, screenshots, changelogs, track (`internal` / `alpha` / `beta` / `production`), staged rollout, and track promotion. **iOS, once a Mac exists:** `match`, `gym`, `pilot`, and `deliver`, with [App Store Connect API keys](https://docs.fastlane.tools/app-store-connect-api/) so most lanes avoid Apple ID + 2FA. | It is not a CI host and does not give you a Mac. The first Play binary must still be uploaded by hand. There is no official fastlane MCP. The [AGENTS.md](https://github.com/fastlane/fastlane/pull/30334) added in Oct 2026 is for contributing to fastlane itself, not for shipping Selah. A [May 2025 request](https://github.com/fastlane/fastlane/discussions/29569) for an official MCP had no replies. Community wrappers such as [lyderdev/fastlane-mcp-server](https://github.com/lyderdev/fastlane-mcp-server) still need a local or CI fastlane install (and a Mac for iOS). |
| [GitHub Actions](https://docs.github.com/en/billing/reference/actions-runner-pricing) | CI already in this repo. Official [GitHub MCP](https://github.com/github/github-mcp-server/) can list workflows and runs, read logs, and trigger, rerun, or cancel a `workflow_dispatch` job. | Android release builds and `fastlane supply` can run on Linux at $0.006/min. Included compute on GitHub Free is [$12/month](https://docs.github.com/en/billing/reference/product-usage-included) (about 2,000 Linux minutes, or about 193 standard macOS minutes at $0.062/min). An agent can start a workflow and read the result without a store MCP. | It does not talk to Play or App Store Connect by itself. iOS still needs a `macos-latest` runner and signing setup you maintain. macOS minutes are expensive compared with Linux. |
| [Codemagic](https://codemagic.io/pricing/) | Flutter-first cloud build farm. Official [REST API](https://docs.codemagic.io/rest-api/codemagic-rest-api/) and [codemagic-cli-tools](https://docs.codemagic.io/knowledge-codemagic/codemagic-cli-tools/) can publish to Play and App Store Connect without fastlane. Free plan: 500 macOS M2 minutes/month, then $0.095/min (M4 $0.114; Linux/Windows $0.045). | A Mac in the cloud. [Automatic iOS signing](https://docs.codemagic.io/flutter-code-signing/ios-code-signing/) can create certs and profiles from an App Store Connect API key without a local Xcode install. Play and TestFlight/App Store publish can be configured in `codemagic.yaml` or the Flutter workflow editor. | **No official MCP** was found on Codemagic's site. Community servers such as [musictechlab/mcp-codemagic](https://github.com/musictechlab/mcp-codemagic) wrap the REST API (a 10 Jun 2026 post says they built it because no official server existed). The first Play upload is still manual, same as fastlane. |

There is still no official Google Play MCP ([open request](https://github.com/google/mcp/issues/18) on google/mcp, created 21 Jan 2026) and no official App Store Connect MCP. Apple's documented MCP path is [Xcode mcpbridge](https://developer.apple.com/documentation/xcode/giving-external-agents-access-to-xcode), not the App Store Connect API.

### Recommendation for this stack

1. Keep Firebase App Distribution for testers. Do not add Codemagic only to get an MCP; GitHub already has an official one that can trigger and inspect builds.
2. When Neil approves a Play internal upload: run fastlane `supply` from GitHub Actions on Linux, internal track only, credentials in Actions secrets. Same first-upload and "never production unless Neil starts that workflow" rules as the section above.
3. When iOS is actually in scope: use Codemagic (or accept GitHub Actions macOS cost) for signing and IPA builds. Fastlane's iOS lanes are still useful *inside* that Mac builder; they cannot run on this machine today.
4. For named local/CI scripts, prefer `sip` over unmaintained `derry`. Tracked in [#266](https://github.com/neiljaywarner/selah_prototype_audio_13sep2026/issues/266). `rps` is a fine shortcut if we only want `rps test` / `rps build android`. `sip` is the one built for agents (`sip mcp`, `sip ai`, `--json`). Skip [Melos](https://pub.dev/packages/melos) until this repo is a monorepo.

### Named script runners (not store publishers)

`rps` is Run Pubspec Scripts. `derry` is the older Dart npm-scripts analogue, not a more agentic release tool. Dates below are pub.dev publish times, converted to America/Chicago.

| Package | Latest observed | Published | Notes |
| --- | --- | --- | --- |
| [rps](https://pub.dev/packages/rps) | 0.10.1 | 13 Apr 2026, 5:10 AM America/Chicago | Scripts in `pubspec.yaml` or `rps.yaml`. Nesting (`rps build android`), `$before` / `$after` hooks, platform keys (`$windows` / `$linux` / `$macos` / `$default`), positional `${0}`. Useful, but no MCP or agent skills were found. Maintenance is bursty (0.9.1 was 2 Oct 2024, then an 18-month gap). |
| [derry](https://pub.dev/packages/derry) | 1.5.0 | 4 Feb 2023, 1:38 PM America/Chicago | **Unmaintained.** Scripts in `pubspec.yaml` or `derry.yaml`, list commands, name-based `pre*` / `post*` hooks, `$` references. Not more agentic than rps. Do not adopt it. |
| [merry](https://pub.dev/packages/merry) | 2.5.0 | 10 Oct 2026, 4:23 AM America/Chicago | Maintained fork of derry. Same script format; CLI is `merry`. Adds platform keys, positional args, workdirs, aliases, and VS Code task export. Use this only if we specifically want derry syntax. |
| [sip_cli](https://pub.dev/packages/sip_cli) | 0.20.1 | 3 Nov 2026, 2:37 PM America/Chicago | The agent-safe option. `sip mcp` exposes `list_scripts`, `dry_run`, `run_script` (declared scripts only; the tool is marked destructive), and `validate`. `sip ai cursor` / `sip ai agents` write assistant reference files. `--json` on list, dry-run, test, and validate. Proposed for Selah (test, analyze, Android apk/appbundle, Maestro, Firebase **preview** deploy — never production). |
| [melos](https://pub.dev/packages/melos) | 8.10.1 | 6 Nov 2026, 6:54 AM America/Chicago | Monorepo tool with `melos run`. Overkill for a single-app repo. |

### Sources for this follow-up

- [fastlane supply](https://docs.fastlane.tools/actions/supply/), [App Store Connect API keys](https://docs.fastlane.tools/app-store-connect-api/), [RubyGems 2.241.2](https://rubygems.org/gems/fastlane/versions/2.241.2), [AGENTS.md PR](https://github.com/fastlane/fastlane/pull/30334), [MCP idea thread](https://github.com/fastlane/fastlane/discussions/29569)
- [GitHub Actions runner pricing](https://docs.github.com/en/billing/reference/actions-runner-pricing), [included usage](https://docs.github.com/en/billing/reference/product-usage-included), [github-mcp-server](https://github.com/github/github-mcp-server/)
- [Codemagic pricing](https://codemagic.io/pricing/), [REST API](https://docs.codemagic.io/rest-api/codemagic-rest-api/), [CLI tools](https://docs.codemagic.io/knowledge-codemagic/codemagic-cli-tools/), [iOS signing](https://docs.codemagic.io/flutter-code-signing/ios-code-signing/), [Play publishing](https://docs.codemagic.io/flutter-publishing/publishing-to-google-play/)
- [google/mcp#18](https://github.com/google/mcp/issues/18), [Apple App Store Connect API](https://developer.apple.com/app-store-connect/api/), [Xcode mcpbridge](https://developer.apple.com/documentation/xcode/giving-external-agents-access-to-xcode)
- [rps](https://pub.dev/packages/rps), [derry](https://pub.dev/packages/derry), [merry](https://pub.dev/packages/merry), [sip_cli](https://pub.dev/packages/sip_cli), [melos](https://pub.dev/packages/melos)
