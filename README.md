Notice: These scans are currently disabled as jEAP is no longer published to Maven Central

# jeap-security-scan

Security scanning automation for the jEAP open source repositories: one GitHub Actions workflow that scans the
dependencies of every public repository of the [jeap-admin-ch](https://github.com/jeap-admin-ch) organisation for
known vulnerabilities with [Snyk Open Source](https://docs.snyk.io/scan-with-snyk/snyk-open-source).

There is no application code in this repository. It holds the workflow
[`snyk-org-scan`](./.github/workflows/snyk-org-scan.yml), and nothing in it is released or used as a dependency.

## What the workflow does

| Job               | Purpose                                                                                                                                              |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| `discover`        | Lists the public repositories of the organisation that are neither archived nor forks, without the ones in `EXCLUDED_REPOS`.                         |
| `warm-up`         | Builds a few repositories with large dependency sets and saves the local Maven repository as one cache for all scans. Skipped for a single-repo run. |
| `snyk`            | One job per repository: builds the Maven reactor if there is one, runs `snyk test` and uploads the findings to code scanning.                        |
| `overview`        | Writes a summary of the findings of all repositories to the run page.                                                                                |
| `notify-ms-teams` | Posts to a Microsoft Teams channel when the discovery or a scan failed.                                                                              |

The comments in the workflow file explain why each step is there.

## When it runs

- Every day at 06:42 (Europe/Zurich).
- On demand: **Actions > snyk-org-scan > Run workflow**, with these inputs:

| Input     | Default | Effect                                                                         |
|-----------|---------|--------------------------------------------------------------------------------|
| `repo`    | empty   | Scans only the repository with this name instead of all of them.               |
| `monitor` | `false` | Also runs `snyk monitor`, which stores a snapshot of the dependencies in Snyk. |

## When a scan fails

The scan looks at High and Critical vulnerabilities only. The job of a repository fails if

- Snyk reports a scan error, or
- at least one finding has a fixed version, whether it is reached by a direct upgrade or by overriding a transitive
  dependency.

Findings without a fixed version do not fail the job. They stay visible in code scanning and in the overview.
A repository in which Snyk finds no supported project passes.

To check a fix, start the workflow by hand with the name of the repository in `repo`.

## Where the results are

- **Run summary:** the failing repositories, the vulnerabilities with and without a fix, the findings per repository
  and manifest, and the Maven artifacts that were not served from the shared cache.
- **Code scanning** of this repository: one category per scanned repository, `snyk-oss-<repository>`.

## Configuration

| Setting            | Where             | Purpose                                                           |
|--------------------|-------------------|-------------------------------------------------------------------|
| `SNYK_TOKEN`       | repository secret | Token for the Snyk CLI.                                           |
| `MS_TEAMS_WEBHOOK` | repository secret | Webhook of the Teams channel. Without it no notification is sent. |
| `EXCLUDED_REPOS`   | job `discover`    | Repositories that are never scanned.                              |
| `WARM_UP_REPOS`    | job `warm-up`     | Repositories built to fill the shared Maven cache.                |
| `SNYK_EXCLUDE`     | job `snyk`        | Directory and file names the scan skips, such as build output.    |

If the shared Maven cache causes problems, delete all caches of this repository. The next run builds a new one.

## Note

This repository is part of the open source distribution of jEAP. See
[github.com/jeap-admin-ch/jeap](https://github.com/jeap-admin-ch/jeap) for more information.

## License

This repository is Open Source Software licensed under the [Apache License 2.0](./LICENSE).
