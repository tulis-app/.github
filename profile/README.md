# Tulis

**Keep new docs in your team's house style, using the docs you've already published.**

_Tulis_ means "write" in Malay.

Every documentation team has its own way of writing, even if nobody wrote all of it down: "email" or "e-mail", capitals in headings, how steps are numbered. Over time, new pages drift away from it, and readers notice that the docs no longer sound like one team.

Tulis reads the docs your team has already published and learns how you write. When you work on a page, it points out what differs, shows you how your other docs do it, and suggests a fix where it can. You decide what to change.

You don't write any rules: your own docs are the guide. Two teams can get opposite advice from Tulis, and both can be right for their docs.

## Who it's for

Technical writers, and anyone else who writes a team's docs. Tulis works in the VS Code editor and on the command line. It reads docs in English, written in Markdown or MDX and kept in a git repo.

Get Tulis for [VS Code](https://marketplace.visualstudio.com/items?itemName=tulis-app.tulis), for [other editors based on VS Code](https://open-vsx.org/extension/tulis-app/tulis), or as a [command line tool](https://www.npmjs.com/package/@tulis-app/cli).

## Your docs stay with you

Tulis runs on your computer and sends nothing anywhere. It needs no account and uses no AI: it counts and compares. The [privacy page](https://github.com/tulis-app/monorepo/blob/main/PRIVACY.md) says what it reads and saves.

## How often it's right

We checked 600 of the passages Tulis flagged in [six public sets of docs](#tested-on) by hand, and 85% of the flags were right (likely between 82% and 88%). You can [rerun the check yourself](https://github.com/tulis-app/monorepo/blob/main/scripts/precision/README.md).

## Learn more

[Tulis Academy](https://github.com/tulis-app/monorepo/blob/main/docs/README.md) has a first lesson, guides for each task and the full reference.

## Tested on

We test Tulis on the public docs of six projects, each at a fixed version. Thank you to the people who write them in the open. Tulis isn't affiliated with any of these projects.

| Docs       | Repo                                                                              | Licence of the docs                               |
| ---------- | --------------------------------------------------------------------------------- | ------------------------------------------------- |
| Kubernetes | [kubernetes/website](https://github.com/kubernetes/website)                       | CC BY 4.0                                         |
| GitLab     | [gitlab-org/gitlab](https://gitlab.com/gitlab-org/gitlab), `doc` folder           | CC BY-SA 4.0                                      |
| dbt        | [dbt-labs/docs.getdbt.com](https://github.com/dbt-labs/docs.getdbt.com)           | Apache 2.0                                        |
| GOV.UK     | [alphagov/govuk-developer-docs](https://github.com/alphagov/govuk-developer-docs) | MIT, Crown Copyright (Government Digital Service) |
| Grafana    | [grafana/grafana](https://github.com/grafana/grafana)                             | AGPL-3.0                                          |
| Medplum    | [medplum/medplum](https://github.com/medplum/medplum)                             | Apache 2.0                                        |

## Problems and ideas

Found a problem, or missing something? [Open an issue](https://github.com/tulis-app/monorepo/issues). Tulis doesn't accept code or pull requests from outside.

## Licence

Tulis is source available under the [Functional Source License (FSL-1.1-MIT)](https://github.com/tulis-app/monorepo/blob/main/LICENSE).
