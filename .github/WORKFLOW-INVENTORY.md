# Workflow inventory and scope – issue #85

Evidence snapshot: 2026-12-27, default branch `master`, commit `d5845bbba2567915892a57c59eaf086f87d604d8`. The repository's README is a Working Copy example, and the full source tree contains HTML, CSS, sample JavaScript, Markdown and assorted patch/attachment examples. It is not the iOS app source. The Dockerfile is an unconfigured Maven starter (requires a missing pom.xml). The GitHub API returned 28 workflow runs; this table lists the latest returned run for each workflow path. Absence of a run in the response is not proof that a workflow never ran.

| Workflow | Decision | Latest returned run | Evidence |
| --- | --- | --- | --- |
| `alibabacloud.yml` | Remove | No run in returned history | No ACK deployment manifests; example registry/cluster placeholders. |
| `android.yml` | Remove | [cancelled](https://github.com/MarcelRaschke/welcome-to-working-copy/actions/runs/27714378635) (2026-06-17) | No Gradle wrapper, Android project or Java code. |
| `ant.yml` | Remove | [cancelled](https://github.com/MarcelRaschke/welcome-to-working-copy/actions/runs/27714379191) (2026-06-17) | No build.xml or Java source. |
| `azure.yml` | Remove | No run in returned history | No package.json or configured Azure target; example deployment. |
| `cmake.yml` | Remove | [failure](https://github.com/MarcelRaschke/welcome-to-working-copy/actions/runs/28341782740) (2026-06-29) | No CMakeLists.txt or C/C++ source; configure step failed. |
| `codeql-analysis.yml` | Retain/update | No run in returned history | Retain JS security coverage: editing.js is present. Refresh actions and use no-build analysis. |
| `crystal.yml` | Remove | [cancelled](https://github.com/MarcelRaschke/welcome-to-working-copy/actions/runs/27714379309) (2026-06-17) | No shard.yml or Crystal source. |
| `docker-image.yml` | Remove | [cancelled](https://github.com/MarcelRaschke/welcome-to-working-copy/actions/runs/27714375840) (2026-06-17) | Dockerfile is a Maven starter expecting missing pom.xml; no Java target. |
| `erlang.yml` | Remove | [cancelled](https://github.com/MarcelRaschke/welcome-to-working-copy/actions/runs/27714378652) (2026-06-17) | No rebar.config or Erlang source. |
| `google.yml` | Remove | No run in returned history | No Kubernetes manifests; example GKE cluster. |
| `greetings.yml` | Remove | [success](https://github.com/MarcelRaschke/welcome-to-working-copy/actions/runs/51739195564) (2026-12-25) | Placeholder notification strings; latest runs succeeded but they don't provide useful project triage. |
| `haskell.yml` | Remove | [cancelled](https://github.com/MarcelRaschke/welcome-to-working-copy/actions/runs/27714375859) (2026-06-17) | No .cabal/cabal.project or Haskell source. |
| `ibm.yml` | Remove | No run in returned history | Example IKS deployment parameters; no buildable app or deployment target. |
| `ios.yml` | Remove | [cancelled](https://github.com/MarcelRaschke/welcome-to-working-copy/actions/runs/27714375912) (2026-06-17) | No Xcode workspace/project or Swift source; `.2xc` sample files are not Xcode projects. |
| `jekyll.yml` | Retain/update | [cancelled](https://github.com/MarcelRaschke/welcome-to-working-copy/actions/runs/27714379196) (2026-06-17) | Retain site build: index.html, css/style.css and _config.yml are present. Build without publishing. |
| `label.yml` | Retain/update | No run in returned history | Retain useful PR triage; add missing labeler config and restrict write token to same-repo PRs. |
| `manual.yml` | Remove | No run in returned history | Placeholder user greeting only; direct untrusted input interpolated into shell. |
| `msbuild.yml` | Remove | [failure](https://github.com/MarcelRaschke/welcome-to-working-copy/actions/runs/28341782718) (2026-06-29) | No .sln/.csproj; NuGet restore failed before build. |
| `openshift.yml` | Remove | [cancelled](https://github.com/MarcelRaschke/welcome-to-working-copy/actions/runs/27714375862) (2026-06-17) | Starter deployment parameters; no buildable application or configured target. |
| `php.yml` | Remove | [cancelled](https://github.com/MarcelRaschke/welcome-to-working-copy/actions/runs/27714378501) (2026-06-17) | No composer.json/lock or PHP source. |
| `r.yml` | Remove | [cancelled](https://github.com/MarcelRaschke/welcome-to-working-copy/actions/runs/27714379240) (2026-06-17) | No DESCRIPTION/package/R source. |
| `ruby.yml` | Remove | [cancelled](https://github.com/MarcelRaschke/welcome-to-working-copy/actions/runs/27714379276) (2026-06-17) | No Gemfile, Rakefile or Ruby application; Jekyll handled separately. |
| `rust.yml` | Remove | [cancelled](https://github.com/MarcelRaschke/welcome-to-working-copy/actions/runs/27714379303) (2026-06-17) | No Cargo.toml or Rust source. |
| `stale.yml` | Remove | No run in returned history | Disabled for inactivity; generic placeholder messages could close real issues unnecessarily. |
| `tencent.yml` | Remove | No run in returned history | Example TKE registry/cluster and absent deployment manifests. |
| `terraform.yml` | Remove | [cancelled](https://github.com/MarcelRaschke/welcome-to-working-copy/actions/runs/27714379285) (2026-06-17) | No .tf files; template could apply infrastructure on default-branch push. |

**Pages:** a repository-level Pages setting is enabled (`has_pages=true`), and the Actions history includes a generated `dynamic/pages/pages-build-deployment` run, cancelled 2026-06-17 ([run](https://github.com/MarcelRaschke/welcome-to-working-copy/actions/runs/27714372684)). The live Pages status and configuration were not accessible via the connector. Since index.html, CSS and the Jekyll theme are present, this patch deliberately leaves Pages settings, all source files and Jekyll configuration untouched. The retained Jekyll CI builds and asserts output, but does not deploy. Check actual Pages build/settings separately before deciding whether to change hosting.

**Security:** CodeQL was reported as `disabled_inactivity`; its obsolete v1 workflow is upgraded and moved to `codeql.yml` without changing the CodeQL check name or dropping JavaScript coverage, because the previous workflow ID was inactive. Actual JS scanning must run successfully in GitHub; if the new workflow does not run, reactivate the intended scanner before acceptance. No branch protection, secrets, license, paid plan or release settings are changed. CodeQL conditions preserve previous push/PR/weekly triggers and add a manual run.

**Validation and acceptance:** parse the three workflows and labeler configuration, check action pins and least-privilege permissions, run `node --check editing.js` (the demo intentionally throws at runtime), and require Jekyll site CI and CodeQL to complete on the candidate. Labeler uses only same-repository PR write access. Confirm the retained Pages configuration/scope separately. No deployments should be triggered by this candidate branch. Dependabot migration belongs to #32 in the jessejay repository.

Rollback: revert the cleanup commit if needed; no source/history has been deleted.
