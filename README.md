# Thunderbird add-on builds for DINUM's Meet deployments

The [Thunderbird add-on of LaSuite Meet](https://github.com/suitenumerique/meet/tree/main/src/addons/thunderbird)
is built for one deployment, whose address it carries. This repository builds
it for ours and publishes the `.xpi` files as releases. It holds no code of
the add-on.

| Built for    | When                                | Published as                                     |
| ------------ | ----------------------------------- | ------------------------------------------------ |
| `staging`    | the add-on changes on Meet's `main` | the pre-release `unreleased`, replaced each time |
| `production` | Meet is released (`v*`)             | a release named after Meet's                     |

To test what is on `main`, install the `.xpi` of the
[`unreleased`](../../releases/tag/unreleased) pre-release in Thunderbird:
**Add-ons and Themes → ⚙ → Install Add-on From File**. Installing a newer
build replaces the previous one.

## Settings

Create two environments, `staging` and `production`, in **Settings →
Environments**, each with these variables:

| Variable               | Example                         |
| ---------------------- | ------------------------------- |
| `THUNDERBIRD_BASE_URL` | `https://meet.example.org`      |
| `THUNDERBIRD_APP_NAME` | `Visio`, and `Visio (staging)`  |
| `THUNDERBIRD_ADDON_ID` | `meeting-link@meet.example.org` |

Give staging its own identifier and name: the two add-ons can then be
installed side by side.

In `suitenumerique/meet`, set the variable
`THUNDERBIRD_ADDON_BUILD_REPOSITORY` to the name of this repository and the
secret `THUNDERBIRD_ADDON_BUILD_TOKEN` to a fine-grained token limited to this
repository, with the permission "Actions: write" and no other. Meet starts the
workflow with it, as a manual run would: such a token cannot change the code
here or publish a release directly.

A build can also be started by hand, from **Actions → Build the Thunderbird
add-on → Run workflow**: with a release of Meet for production, with nothing
for staging.

## Security

The add-on runs with full privileges in Thunderbird, and people install what
is released here. Keep write access to this repository and to its
environments to the few people who release Meet.
