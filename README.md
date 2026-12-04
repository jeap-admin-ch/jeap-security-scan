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
| `overview`        | Writes a summary of the findings of all repositories to the run page and keeps it as the artifact `snyk-overview`.                                   |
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
- **Artifact `snyk-overview`** of the run, kept for 7 days: the run summary as `overview.md`, and the same overview
  as data in `overview.json`, for tools that process the results. The run summary itself cannot be read through the
  GitHub API. Download it with `gh run download <run-id> -R jeap-admin-ch/jeap-security-scan -n snyk-overview`.
- **Code scanning** of this repository: one category per scanned repository, `snyk-oss-<repository>`.

`overview.json` has these fields:

| Field                         | Content                                                                                                          |
|-------------------------------|------------------------------------------------------------------------------------------------------------------|
| `schema_version`              | Version of this format, currently `1`.                                                                           |
| `run`                         | `id`, `attempt`, `event` (`schedule` or `workflow_dispatch`), `url` of the run and `generated_at` (UTC).         |
| `repos.discovered`            | The repositories the run was meant to scan: all of them, or the one given in `repo`.                             |
| `repos.scanned`               | The repositories with a result.                                                                                  |
| `repos.failing`               | The repositories whose job failed: a scan error, or a finding with a fixed version.                              |
| `repos.scan_errors`           | The repositories in which Snyk reported a scan error; their results may be incomplete.                           |
| `repos.no_result`             | The repositories whose job failed before the scan finished.                                                      |
| `vulnerabilities.with_fix`    | The High/Critical vulnerabilities with a fixed version, each with `id`, `title`, `severity`, `package`, `fixedIn`, `cve` and per repository the affected `versions` and manifests (`targets`). |
| `vulnerabilities.without_fix` | The same for the vulnerabilities without a fixed version.                                                        |
| `results`                     | The result of every scanned repository: `repo`, Snyk's `exit_code`, the number of `fixable` findings, its `findings` and the Maven download counts (`m2_files`, `m2_mb`). |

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
