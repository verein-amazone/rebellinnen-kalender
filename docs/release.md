# Release process

How a change becomes a build in TestFlight and Play internal testing, and eventually an app in the
stores. Everything described here is automated except the credentials, which cannot live in a public
repository, and the final act of going live, which stays deliberate in both stores and on both
branches.

## The model

| Branch | Version          | Produced by               | iOS        | Android               |
| ------ | ---------------- | ------------------------- | ---------- | --------------------- |
| `dev`  | `1.0.0-rc.N`     | every merged pull request | TestFlight | Play internal testing |
| `main` | `1.0.0`, `1.0.1` | merging `dev` into `main` | App Store  | Play production       |

Both halves are wired. The branch decides the channel and nothing else: the same certificate, the
same profile, the same keystore and the same service account serve both, pointed at a different
track. `.github/workflows/release.yml` passes `channel: release` for `main` and
`channel: prerelease` for `dev`; `.github/workflows/store-upload.yml` picks the fastlane lane from
it.

**Neither channel publishes.** A release from `main` stages the iOS build as an App Store version
with its "What's New" text and leaves it in "Prepare for Submission", and puts the Android bundle on
the **production** track as a **draft**. Merging into `main` therefore cannot put a build in front
of a user by itself; going live is one deliberate click in each console.

Before the first release from `main`, two things outside this repository still need doing:

- **`main` has to be seeded.** It is far behind `dev` and carries none of its commits. Seeding it is
  not a preparation step but the 1.0.0 release itself: the pull request that merges `dev` into
  `main` triggers semantic-release there, which tags `v1.0.0` and stages it in both stores. Open it
  only once [Before a release from `main`](#before-a-release-from-main) is done.
- **The store questionnaires have to be answered** in both consoles - App Privacy, App content,
  content rating - from [store-compliance.md](./store-compliance.md). Neither store's API can set
  them. The listing itself - text, screenshots, graphics, the Apple age rating, the Play Data safety
  answers - comes from this repository, with the release or through the Store listing workflow
  ([store-listing.md](./store-listing.md)).

## What happens when a pull request is merged into `dev`

1. `.github/workflows/release.yml` runs `semantic-release`.
2. It reads the commit types since the last tag and decides the next version. `feat` bumps the
   minor, `fix` and `improvement` (a noticeable change too small to call a feature) the patch, a
   `BREAKING CHANGE:` footer the major; `build`, `chore`, `ci`, `refactor` and `revert` also produce
   a patch, so every merge gets a distinct version to hand to testers.
   `docs`, `style` and `test` release nothing.
3. It writes the version into `package.json`, `CHANGELOG.md`,
   `apps/app/src/app/cross-cutting/infrastructure/app-version.ts` (the „Über die App" screen) and both native
   projects, commits that as `chore(release): <version> [skip ci]`, tags it and publishes a GitHub
   prerelease.
4. `.github/workflows/store-upload.yml` then builds **that tag** and uploads the result to both
   stores, with the release notes attached.

Each upload runs only when its own repository variable is `true`: `TESTFLIGHT_UPLOADS_ENABLED` for
iOS, `PLAY_UPLOADS_ENABLED` for Android. Those switches are how the pipeline stays green before the
credentials exist, how one store can go live while the other is still waiting, and how an upload can
be stopped without reverting a workflow file. A job whose variable is not `true` reports as skipped,
which is green.

### Version and build numbers

Nothing is version-bumped by hand. `apps/app/scripts/sync-native-version.mjs` derives the store version and
the build number from `package.json`; its header comment documents the encoding, and
`node apps/app/scripts/sync-native-version.mjs --check` runs in CI so the native fields can never drift.

    1.0.0-rc.4 -> version 1.0.0, build 10000004
    1.0.0      -> version 1.0.0, build 10000999

The `999` suffix marks the build that came from `main` - which is the one to pick in App Store
Connect and the Play console when publishing a real release.

The version also decides whether the build shows the developer tools (Settings → „Entwicklung“):
every `-rc.N` prerelease does, a release from `main` does not. See `DEVELOPER_TOOLS_ENABLED` in
`apps/app/src/app/cross-cutting/infrastructure/developer-tools.ts`.

### Release notes

`apps/app/scripts/build-store-release-notes.mjs` reads the body of the GitHub release the tag carries and
writes it in both store formats: a plain-text "What to Test" for TestFlight and
`apps/app/fastlane/metadata/android/de-DE/changelogs/<versionCode>.txt` for Play. The Play limit is 500
characters, so a long changelog is cut at a line boundary.

For a prerelease, the text is the generated English commit-subject changelog with a German line
naming the version - the readers are testers.

**A release from `main` uses hand-written German notes** from
`docs/release-notes/<version>.md` instead (see [release-notes/README.md](./release-notes/README.md)).
The same file reaches three places: `generateNotesCmd` in `.releaserc.json` appends it to the
GitHub release and `CHANGELOG.md`, and `build-store-release-notes.mjs` uses it alone - no version
line, no generated part - as the App Store "What's New" and the Play changelog. It must fit Play's
500 characters as plain text; the script fails rather than cut it. Without a file, a release falls
back to the generated English notes, which is rarely what the public listing should say.

Which commits appear in it is `release-notes-generator`'s `presetConfig` in `.releaserc.json`, and
it has to list **every type that can cut a release** - otherwise a release triggered by, say, a lone
`ci:` commit generates empty notes, and the store text collapses to its version line with nothing
under it. That is exactly what happened to `1.0.0-rc.5` through `rc.7`: the analyzer's
`releaseRules` had been extended with `build`, `chore`, `ci`, `refactor` and `revert`, but the notes
generator was left on the default preset, which renders only `feat`, `fix`, `perf` and reverts. Keep
the two lists in step. `docs`, `style` and `test` stay hidden, which is consistent - they cut no
release either.

## Before a release from `main`

A release from `main` goes to the public, so it gets a manual pass first, on the release candidate
that `main` is about to be merged from:

1. Run the [pre-release QA checklist](./qa-checklist.md) against that `rc` build, recorded as an
   issue. Every finding is fixed or filed with a milestone before the merge; the ones that ship go
   into "Known limitations" in [v1-scope.md](./v1-scope.md).
2. Write the German release notes as `docs/release-notes/<version>.md` and land them on `dev`
   (see [Release notes](#release-notes)). Preview them with
   `node apps/app/scripts/build-store-release-notes.mjs --tag v<version> --body-file /dev/null --dry-run`.
3. Bring the store listing up to date on `dev`: the text in `apps/app/fastlane/metadata/` still describes
   the app, and the screenshots still show it - `pnpm store:screenshots` after any visible change
   (see [store-listing.md](./store-listing.md)). The release writes both to the stores.
4. Finish the image rights review: every entry in `apps/app/public/content/images.json` confirmed, its
   `needsReview` removed, and no `unclear` licence left - or the image removed. CI fails the pull
   request into `main` until then (`apps/app/scripts/check-image-rights.mjs`, #11).

The pull request from `dev` into `main` needs a head commit without `[skip ci]`. GitHub skips every
workflow for a pull request whose head commit message contains it, so when the newest commit on
`dev` is a release commit (`chore(release): <version> [skip ci]`), CI never reports `CI success` and
the ruleset blocks the merge. Land any pull request on `dev` first - a `docs:` change cuts no
release - so the head becomes its merge commit.

## After a release from `main`

`main` has to be merged back into `dev` straight away, before any other pull request lands on
`dev`. The release workflow does this itself: once a release from `main` is tagged, its
`Back-merge into dev` job merges the tag into `dev` and pushes with the `release-bot` deploy key.

The release commit (`chore(release): <version>`) and the `v<version>` tag exist only on `main`.
Until `dev` contains them, semantic-release on `dev` cannot see that `<version>` has shipped and
keeps counting prereleases of it: after 1.0.0 the next merge into `dev` would cut `1.0.0-rc.42`,
build `10000042` - lower than the `10000999` both stores already have for 1.0.0, so App Store
Connect and Play reject it. With the tag reachable from `dev`, the next prerelease is
`1.0.1-rc.1` or `1.1.0-rc.1` instead.

If nothing landed on `dev` since the release pull request, the job fast-forwards `dev` to the release
commit; its `[skip ci]` keeps that push from starting any workflow. Otherwise git writes its own
"Merge tag 'v<version>' into dev" commit, which commitlint and semantic-release both skip, so the
back-merge cuts no release of its own; the push runs CI and the next prerelease is cut from the
commits that were waiting on `dev`.

**If the job fails** - a conflict, or `dev` moved while it ran - merge by hand and keep git's
default merge message, because a `chore:` subject would count as a patch:

```bash
git fetch origin --tags
git switch -c back-merge-v<version> origin/dev
git merge --no-ff v<version>   # keep git's own "Merge tag …" message
git push -u origin back-merge-v<version> && gh pr create --base dev --fill
```

## First-time setup

In this order. Steps 1-4 are Apple, 5-8 are Google, 9-11 are GitHub.

### Apple

1. **App Store Connect API key.** Users and Access → Integrations → App Store Connect API → create a
   key with the **App Manager** role. Download the `.p8` immediately; it cannot be downloaded again.
   Note the key ID and the issuer ID.
2. **A private certificates repository.** Create `verein-amazone/certificates`, empty and private.
   `fastlane match` stores the distribution certificate and the App Store provisioning profile there,
   encrypted.
3. **A read-only deploy key** for that repository, so CI can read it and nothing else:

   ```bash
   ssh-keygen -t ed25519 -C 'match@rebellinnen-kalender' -f match_deploy_key -N ''
   ```

   Add `match_deploy_key.pub` to the certificates repository under Settings → Deploy keys, **without**
   write access. The private half becomes the `MATCH_DEPLOY_KEY` secret.

   If this fails with `Deploy keys are disabled for this repository`, the block is an organisation
   policy rather than a repository setting: enable it under the organisation's Settings → Repository,
   or with `gh api -X PATCH orgs/<org> -f deploy_keys_enabled_for_repositories=true`. It applies to
   every repository in the organisation, so it is a decision, not a formality.

4. **Create the certificate, once, from a laptop.** Pick a strong passphrase and keep it in the
   password manager - it is the `MATCH_PASSWORD` secret and there is no way to recover the
   certificates without it.

   ```bash
   bundle install
   MATCH_PASSWORD='…' bundle exec fastlane match appstore --readonly false
   ```

   `apps/app/fastlane/Matchfile` sets `readonly(true)` on purpose, so a CI run can never create, renew or
   revoke a certificate. Apple caps distribution certificates per team, and ephemeral runners keep no
   keychain, so a runner allowed to create them would burn through the limit in a few releases.

### Google

5. **Create the Play Console entry** for `at.or.amazone.rebellinnenkalender` with **`de-DE` as the
   default listing language** (Grow users → Store presence → Main store listing). `supply` can only
   upload to a locale the listing actually has, and the repository holds a `de-DE` listing only; with
   another default language Play would also demand a full listing in that language. Then turn on
   **Managed publishing** (Publishing overview): Play otherwise publishes a listing change as soon
   as it passes review, and the production lane writes the listing with every release.
6. **Enable Play App Signing**, so Google holds the app signing key and this project only holds the
   upload key. Losing the upload key is then a support request rather than a dead app.
7. **Generate the upload keystore** and back it up outside this repository:

   ```bash
   keytool -genkeypair -v \
     -keystore upload-keystore.jks -storetype PKCS12 \
     -keyalg RSA -keysize 4096 -validity 10000 \
     -alias upload \
     -dname 'CN=Rebellinnen Kalender, O=Verein Amazone, C=AT'
   ```

   `PKCS12` rather than `JKS`: the Gradle signing config sets no `storeType`, so it uses the JVM
   default, which has been PKCS12 since JDK 9 and reads a JKS file only through a compatibility
   fallback. A keystore that already exists as JKS migrates in place with
   `keytool -importkeystore -srckeystore … -destkeystore … -deststoretype pkcs12`, which keeps the
   key pair and therefore the upload certificate fingerprint. Under PKCS12 the key password and the
   store password are the same value.

8. **Play Developer API access.** Create a service account in Google Cloud, download its JSON key,
   then invite the service account's email address in the Play Console under Users and permissions,
   restricted to this app, with:

   - **Release apps to testing tracks** - for the `dev` channel.
   - **Release to production, exclude devices, and use Play App Signing** - for the `main` channel.
     The production track refuses an upload without it, draft or not.

   Play sets **View app information (read-only)** alongside them on its own. Grant no account-level
   permissions: they apply to every app in the developer account, including future ones. Permission
   changes can take up to 24 hours to take effect.

   The Play Console has no "API access" page any more, and a Google Cloud project no longer needs to
   be linked to the developer account. Create the project and the service account in the Google
   Cloud console, enable the **Google Play Android Developer API** there, and then invite the
   service account here like any other user.

### GitHub

9. **Three environments**, Settings → Environments, no required reviewers. Under "Deployment
   branches and tags", choose "Selected branches and tags" and add `dev` and `main` to each, so a
   workflow on any other branch cannot reach their secrets:

   - `testflight`
   - `play-internal`
   - `release` - only the release workflow's deploy key (step 12)

   Both channels use the same two store environments: the credentials do not change with the track,
   and a second pair would only be a second copy to keep in sync. There are deliberately no
   required reviewers on the `main` side either (#75). Neither channel publishes, so a reviewer
   would sign off on a build that still waits for a human click in each console, and merging into
   `main` already takes a pull request. If a release from `main` should ever need sign-off before
   the upload, add required reviewers to the two store environments.

10. **The secrets**, in their environment. Binary files go in base64 on a single line
    (`base64 -i <file> | tr -d '\n' | pbcopy` on macOS):

    | Environment     | Secret                            | Value                              |
    | --------------- | --------------------------------- | ---------------------------------- |
    | `testflight`    | `APP_STORE_CONNECT_KEY_ID`        | the key ID from step 1             |
    | `testflight`    | `APP_STORE_CONNECT_ISSUER_ID`     | the issuer ID from step 1          |
    | `testflight`    | `APP_STORE_CONNECT_KEY_P8_BASE64` | the `.p8` file, base64             |
    | `testflight`    | `MATCH_PASSWORD`                  | the passphrase from step 4         |
    | `testflight`    | `MATCH_DEPLOY_KEY`                | the private deploy key from step 3 |
    | `play-internal` | `ANDROID_KEYSTORE_BASE64`         | `upload-keystore.jks`, base64      |
    | `play-internal` | `ANDROID_KEYSTORE_PASSWORD`       | the keystore password from step 7  |
    | `play-internal` | `ANDROID_KEY_ALIAS`               | `upload`                           |
    | `play-internal` | `ANDROID_KEY_PASSWORD`            | the key password from step 7       |
    | `play-internal` | `PLAY_SERVICE_ACCOUNT_JSON`       | the whole service-account JSON     |
    | `release`       | `RELEASE_DEPLOY_KEY`              | the private key from step 12       |

11. **The switches.** Settings → Secrets and variables → Actions → Variables. Set
    `TESTFLIGHT_UPLOADS_ENABLED` to `true` once the Apple steps are done, and
    `PLAY_UPLOADS_ENABLED` to `true` once the Google steps are. They are independent on purpose -
    the two stores are set up at different times and by different people.

12. **The release deploy key.** semantic-release pushes its release commit and tag straight to the
    branch, which the rulesets (step 13) reject for anyone but their bypass actor. The release
    workflow pushes with this deploy key instead of `GITHUB_TOKEN` for that reason:

    ```bash
    ssh-keygen -t ed25519 -N '' -C 'release-bot' -f release_key
    gh repo deploy-key add release_key.pub --title release-bot --allow-write
    gh secret set RELEASE_DEPLOY_KEY --env release < release_key
    rm release_key release_key.pub
    ```

    No copy is kept: if it is lost or leaks, delete the deploy key and run the four lines again.

13. **The rulesets**, Settings → Rules → Rulesets. Both keep "Restrict deletions" and "Block force
    pushes", and both get the same three additions:

    - **Require a pull request before merging**, with 0 required approvals.
    - **Require status checks to pass**, with the single check `CI success`, and "Require branches to
      be up to date" off. `ci-success` aggregates every CI job, so the job layout in
      `.github/workflows/ci.yml` can change without touching the ruleset.
    - **Bypass list**: "Deploy keys", set to "Always", and nothing else. A ruleset cannot name a
      single deploy key, so this lets every deploy key of this repository through. `release-bot`
      must stay the only one with write access; a read-only key cannot push anyway.

    "Protect Default" targets `refs/heads/dev` by name rather than "Default branch", so it does not
    silently follow a later change of the default branch. "Protect Main" targets `refs/heads/main`.

Then merge anything into `dev`, or run the **Store upload** workflow manually against the latest
tag, and watch the job you enabled.

### Doing one platform first

The Apple and Google halves share nothing, so they can be set up in either order. Whichever is done
first gets its variable set to `true`; the other job stays skipped and no release run goes red
because of it.

## Credential inventory and custody

| Credential                     | Lives in                                     | Held by   | Rotation                                                          |
| ------------------------------ | -------------------------------------------- | --------- | ----------------------------------------------------------------- |
| App Store Connect API key      | `testflight` environment + password manager  | Independo | Revoke in App Store Connect, create a new key, replace 3 secrets  |
| Apple Distribution certificate | private certificates repository              | Independo | `fastlane match nuke distribution` then re-create; expires yearly |
| `MATCH_PASSWORD`               | password manager                             | Independo | Only with a full `match nuke` and re-create                       |
| Match deploy key               | `testflight` environment                     | Independo | Delete the deploy key, generate a new pair                        |
| Android upload keystore        | `play-internal` environment + offline backup | Independo | Only via a Play App Signing upload-key reset request              |
| Play service account JSON      | `play-internal` environment                  | Independo | Delete the key in Google Cloud, create a new one                  |
| Release deploy key             | `release` environment                        | nobody    | Delete the deploy key, run step 12 again                          |

Everything above is currently held by one organisation and, in practice, by one person. That is the
real risk in this list, larger than any single credential: **a second maintainer at Verein Amazone
should hold the password-manager entries**, so a release does not depend on one laptop. The keystore
backup in particular must exist somewhere that is neither this repository nor that laptop.

No key material is ever committed. `.gitignore` and `apps/app/android/.gitignore` reject `*.p8`, `*.p12`,
`*.jks`, `*.keystore`, `*.mobileprovision` and `play-service-account*.json` outright.

## Publishing to testers

The pipeline stages rather than publishes - with one exception, TestFlight on `dev`, where waiting
for a human to attach each build meant testers sat on rc.8 while rc.14 was out.

**TestFlight** (`dev`). The build appears under the version with its "What to Test" text filled in,
and goes straight to the testing groups named in the repository variable `TESTFLIGHT_GROUPS` -
names exactly as App Store Connect shows them, comma-separated:

```bash
gh variable set TESTFLIGHT_GROUPS --body 'Internal,Public'
```

- **Internal groups** get the build as soon as Apple has processed it. A group with automatic
  distribution switched on already gets every build and is skipped.
- **External groups** make the lane submit the build to Apple's beta review. Their testers get it
  once Apple approves; for a later build of an already reviewed version that is usually minutes,
  and the beta review details (contact, notes) have to be filled in once in App Store Connect.

  Apple reviews one build per version for external testing at a time. While one waits, the next
  build of the same version is refused ("Another build in the same train is already in beta
  review"). The lane then still hands that build to the internal groups, without a review, and
  leaves the external groups for the next build submitted after the review is done; the run shows
  a warning instead of failing. External testers stay on the build in review until then.

The lane checks the names before it archives and fails within seconds on a group that does not
exist. With the variable empty it only uploads, as before, and the build has to be added to a group
by hand. Handing a build to a group waits for Apple's processing, so the TestFlight job runs 5-20
minutes longer than an upload alone.

**Play internal testing** (`dev`). The bundle appears as a **draft** release on the internal track
with the German changelog. Open it and roll it out.

**App Store** (`main`). The version exists in App Store Connect with its `…999` build attached, its
"What's New" text and the listing from the repository - description, keywords, screenshots,
categories, age rating - filled in, sitting in "Prepare for Submission". Check the build, the
listing and "Version Release", then "Add for Review" and submit. The lane attaches the build itself
once Apple has processed it (`attach_build_to_app_store_version` in the Fastfile): deliver only
picks a build when it submits, so up to 1.2.1 the Build section stayed empty and the build had to be
chosen by hand. If the job failed at that last step, add the `…999` build under Build by hand - the
picker also lists the version's rc builds. The pipeline never sets the
release type: App Store Connect refuses to change it on a pre-order, so it is chosen here, by the
person who submits.

1.0.0 goes out as a **pre-order** (Pricing and Availability → App Availability → Pre-Orders, Austria,
release date 9 November 2026). A pre-order needs the version release left on "Manually release this
version": once App Review approves it, "Release as pre-order" puts the product page up with a
pre-order button, and the App Store releases the app on the pre-order date by itself. A pre-order
exists only for an app's first version; once the app is out in a country, it cannot be offered as a
pre-order there again.

The header and search results assets in `apps/app/fastlane/app-store-assets/` are uploaded by hand
under Product Page Information → Header and Search Results; deliver has no support for them.

**Play production** (`main`). The bundle appears as a **draft** release on the production track with
the German changelog, and the listing from the repository is updated alongside it. Open it, set the
rollout percentage, and publish - with Managed publishing on, the listing change goes out with it.

Play refuses to roll out any release, internal testing included, until the "App content"
declarations are complete - privacy policy, data safety, content rating, target audience. The
answers are in [store-compliance.md](./store-compliance.md) (#78); the privacy policy is described in [store-listing.md](./store-listing.md#privacy-policy).
The upload itself works before they are answered; only the rollout waits.

## When an upload fails

The release has already happened by the time an upload runs, so a failed upload leaves the tag and
the GitHub release behind. That is the lesser evil: unpublishing a release is worse than a
prerelease that never reached a tester.

- **The build never uploaded** (signing, credentials, a Gradle or Xcode failure): fix the cause and
  re-run the **Store upload** workflow manually with the same tag. Actions → Store upload → Run
  workflow → enter `v1.0.0-rc.N`.
- **The build uploaded and something after it failed**: on iOS this mostly resolves itself. `altool`
  hands the package over and only then talks to App Store Connect about it, so a bad day at Apple
  can fail the step for a build that has already arrived. The lane retries the upload three times,
  and it reads App Store Connect's duplicate-build rejection - "the bundle version must be higher
  than the previously uploaded version" - as the receipt for the delivery that already happened, so
  it finishes green. Re-running the iOS job is therefore safe; it will report the build as
  delivered rather than fail on the duplicate.

  Play has no such tolerance. If the bundle reached Play and a later step failed, merge an empty
  commit into `dev` to cut the next `rc`, which gets a fresh build number. `dev` accepts changes
  only through a pull request, so it goes through one like any other change:

  ```bash
  git switch -c retry-release dev
  git commit --allow-empty -m 'fix: retry the release upload'
  git push -u origin retry-release && gh pr create --base dev --fill
  ```

- **Only one of the two platforms failed**: re-run **only the failed job**, from the run's page or
  with `gh run rerun <run-id> --failed`. A full re-run would ask the platform that already succeeded
  to upload the same build number again - harmless on iOS now, still a rejection on Play, and
  avoidable either way.

## Hotfixing a released version

Not yet applicable - nothing has been released from `main`. Once it has: branch from `main`, land
the fix there with a `fix:` commit so it releases as a patch. The release workflow then merges the
new tag back into `dev` as described in [After a release from `main`](#after-a-release-from-main),
so neither the fix nor the tag is lost on the next prerelease; check that its back-merge job
succeeded.

## When a store rejects a build

**Apple.** Rejections arrive in App Store Connect and by email. Fix the cause on `dev`, which
produces a new `rc` and a new build; there is no way to re-submit the same build number. A rejection
of the TestFlight _beta review_ only affects external testers - internal testers keep the build.

**Google.** Play reports rejections against the release, not the bundle. A rejected internal-testing
release can be replaced by uploading the next bundle; a rejected production release usually needs
the "App content" answers corrected first.

Record what the rejection was and what fixed it in the issue it came from, so the next release does
not rediscover it.

## Repository settings that are not in version control

These exist only in the GitHub UI, which is why they are listed here (see #75):

- **Rulesets.** "Protect Default" (`refs/heads/dev`) and "Protect Main" (`refs/heads/main`), as
  in step 13: no deletion, no force push, a pull request and `CI success` required, and the
  repository's deploy keys as the only bypass actor. Nobody else can push to either branch directly,
  admins included - a change, even an empty commit to cut a new `rc`, goes through a pull request.
- **The `release-bot` deploy key**, with write access (step 12) - the only deploy key here, and the
  only one there may be with write access, since the rulesets let every deploy key through.
- **Environments and secrets** as listed above, each environment limited to `dev` and `main`.
- **`TESTFLIGHT_UPLOADS_ENABLED`** and **`PLAY_UPLOADS_ENABLED`**, the variables that gate the
  two uploads, and **`TESTFLIGHT_GROUPS`**, the TestFlight groups every `dev` build is handed to.

## iOS privacy manifest

Apple rejects an upload whose bundle uses a "required-reason" API without declaring why. The app's
own manifest is `apps/app/ios/App/App/PrivacyInfo.xcprivacy`, a resource of the `App` target (#77). It
declares no tracking and no collected data, because the app has no account, no server and no
analytics. It also lists the reasons for the APIs that end up in the app binary itself:

| API category    | Reason   | Where it comes from                                                                                                            |
| --------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------ |
| File timestamp  | `C617.1` | ZIPFoundation (`lstat`, `NSFileModificationDate`), which `@capacitor-community/sqlite` links in, on files in the app container |
| Active keyboard | `54BD.1` | `@independo/capacitor-emoji-picker` reads `UITextInputMode.activeInputModes` to bring up the emoji keyboard                    |

`UserDefaults`, system boot time and disk space do not appear in the app binary, so the manifest
does not declare them. SQLCipher declares its own disk-space use.

The frameworks and bundles that ship their own manifest are Capacitor, Cordova, SQLCipher,
ZIPFoundation and, since 1.3.3, `@independo/capacitor-emoji-picker` (its `54BD.1` entry, as a
resource bundle). **None of the other Capacitor plugins ships one**: `@capacitor-community/sqlite`,
`@capacitor/app`, `@capacitor/keyboard`, `@capacitor/local-notifications`, `@capacitor/text-zoom`,
the four `@capawesome/*` plugins, `@ebarooni/capacitor-calendar` and `capacitor-native-settings`.
They are compiled into the app binary through `CapApp-SPM`, so the app's manifest is what covers
them. The emoji picker's code lands in the app binary the same way, so the app keeps declaring
`54BD.1` itself as well; the duplicate is harmless.

**When a native dependency changes**, check again before the next upload:

```bash
xcodebuild -project apps/app/ios/App/App.xcodeproj -scheme App -configuration Release \
  -sdk iphonesimulator -destination 'generic/platform=iOS Simulator' \
  -derivedDataPath "$TMPDIR/rk-privacy" CODE_SIGNING_ALLOWED=NO build
app="$TMPDIR/rk-privacy"/Build/Products/Release-iphonesimulator/App.app
nm -u "$app/App" | grep -E 'NSUserDefaults|stat|getattrlist|mach_absolute_time|NSFile(Creation|Modification)Date'
strings "$app/App" | grep -xE 'activeInputModes|systemUptime|volumeAvailableCapacity.*'
find "$app" -name PrivacyInfo.xcprivacy
```

Anything new in that output needs a reason in the app's manifest, unless the dependency that uses
it ships its own manifest. Apple's list of categories and reasons is in
[Describing use of required reason API](https://developer.apple.com/documentation/bundleresources/describing-use-of-required-reason-api).
App Store Connect reports a missing reason by email after the upload (`ITMS-91053`), not as a
failed upload.

## What is not automated yet

- Contact details that would be personal data in a public repository: the App Review contact,
  and the Play listing's contact email. They are entered once in each console; the release leaves
  them alone.
- The store questionnaires: Apple App Privacy, Play App content and the IARC rating cannot be set
  through either store's API (Play Data safety can, and comes from the repository). They are typed into the consoles from
  [store-compliance.md](./store-compliance.md), which records every answer and its evidence.
