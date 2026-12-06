# Changelog

## [1.6.0](https://github.com/amar-tya/ishari-app/compare/v1.5.2...v1.6.0) (2026-12-06)


### Features

* **auth:** persist guest mode across restarts ([#56](https://github.com/amar-tya/ishari-app/issues/56)) ([b51205c](https://github.com/amar-tya/ishari-app/commit/b51205cdf0c60c4c68f818ff20f1eab4e9413968)), closes [#34](https://github.com/amar-tya/ishari-app/issues/34)
* **push:** ask for notification permission in context and push on tap ([#52](https://github.com/amar-tya/ishari-app/issues/52)) ([03c41f9](https://github.com/amar-tya/ishari-app/commit/03c41f95a5b19dd95008781700fb6146e9144ab2)), closes [#39](https://github.com/amar-tya/ishari-app/issues/39)


### Bug Fixes

* **auth:** follow the Supabase session and make sign-out reliable ([#54](https://github.com/amar-tya/ishari-app/issues/54)) ([aa07d65](https://github.com/amar-tya/ishari-app/commit/aa07d654e642c42ccff974e406dd230970a98068)), closes [#33](https://github.com/amar-tya/ishari-app/issues/33)
* **bookmark:** stop toggle race and tolerate bad bookmark rows ([#47](https://github.com/amar-tya/ishari-app/issues/47)) ([7d34e5b](https://github.com/amar-tya/ishari-app/commit/7d34e5bd3acfddc4da76f4bd4023cf05b4d09233)), closes [#35](https://github.com/amar-tya/ishari-app/issues/35)
* **ci:** require release signing and upload Dart symbols to Sentry ([#51](https://github.com/amar-tya/ishari-app/issues/51)) ([f8e8333](https://github.com/amar-tya/ishari-app/commit/f8e8333eb517669c7a2966b87ae0b7ffcbbeef34)), closes [#37](https://github.com/amar-tya/ishari-app/issues/37) [#43](https://github.com/amar-tya/ishari-app/issues/43)
* **hadi:** play hadi audio through the shared playback service ([#46](https://github.com/amar-tya/ishari-app/issues/46)) ([f1e5787](https://github.com/amar-tya/ishari-app/commit/f1e57873e36eb2380a822a05f4af598ac7417781)), closes [#29](https://github.com/amar-tya/ishari-app/issues/29)
* **notify:** require NOTIFY_WEBHOOK_SECRET in notify-new-audio ([#65](https://github.com/amar-tya/ishari-app/issues/65)) ([474e137](https://github.com/amar-tya/ishari-app/commit/474e137e8efff649bbf860cb97fa6cfaca49cea0))
* **router:** handle invalid ids and missing route extra ([#48](https://github.com/amar-tya/ishari-app/issues/48)) ([8a0b9a4](https://github.com/amar-tya/ishari-app/commit/8a0b9a4ec67784b8886cb569563749f1a56720aa)), closes [#30](https://github.com/amar-tya/ishari-app/issues/30)
* **search:** stop debounce after close and add bloc error breadcrumbs ([#53](https://github.com/amar-tya/ishari-app/issues/53)) ([2265662](https://github.com/amar-tya/ishari-app/commit/22656621b671334ea1824e16b36b9cc2e17e85dd)), closes [#45](https://github.com/amar-tya/ishari-app/issues/45)
* **startup:** prevent splash hang and keep screen on only while reading ([#49](https://github.com/amar-tya/ishari-app/issues/49)) ([c1400a1](https://github.com/amar-tya/ishari-app/commit/c1400a1d3ede68f971f73cf790115d0ec3385e0f)), closes [#31](https://github.com/amar-tya/ishari-app/issues/31) [#32](https://github.com/amar-tya/ishari-app/issues/32)

## [1.5.2](https://github.com/amar-tya/ishari-app/compare/v1.5.1...v1.5.2) (2026-10-08)


### Bug Fixes

* **ads:** move ads out of content layouts and gate native ads by flag ([716cd49](https://github.com/amar-tya/ishari-app/commit/716cd49fe5e45c28cfa67d23cb21c37115c687fe))
* **ads:** move ads out of content layouts and gate native ads by flag ([cb86687](https://github.com/amar-tya/ishari-app/commit/cb8668715d8e0a5dbc5b0c9785f3b4acdbbdce9a))

## [1.5.1](https://github.com/amar-tya/ishari-app/compare/v1.5.0...v1.5.1) (2026-10-06)


### Bug Fixes

* **ads:** distinguish native ad from chapter cards for AdMob policy ([b28106b](https://github.com/amar-tya/ishari-app/commit/b28106ba8f2e97432c5b1a9a10d1cf467ab6d6c1))
* **ads:** distinguish native ad from chapter cards for AdMob policy ([ed5a1de](https://github.com/amar-tya/ishari-app/commit/ed5a1de06302eb90bcbbcf093f92479f90beb90f))
* FCM notification blank page + chapter_media routing ([b1ecbc6](https://github.com/amar-tya/ishari-app/commit/b1ecbc6bc21ac01113f1d3ed728f3ec05bef4e66))
* **muhud:** prevent blank page on uncaught notification-tap crash ([2609f44](https://github.com/amar-tya/ishari-app/commit/2609f44de8513bc2e204790c136f9239711c4810))
* **notify:** route chapter_media notification tap to audio list ([e815ced](https://github.com/amar-tya/ishari-app/commit/e815ced005580cc691f53ce9a57767e9b5b5ddb1))
* **notify:** send push notification on chapter_media upload ([47cfb94](https://github.com/amar-tya/ishari-app/commit/47cfb94c29821c0c914b3daf662cfec4c730c48c))
* **notify:** send push notification on chapter_media upload ([87ced59](https://github.com/amar-tya/ishari-app/commit/87ced59a9a99c549f1987c0fcc81f07986dec5e4))
* **router:** guard back buttons against empty navigation stack ([2b2a15a](https://github.com/amar-tya/ishari-app/commit/2b2a15a3d5b6f242dd086c8516e1e2fde8b3d0c8))
* **router:** guard back buttons against empty navigation stack (AMA-101) ([64e4729](https://github.com/amar-tya/ishari-app/commit/64e47295729737d0aac03039f36919dab69af899))

## [1.5.0](https://github.com/amar-tya/ishari-app/compare/v1.4.0...v1.5.0) (2026-09-27)


### Features

* **audio:** global mini player with progress, seek, and background playback ([#17](https://github.com/amar-tya/ishari-app/issues/17)) ([0e85b0c](https://github.com/amar-tya/ishari-app/commit/0e85b0c60725f339a00a629ba2b787862c63ab3c))

## [1.4.0](https://github.com/amar-tya/ishari-app/compare/v1.3.0...v1.4.0) (2026-09-17)


### Features

* **core:** add feature flags service via Firebase Remote Config ([f6e440f](https://github.com/amar-tya/ishari-app/commit/f6e440f23745e0bc8679f0986b43d57d75707daf))

## [1.3.0](https://github.com/amar-tya/ishari-app/compare/v1.2.10...v1.3.0) (2026-09-17)


### Features

* add AdMob banner & native ads, Zed tasks, fix unawaited warnings ([b570021](https://github.com/amar-tya/ishari-app/commit/b570021a0b1e14160e6a4211a88e82284397d1a8))
* add bookmark note feature and enhance bookmark UI ([208b2f0](https://github.com/amar-tya/ishari-app/commit/208b2f0af4f23f033f9f1e5840d8b7afb1c0ec43))
* add first-launch guided wizard (AMA-11) ([de8b966](https://github.com/amar-tya/ishari-app/commit/de8b966ed1166831396d8521e7bfad45939d0779))
* add force/soft update check on splash & fix sync workflow ([1a6e381](https://github.com/amar-tya/ishari-app/commit/1a6e3812cf36bc90228a7c174966770a11d88f2a))
* add home feature, scaffold navigation, and update task runner ([c85f7e8](https://github.com/amar-tya/ishari-app/commit/c85f7e8978737c8f9700e994844b173f97abc54a))
* add notifications & tatanan features, fix admob env, refine ads UI ([3033806](https://github.com/amar-tya/ishari-app/commit/30338062055cd95b57a2edabe3d63694279c8a32))
* add notifications & tatanan features, fix admob env, refine ads UI ([35022ec](https://github.com/amar-tya/ishari-app/commit/35022ec27505aac47563a54ca90e61f8651356a4))
* add onboarding introduction screen with 5 slides ([29ecb10](https://github.com/amar-tya/ishari-app/commit/29ecb104776b2a21bf92649d07a1950575f06747))
* add splash screen with animated logo and routing ([55b175f](https://github.com/amar-tya/ishari-app/commit/55b175fd9a88d48bbd3d791dd5b5d6f968ca6eda))
* add Terms & Conditions and Delete Account links to about sheet ([4a6cab2](https://github.com/amar-tya/ishari-app/commit/4a6cab25fadff1ef8882016c801fb41fc44c8541))
* **crashlytics:** add Firebase Crashlytics alongside Sentry ([51c2fca](https://github.com/amar-tya/ishari-app/commit/51c2fca1a15c3555ded7e48fa75ac9012b8af88b))
* **db:** add chapter_media table for full-chapter recordings ([753479c](https://github.com/amar-tya/ishari-app/commit/753479c243f774b1c5ec232eda6e4bdb2090b495))
* enhance bookmark functionality with UI and interaction improvements ([ebbbf2f](https://github.com/amar-tya/ishari-app/commit/ebbbf2f037c98ac3786e7919a8a4a3d3bdbe0b2c))
* enhance chapter reader with improved verse display and tools panel ([d3a54a1](https://github.com/amar-tya/ishari-app/commit/d3a54a1ab7eb5ff242e309f24ba1fc7bebd642be))
* enhance home page with menu sheets and improved header UI ([98360dd](https://github.com/amar-tya/ishari-app/commit/98360dd58c7ddbc613e23f62b2d976a2dedcbec3))
* enhance muhud feature with improved media selection and audio handling ([c28e9c4](https://github.com/amar-tya/ishari-app/commit/c28e9c49331a0396eea6f612334ca5c22bbf49c5))
* fix Google Sign-In stale credential, bookmark navigation, and font updates ([5908880](https://github.com/amar-tya/ishari-app/commit/5908880aafb3f3ae713a6dbcd506e9b8ba450046))
* **hadi:** add Hadi directory feature with audio grouped by Gaya Bacaan ([48a6e9e](https://github.com/amar-tya/ishari-app/commit/48a6e9e667d42fc120c86bdf1673cdd70a470fd2))
* **hadi:** add list/masonry view toggle and ads to directory & detail ([85de655](https://github.com/amar-tya/ishari-app/commit/85de6558ed957fef45252b0030dc0f01224cf4ed))
* implement bookmark feature with full verse details ([a8fd92c](https://github.com/amar-tya/ishari-app/commit/a8fd92c6e405381ff09cde03690ebff350e9ca3a))
* implement environment management and introduction screen ([9c978a6](https://github.com/amar-tya/ishari-app/commit/9c978a6e15a67a21b999070a79e7573215d3aec8))
* implement kitab feature and replace muhud tab ([dc93e63](https://github.com/amar-tya/ishari-app/commit/dc93e6342ba82b1c67609bf41b49d7d994cc778b))
* implement Muhud chapter list with BLoC and navigation ([df02f27](https://github.com/amar-tya/ishari-app/commit/df02f27a59c5b217bd1e8339c1d3f136b939281c))
* implement Muhud chapter reader feature with audio playback ([b7f9002](https://github.com/amar-tya/ishari-app/commit/b7f9002ae9d3947bd49d47141575d7200a305dd2))
* implement search feature with complete architecture ([13901e5](https://github.com/amar-tya/ishari-app/commit/13901e591de6fc07b72066d0fd6cec43c87f109d))
* integrate Firebase Analytics to track key user events ([0d1f9b3](https://github.com/amar-tya/ishari-app/commit/0d1f9b37096698896f9d932a4b13583b33cb79c7))
* **kitab:** add bottom page navigation for multi-page chapters ([9bdfe12](https://github.com/amar-tya/ishari-app/commit/9bdfe12b79337ea655f2a7ceb4b8720e069e08c1))
* **kitab:** add per-halaman & per-ayat reading modes for Kitab books ([e7584bd](https://github.com/amar-tya/ishari-app/commit/e7584bd1dd85132f916a791dfcffd986136d4fa8))
* merge develop into master — wizard onboarding (AMA-11) ([9076a26](https://github.com/amar-tya/ishari-app/commit/9076a26730b63ebf6dbf09cf38c59e0ab3c6a8a9))
* merge feat/wizard-onboarding into develop (AMA-11) ([cbdf1f2](https://github.com/amar-tya/ishari-app/commit/cbdf1f256dc1583d910ab616019a05f28aaf2dfb))
* **notification:** add FCM push notification for new audio (AMA-60) ([19e1042](https://github.com/amar-tya/ishari-app/commit/19e10429b1390cff68209155edd2644431028ac4))
* **notification:** deep-link tap to the specific verse, not just chapter ([282e5f2](https://github.com/amar-tya/ishari-app/commit/282e5f2dd9a7874842299305a663d21e2ed30aed))
* **notification:** use app icon + include hadi name in notif body ([d9768f5](https://github.com/amar-tya/ishari-app/commit/d9768f5380adc84ff3d4237d1fe262f9576c050d))
* redesign introduction/onboarding with Ishari design system ([5f5294d](https://github.com/amar-tya/ishari-app/commit/5f5294d127ffb05d8a44ac76433f7d2d960c6dcb))
* refactor homepage layout with masonry grid and improved UI/UX ([2ecb7a1](https://github.com/amar-tya/ishari-app/commit/2ecb7a168f861ba71984a7e6b7d79a0e2eb6131d))
* replace Google logo painter with SVG and add app launcher icons ([9e8a2a0](https://github.com/amar-tya/ishari-app/commit/9e8a2a0e0f2e4a9cd507bcb893afbdc62cbd6caf))
* workflow to sync master to develop ([34534a6](https://github.com/amar-tya/ishari-app/commit/34534a6b25231fec2968d22cc39b4dcd83dd976b))


### Bug Fixes

* add missing proguard rules for AdMob UMP, Firebase, and GMS ([eea4acd](https://github.com/amar-tya/ishari-app/commit/eea4acd621092f4638759b1e990d9c5afcf2821e))
* **android:** bump google-services to 4.4.2 for Crashlytics plugin v3 compat ([d30ca4d](https://github.com/amar-tya/ishari-app/commit/d30ca4d4fcb63edab49d7e9e9fee18c1c6f6d303))
* **android:** enable core library desugaring for flutter_local_notifications ([5110a0b](https://github.com/amar-tya/ishari-app/commit/5110a0b2446a692ff9473e898af636ebba76f11b))
* **android:** enable edge-to-edge layout for Android 15 (targetSdk 35) ([704e8df](https://github.com/amar-tya/ishari-app/commit/704e8df7f6b82085c5764612eaca1fb2e415e19f))
* **android:** suppress R8 missing Play Core class warnings ([9319936](https://github.com/amar-tya/ishari-app/commit/93199364b88d725a97f4de2452459e630cb3984c))
* **auth:** fix google_sign_in v7.2.0 API compatibility errors ([07445b5](https://github.com/amar-tya/ishari-app/commit/07445b576278650a4ae255f39a4a32f86dc50c72))
* **auth:** handle GoogleSignIn cancel and add CanceledFailure ([8aa77ed](https://github.com/amar-tya/ishari-app/commit/8aa77ed05eef5549a3d28eaabdd6bf2e93be857f))
* **auth:** handle GoogleSignIn cancel and add CanceledFailure ([fffc73a](https://github.com/amar-tya/ishari-app/commit/fffc73a665b6c07246a0f0c89e6bcef97d38b19d))
* **auth:** merge develop into master — google_sign_in v7.2.0 API fix ([b372f21](https://github.com/amar-tya/ishari-app/commit/b372f21455d26eb3715d1bf663da0a8aa6e55a61))
* **auth:** update google_sign_in to v7.2.0 API ([8057667](https://github.com/amar-tya/ishari-app/commit/8057667f52430da88c74c86c54b96d01b6c1ca9e))
* **ci:** add git pull --rebase before push to avoid non-fast-forward rejection ([e8cd23a](https://github.com/amar-tya/ishari-app/commit/e8cd23aeeef1f1defb07a1355d3e8ddf979c969b))
* **ci:** drop --split-per-abi, shorebird rejects it outright ([64c517e](https://github.com/amar-tya/ishari-app/commit/64c517e3ececc5bad87903aec768882e6eff7d8a))
* **ci:** fix malformed google-services.json by passing secret via env var ([fd8ca4c](https://github.com/amar-tya/ishari-app/commit/fd8ca4c5032886caa4a454fa0f39195f34ff44de))
* **ci:** fix workflow env setup, signing config, and version bumping ([4f6f22d](https://github.com/amar-tya/ishari-app/commit/4f6f22d2f16329b200cca617e665264e03ce35e2))
* **ci:** inject google-services.json from secret before build ([585c336](https://github.com/amar-tya/ishari-app/commit/585c3362fcd8dc922d4374e682b81ed1a5f7ddb6))
* **ci:** install cider globally in github actions ([8486efc](https://github.com/amar-tya/ishari-app/commit/8486efc8f22d7c402d8b539c12114b09e17ae9d6))
* **ci:** pin shorebird release to project's Flutter version ([ad3e803](https://github.com/amar-tya/ishari-app/commit/ad3e803002ce4d85d01ac7fe8a1f06a26993cff8))
* **ci:** preserve build number continuity when bumping version ([5523cb9](https://github.com/amar-tya/ishari-app/commit/5523cb950d891cda80fb98398eb15f1a705c66cf))
* **ci:** pull latest master before version bump to prevent stale base ([19a045f](https://github.com/amar-tya/ishari-app/commit/19a045fbba7c1e85d820a9c89f9fe1561dbe6fd9))
* **ci:** use --ignore-garbage when decoding keystore base64 ([2c6c9b4](https://github.com/amar-tya/ishari-app/commit/2c6c9b43812f48b6bbb5332e9650c929afd56f04))
* eliminate black screen on cold launch via AppLoader (AMA-13) ([5282128](https://github.com/amar-tya/ishari-app/commit/52821284a1f5e369ecd6af377f7f06cd165f9eb1))
* **google:** auth ([41841d8](https://github.com/amar-tya/ishari-app/commit/41841d8bc8747c07e3a1cec03e811808424b1e00))
* improve Google Sign-In error handling and proguard rules for v7 ([f0c9ab8](https://github.com/amar-tya/ishari-app/commit/f0c9ab826ad15209c0a58c059693c14437a67dbf))
* **kitab:** reuse existing icon glyphs to keep Shorebird patch clean ([d00ee55](https://github.com/amar-tya/ishari-app/commit/d00ee55e0f2714c37b013f280ad2864e8ca443da))
* **lainnya:** shorten Hadi feature card label ([a1eb8cc](https://github.com/amar-tya/ishari-app/commit/a1eb8cc5324552e0ca48e8b0bbba9301f28d9f80))
* move WidgetsFlutterBinding init before Sentry and set release version ([a975686](https://github.com/amar-tya/ishari-app/commit/a975686144db00da952deab899662b9749134309))
* resolve all lint issues from flutter analyze ([ae58850](https://github.com/amar-tya/ishari-app/commit/ae588501a7e13d1c0d3ab6259a7d7a1362bdafc6))
* resolve RefreshIndicator flicker and BLoC state deduplication on home page ([1afcb1b](https://github.com/amar-tya/ishari-app/commit/1afcb1bc43fcc4464ce9b0043d89d9926f890271))
* resolve Sentry crash issues and improve stability ([1759264](https://github.com/amar-tya/ishari-app/commit/1759264b080a86bce3b2c5175ee4c62d61d91ede))
* **ui:** replace icons absent from live release's tree-shaken font ([e774d14](https://github.com/amar-tya/ishari-app/commit/e774d1408ad9f14cb5b12f974ee54bde49b3795e))
* Update GitHub Actions checkout and markdown dependency ([5037e94](https://github.com/amar-tya/ishari-app/commit/5037e94ed62f629f0d81a67f16bcae9721cc17fe))
* upgrade dependencies and fix google_sign_in v7 migration ([f49cc74](https://github.com/amar-tya/ishari-app/commit/f49cc74ad00d77325968f2097568ce3f8d87e14d))

## 1.0.0+1 - 2026-04-02
