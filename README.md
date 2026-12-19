# Thunderbird add-on builds for DINUM's Meet deployments

The [Thunderbird add-on of LaSuite Meet](https://github.com/suitenumerique/meet/tree/main/src/addons/thunderbird)
is built for one deployment, whose address it carries. This repository builds
it for ours and publishes the `.xpi` files as releases. It holds no code of
the add-on.

| Channel      | Built when                 | Published as                            | Version                               |
| ------------ | -------------------------- | --------------------------------------- | ------------------------------------- |
| `staging`    | Meet's `main` moves        | the pre-release `unreleased`, replaced  | `<latest Meet release>.<run number>`  |
| `production` | Meet is released (`v*`)    | a release named after Meet's            | the version of Meet's release         |

Each release also holds an `updates.json`, from which Thunderbird updates the
add-on by itself.

## Settings

Create two environments, `staging` and `production`, in **Settings →
Environments**, each with these variables:

| Variable               | Example                                |
| ---------------------- | -------------------------------------- |
| `THUNDERBIRD_BASE_URL` | `https://meet.example.org`             |
| `THUNDERBIRD_APP_NAME` | `Visio`, and `Visio (staging)`         |
| `THUNDERBIRD_ADDON_ID` | `meeting-link@meet.example.org`        |

Give staging its own identifier and name: the two add-ons can then be
installed side by side.

In `suitenumerique/meet`, set the variable
`THUNDERBIRD_ADDON_BUILD_REPOSITORY` to the name of this repository and the
secret `THUNDERBIRD_ADDON_BUILD_TOKEN` to a token that can only send
`repository_dispatch` events here.

A build can also be started by hand, from **Actions → Build the Thunderbird
add-on → Run workflow**.

## Security

Thunderbird installs what `updates.json` lists, and the add-on runs with full
privileges: whoever can publish a release here can run code in the
Thunderbird of every user. Keep write access to this repository and to its
environments to the few people who release Meet.
