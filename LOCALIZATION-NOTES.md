# Localization expansion — 28 September 2026

The expansion adds Romanian (`ro`), Dutch (`nl`), Afrikaans (`af`),
Polish (`pl`), Ukrainian (`uk`), Turkish (`tr`), Czech (`cs`), Slovak (`sk`),
Greek (`el`), Swedish (`sv`), Danish (`da`), Norwegian Bokmål (`nb`),
Finnish (`fi`), Indonesian (`id`), Vietnamese (`vi`), and Traditional Chinese
(`zh-Hant`) as working localizations.

They use the normal supported-language list, `release-locales.txt`, and compiled
`Localizations/` packs. Catalog entries use `translated`, as requested for the
TestFlight branch. There is no separate draft-pack distribution path.

Each locale covers all required keys, including nine pluralized strings. The
app language lists, flags, bundled extension resources, and permission purpose
strings include the additions. “From Photo” and “Surprise Me” are translated
across all active UI languages.

The initial translations use Google Translate, with some Afrikaans passages
from Bing Translator, protected placeholders and links, and subsequent edits
to plurals, common controls, formatting, and permission instructions. Existing
Afrikaans and Turkish translations are retained. Traditional Chinese starts
from the Simplified Chinese catalog, converted with OpenCC's Taiwan vocabulary
configuration and adjusted for selected platform terminology.

On 30 September 2026, the maintainer confirmed that these translations have
been reviewed and accepted for publication. The initial TestFlight review is
complete. Structural validation checks coverage and resource integrity, not
translation quality.

Hindi and Nepali retain incomplete initial catalog entries and are not included
in the supported UI list or release allowlist.

## Test Lab rename — 30 September 2026

Added the Test Lab title, feedback attachment label, and empty-results explanation
in all 28 translated UI locales. Legacy Beta Lab lookup keys remain available to
installed app versions. The new copy and compiled packs pass structural validation;
native-speaker editorial review of these three entries is still required before
publishing them. The earlier acceptance above does not cover this new copy.

## Loader accessibility — 30 September 2026

Added the default “Loading” accessibility label in all 28 translated UI locales.
The lowercase “anti” wordmark is catalogued as an intentionally untranslated
brand name. The new loading translations have been checked for their loading-state
meaning and format; native-speaker editorial review is still required before
release. The earlier maintainer acceptance does not cover this new entry.

## Xiaohe double pinyin — 1 October 2026

Added Simplified and Traditional Chinese Xiaohe double-pinyin layout names in
English and all 28 translated UI locales. Chinese uses 小鹤双拼 / 小鶴雙拼;
other locales retain the input scheme's name in locally appropriate terminology.
The catalog, compiled packs and app/extension runtime catalogs pass the coverage
and integrity gates. Native-speaker editorial review of these two new names is
still required before release; the earlier acceptance does not cover them.

## Purchase restoration feedback — 1 October 2026

Added two membership restore messages in English and all 28 translated UI
locales: no purchases found (with an Apple Account check), and restoration
failed (with a retry instruction). They distinguish an empty result from an
incomplete check and use the app's selected UI language. Native-speaker editorial
review of these two new messages is required before release; earlier translation
acceptance does not cover them. No native-speaker reviewer has been recorded yet.

## 2026-10-01 — Paired theme editor

Added six strings for the paired-theme toggle, Shared/Light/Dark editing scope,
shared-settings reset, and inheritance explanations across all 28 translated
release locales. Catalog, compiled packs, and app/extension mirrors are in sync;
coverage validation passes. These new strings still require native-speaker
editorial review before release; no native-speaker reviewer is recorded for them.

## Shared iOS and Android source — 2 October 2026

Moved all 110 entries from the former Android-only catalog into
`Catalog/Localizable.xcstrings`, preserving every value and review state.
Both platforms now consume this source, including Android's on-copy clipboard
option and platform-specific permission instructions. Background corner controls
also use this shared catalog. Generated Android XML and Apple runtime resources
are derived outputs.

The migrated entries contain 3,048 draft translations marked `needs_review`.
Two unused historical FAQ keys also lack 16 locales each. The earlier editorial
acceptance does not cover these entries. Native-speaker review and completion
are required before the shared release can be exported; the existing compiled
download packs have therefore not been replaced or published. Coverage gates
must remain failing until this work is complete.

## Maintainer approval — 5 October 2026

The maintainer confirmed in chat that all current translations have been approved.
Recorded that acceptance for the current release locales and changed their 3,090
remaining `needs_review` values to `translated`, without changing translation text.
This supersedes the earlier outstanding editorial-approval notes for existing copy.
Hindi and Nepali remain outside the release allowlist.

A separate content audit still identifies 59 long values containing unchanged
English source text across seven released locales. These are content findings,
not pending approval flags, and remain recorded in the Clink app audit dated
5 October 2026. Structural validation does not detect untranslated prose.

## Brazilian Portuguese draft — 19 October 2026

Added `pt-BR` to all 5,476 translatable keys in the shared catalog, including
the nine pluralized keys (5,485 string units). European Portuguese (`pt`) and
all other existing locale values are unchanged. The 38 entries marked
`shouldTranslate: false` continue to use their original names or symbols.

This is an AI-assisted draft adapted from the existing Portuguese catalog,
with sentence-level revisions for Brazilian usage. It uses `você`, `arquivo`,
`tela`, `salvar`, `compartilhar` and `assinatura`; platform-specific instructions
distinguish iOS Ajustes from Android Configurações. The draft includes current
and historical app copy, keyboard panels, accessibility text, and Android-only
permissions, downloads and purchases. Format arguments, plural structures,
code examples and links are retained.

At draft creation, every new string unit was `needs_review` and review had not
yet been recorded. The maintainer confirmation below supersedes this draft status. Coverage and format checks are technical evidence,
not editorial approval. The 5 October acceptance applies to the earlier release
locales and did not approve this translation. At that point `pt-BR` stayed out
of `release-locales.txt`, downloadable releases, and both apps' supported UI lists.

Original activation checklist (superseded by the 20 October activation below):

1. Have a Brazilian Portuguese native-speaking editor review the full locale,
   including grammar, consistent feature names, permission paths, plurals,
   accessibility labels, purchase terms and longer help text. Record the
   reviewer, date and approved revision here, then update the reviewed states.
2. Follow the app repository's `docs/19-adding-a-language.md` UI checklist:
   add the locale, `Português (Brasil)` name and Brazilian flag on both platforms;
   preserve regional matching so `pt-BR` does not resolve to European `pt`;
   translate the iOS permission-purpose catalog; and add locale-resolution tests.
3. Add `pt-BR` to the release allowlist, regenerate the release packs, Apple
   runtime catalogs and Android resources, and run `make check-localization`.
   Exercise the downloaded iOS app translation, offline extension resources,
   and Android picker/system-language paths with real screens before release.
   Update ANTI's app-language usage guide when the language becomes available.

The iOS keyboard-sound instruction uses Apple's Brazilian terminology from
[Alterar os sons ou a resposta tátil do teclado do iPhone](https://support.apple.com/pt-br/102463).
The editor should confirm labels against the OS versions supported at release.

## Brazilian Portuguese activation — 20 October 2026

The maintainer confirmed in chat that Brazilian Portuguese has had review.
Accepted the existing catalog text and marked its 5485 pending string units
as translated; the reviewed source SHA-256 before this state-only update was
`bee373c91395ea7dd2f46c90569be2b0c8c349ce27ee804bd56213814c070993`. No reviewer identity was supplied.

Enabled `pt-BR` in the release allowlist and both app language pickers, with
Português (Brasil) and the Brazilian flag. System-language matching preserves
the Brazilian region, including script-qualified tags, while other Portuguese
regions keep the existing translation. Added the required Brazilian Portuguese
iOS permission-purpose descriptions, reusing the catalog camera text. Those
additional purpose descriptions were absent from the reviewed draft; their
wording needs editorial confirmation before production release.

Local resource generation and validation do not publish downloadable packs or
install a new app build. Typing dictionaries and autocorrection are separate.

## Account inventory, gifts and notifications — 6 December 2026

Added 40 private-account strings for the Inventory, Gifts, Received and
Notifications pages and the account menu, across all 29 translated release
locales. 22 reuse translations drafted earlier for the Gifts page; 18 are new
(inventory, notifications, equip states and load errors) and follow the
catalog's existing terms for gifts, pets, themes, sounds and backgrounds.
ANTI and anti.ltd stay untranslated. Catalog, compiled packs and the app and
extension runtime catalogs are in sync, and `make check-localization` passes.
These are AI-drafted translations; native-speaker review of these entries is
still required before release.

## Redeem Clink Code and live event gifts — 7 December 2026

Added 23 strings for the private account's Redeem Clink Code and Redeem Store
Code rows, the code results and errors, and the live event calendar's
collecting messages, across all 29 translated release locales. They reuse the
catalog's terms for Redeem Code, Inventory, gifts and Collected; the Redeem
Store Code name matches verbatim in the two sentences that point to it. ANTI,
anti.ltd, App Store and Google Play stay untranslated. Catalog, compiled packs
and the app and extension runtime catalogs are in sync, and
`make check-localization` passes. These are AI-drafted translations;
native-speaker review is still required before release.

## Badges, Perks and the Home badge — 7 December 2026

Added 21 strings for the private account's Badges and Perks pages, the Support
→ Manage/Perks choice, ANTI badge sync and the "On Home" label, across all 29
translated release locales. They reuse the catalog's terms for badge (Profile
badge), Home and Accounts; the Accounts row name matches verbatim. ANTI and
Clink stay untranslated; `%@` placeholders are kept. Several locales' existing
"Home" translation reads as "house" or "homeward" (pl Dom, uk Додому, fi Kotiin,
id Rumah, el Σπίτι); these strings follow it for consistency, and the release
localization audit should decide whether to rename Home in every string. These
are AI-drafted translations; native-speaker review is still required before
release.

## Account rework titles and Manage captions — 7 December 2026

- Added "Inventory & Gifts", "Badges & Perks", "Support may ask for this. It can’t be used to sign in." and "Recovery key, account ID, sign out and delete." in all 29 translated release locales.
- The two combined titles are built from the existing Inventory, Gifts, Badges and Perks terms. Latin, Cyrillic and Greek scripts keep "&"; ja, zh-Hans, zh-Hant and ko use the native conjunction.
- The Manage subtitle prefixes the existing Recovery key term to the existing "Account ID, sign out and delete." sentence.
- Audit: check that "&" reads naturally in titles for each locale, and that the Support caption matches the catalog's Support term.

## Support tickets and Direct chat — 8 December 2026

Added 33 strings for the private account's Tickets and Direct chat rows and pages (ANTI's
support desk), across all 29 translated release locales: the account rows, the
ticket statuses (Open, Waiting on ANTI, Waiting on you, Solved, Closed), the New
ticket form, the reply box, "Seen", "ANTI is typing…", photo attachments and the
desk's errors. They reuse the catalog's terms for Support, Send, Reply, Sent,
Notifications, Open and Closed. "Remove photo" already existed and is shared.
Each locale uses its usual support-desk word for "ticket" rather than an
event-ticket word: for example es/fr/de/it/pt/nl "ticket", ru «обращение»,
pl «zgłoszenie», sv «ärende», ja お問い合わせ, zh-Hans 工单, ko 문의.
ANTI and Clink stay untranslated. Some locales inflect ANTI: pt and el treat it
as feminine ("a ANTI", "η ANTI"), tr uses ’ suffixes and et uses hyphenated ones.
Catalog, compiled packs and the app and extension runtime catalogs are in sync.
These are AI-drafted translations; native-speaker review is still required
before release. Audit: check that the ticket status labels fit their chips in
fr, it, es and pt, and that the note "filed under Clink on this device’s
platform" reads naturally in each locale.
