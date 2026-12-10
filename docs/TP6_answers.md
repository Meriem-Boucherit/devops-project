# Lab sheet 6: Answers
 *What is in the image, who built it, what runs, and how fast you deliver*



### Team Members:
- **Benrahmoune Israa**
- **Boucherit Meriem**
- **Houdaci Lina Yacemine**
- **Mechraoui Aya**


--------


### Exercise 01:

- **(a)** The three numbers (from `sbom.spdx.json`, the SBOM of the image built from commit `1114f792b4b30b9774ff514e1e7e4ba51bd6a1e5`) are:
  - Packages found by syft in the SBOM (`jq '.packages | length'`): **126** (syft itself reports **125 packages**; the SPDX file adds one more entry for the image itself)
  - Packages by type (`syft scan ... | uniq -c`): **87 deb**, **25 python**, **13 binary**
  - Packages declared in `requirements.txt`: **7**


- **(b)** The SBOM finds more packages than we declared because `requirements.txt` only lists what **we chose to install**, while the SBOM lists **everything that is really inside the image**:

  - **Python packages (25 found, 7 declared):** the SBOM also contains the **transitive dependencies** (the dependencies of our 7 packages, which pip installs automatically), plus the tools of the environment such as `pip`.

  - **Operating-system packages (87 deb):** the **Debian base image** brings its own packages (`libc6`, `libc-bin`, `openssl`, `libssl3t64`, `passwd`, `login.defs`, ...). We never wrote them in `requirements.txt`, but they are shipped with our application.

  - **Binaries (13):** executables found by syft that do not come from a package manager, for example the **Python interpreter** itself (`python 3.12.16`).


- **(c)** The `pip-audit` gate of lab sheet 2 could only see the **Python packages**, because it reads the Python environment or `requirements.txt`. It is **blind to the 87 operating-system packages and to the binaries** of the base image, which is exactly the group where Grype finds most of its findings (see Exercise 2).


--------

### Exercise 02:

- **(a)** Numbers found by Grype on the same image (`--only-fixed`: 84 matches have a fix, 172 not-fixed ones are ignored). The severity counts below cover **all 256 matches**, fixed and not fixed:

  | Scanner | Critical | High |
  |---|---|---|
  | Grype (all matches) | **0** | **88** |
  | Trivy (lab sheet 3) | **0** | **1** (CVE-2026-85091 in `zlib1g`) |

  The total by severity is: 0 critical, 88 high, 95 medium, 18 low and 55 negligible.

  The command with `--fail-on high` returned **`exit=2`** with the message *"discovered vulnerabilities at or above the severity threshold"*: the gate **fails** the pipeline, because there are findings of severity high or above that already have a fix.

  The difference is big (1 high for Trivy against 88 for Grype). Part of it is explained in (b): Grype counts **one line per package and per CVE** (the same OpenSSL CVE appears three times, for `openssl`, `libssl3t64` and `openssl-provider-legacy`), and the lab sheet 3 scan was done on an **older build and an older database**, before new advisories were published.

  The high findings that have a fix are mainly in the **Debian packages** `openssl`, `libssl3t64`, `openssl-provider-legacy`, `libc6` and `libc-bin` (fixed in `3.5.10-1~deb13u1` and `2.41-12+deb13u6`), so they can be fixed by **updating the base image**.


- **(b)** Two scanners can disagree about the same image because they use **different vulnerability databases** (Debian security feed, GitHub advisories, NVD, ...) and **different matching rules** between a package and an advisory. For example, Grype reports the Python interpreter as an `UnknownPackage` and `pip` through GitHub advisories (`GHSA-...`), which another scanner may match differently. They can also assign a **different severity** to the same CVE.


- **(c)** The SBOM is a **frozen inventory** of what was in the image on the build day. When a new advisory is published months later, we can **re-scan the saved `sbom.spdx.json`** against the fresh database and immediately know **which images are affected**, without pulling or rebuilding the image, and even if the image is no longer available.


--------

### Exercise 03:

- **(a)** We verified the image that is deployed (`origin/deploy:k8s/deployment.yaml`):

  ```text
  $ gh attestation verify oci://ghcr.io/meriem-boucherit/devops-project@sha256:a29bf1851fcbdf5a495cb577bf38d4dfbddec49ff0aea7a9e052ba58ba0234b0 --repo Meriem-Boucherit/devops-project
  Loaded digest sha256:a29bf1851fcbdf5a495cb577bf38d4dfbddec49ff0aea7a9e052ba58ba0234b0 for oci://ghcr.io/meriem-boucherit/devops-project@sha256:a29bf1851fcbdf5a495cb577bf38d4dfbddec49ff0aea7a9e052ba58ba0234b0
  Loaded 1 attestation from GitHub API

  The following policy criteria will be enforced:
  - Predicate type must match:................ https://slsa.dev/provenance/v1
  - Source Repository Owner URI must match:... https://github.com/Meriem-Boucherit
  - Source Repository URI must match:......... https://github.com/Meriem-Boucherit/devops-project
  - Subject Alternative Name must match regex: (?i)^https://github\.com/Meriem-Boucherit/devops-project/
  - OIDC Issuer must match:................... https://token.actions.githubusercontent.com

  ✓ Verification succeeded!

  The following 1 attestation matched the policy criteria

  - Attestation #1
    - Build repo:..... Meriem-Boucherit/devops-project
    - Build workflow:. .github/workflows/ci.yml@refs/heads/main
    - Signer repo:.... Meriem-Boucherit/devops-project
    - Signer workflow: .github/workflows/ci.yml@refs/heads/main
  ```

  The verification **succeeded**. The output proves that this image:
  - has the **digest** `sha256:a29bf1851fcbdf5a495cb577bf38d4dfbddec49ff0aea7a9e052ba58ba0234b0`,
  - has an attestation of type **SLSA provenance** (`https://slsa.dev/provenance/v1`),
  - was built from the **repository** `Meriem-Boucherit/devops-project` (owner `Meriem-Boucherit`),
  - was built by the **workflow** `.github/workflows/ci.yml` on **`refs/heads/main`**, from the **commit** `030cd5e432886062728d05d155b74a9d9896478a`,
  - was signed by that same repository and workflow (**signer = builder**),
  - has an identity token issued by the **OIDC issuer** `https://token.actions.githubusercontent.com`, which means that it was built by **GitHub Actions** and not on someone's laptop.

  The second command (`nginx:latest`) **fails** (`HTTP 404: Not Found`, `exit=1`), because no attestation from our repository exists for that image.


- **(b)** The attestation does **not** prove that the image is **safe**. It tells us **where the image comes from and how it was built**, but not that the code or its dependencies are free of bugs or vulnerabilities (for example, Grype found 88 high findings in the `1114f792` build of our own pipeline).


- **(c)** Nobody had to store a signing key because the signature uses **short-lived identity**, not a stored secret:

  - `id-token: write` allows the job to ask GitHub for a **short-lived OIDC token** that says "this is the run of workflow X, in repository Y, at commit Z".
  - **Sigstore** exchanges this token for a **temporary certificate**, which is used to sign the statement with a key that exists **only during the run**, and which is then thrown away.
  - Later, the verifier checks the certificate and the transparency log. There is **no long-lived key** that could be leaked or stolen.


--------

### Exercise 04:

- **(a)** A tag such as `:<sha>` is only a **name**, and a name can be **moved**: anyone who can push to the registry (or a compromised pipeline) can make the same tag point to **another image**. A **digest** is the **hash of the content** of the image: if the content changes, the digest changes. So **nobody can change what the digest points to**, and what we deploy is **exactly** the image that was attested (`sha256:a29bf185...a0234b0`).


- **(b)** The line currently deployed in `k8s/deployment.yaml` on the `deploy` branch is:

  ```yaml
  image: ghcr.io/meriem-boucherit/devops-project@sha256:a29bf1851fcbdf5a495cb577bf38d4dfbddec49ff0aea7a9e052ba58ba0234b0
  ```

  To keep the manifest readable for a person, we can add a **comment** at the end of the line with the human information, here the **commit** of `main` that produced the image:

  ```yaml
  image: ghcr.io/meriem-boucherit/devops-project@sha256:a29bf1851fcbdf5a495cb577bf38d4dfbddec49ff0aea7a9e052ba58ba0234b0 # 030cd5e432886062728d05d155b74a9d9896478a
  ```

  The commit message `deploy: pin the attested image by digest` and the `/version` endpoint also help to know which version is running.


--------

### Exercise 05:

- **(a)** The four DORA numbers of our team:

  | Metric | Value | Where it comes from | Assumption |
  |---|---|---|---|
  | **Deployment frequency** | **4 deployments in 5 days** (3 on 2026-12-04, 1 on 2026-12-08), about 0.8 per day | `git log origin/deploy --grep='^deploy:' --format='%ad' --date=short \| sort \| uniq -c` | One `deploy:` commit on `deploy` = one deployment (Argo CD syncs it). |
  | **Lead time for changes** | about **10 h 26 min** for the attestation change | Commit `46505c1` "ci: attest the image build" (2026-12-07 18:11:29) to the commit `deploy: pin the attested image by digest` (2026-12-08 04:37:03) | The first commit of the change is the start, the `deploy:` commit is the end. This time includes the pull request, the CI run and the waiting time. |
  | **Change failure rate** | **1 / 4 = 25%** | `git log origin/deploy --format='%ad %s' --date=iso \| grep -E 'deploy:\|Revert'`: one `deploy:` commit was reverted (*"inject 20% errors on /scoreboard"*) | A `Revert` of a `deploy:` commit means that this deployment failed. If we also count the rejected canary (`deploy: reject the canary`), it is 2 / 4 = 50%. |
  | **Time to restore** | about **10 min 29 s** | `deploy: inject 20% errors` at 05:04:45, then `Revert` at 05:15:14 on 2026-12-04 | The revert restores the service, and the time between the two commits is the time of the incident. |

  The `gh run list` output gives **10 success and 1 failure** on `main` (about 9% of CI failures), but a failed CI run is **not** a production failure, so we do not use it as the change failure rate.


- **(b)** The number that we **cannot measure honestly** is the **time to restore** (and, in part, the **change failure rate**). Git only shows a failure if somebody **wrote a Revert commit**. A fix-forward commit, a `deploy: reject the canary` commit, or a `kubectl rollout undo` done in the cluster (as in lab sheet 4) is not seen by the `grep Revert`. We also never recorded **when the problem started and when it was resolved**: the commit time is only an approximation.

  We should have recorded **incidents** with a **start time**, an **end time**, and the **deployment that caused them** (for example a simple incident file or issue per failure).


- **(c)** A team can deploy more often and make its software worse by:

  - **Splitting changes into tiny, empty or trivial deploys** (or deploying comments), only to increase the number, while real changes stay as slow as before.
  - **Skipping the quality gates** (tests, review, scans) to go faster, so unfinished or broken code reaches production and users get more bugs.


--------


### Screenshots Links:
#### Setup (before Part A):
![setup](tp6_screenshots/screenshot1.jpg)
![setup](tp6_screenshots/screenshot2.jpg)
![setup](tp6_screenshots/screenshot3.jpg)
![setup](tp6_screenshots/screenshot4.jpg)
![setup](tp6_screenshots/screenshot5.jpg)
![setup](tp6_screenshots/screenshot6.jpg)
![setup](tp6_screenshots/screenshot7.jpg)
![setup](tp6_screenshots/screenshot8.jpg)


#### Part A:
![part A](tp6_screenshots/screenshota1.jpg)


#### Part B:
![part B](tp6_screenshots/partb.jpg)
![part B](tp6_screenshots/partb1.jpg)
![part B](tp6_screenshots/partb2.jpg)
![part B](tp6_screenshots/partb3.jpg)


#### Part C:
![part C](tp6_screenshots/partc1.jpg)
![part C](tp6_screenshots/partc2.jpg)


#### Part D:
![part D](tp6_screenshots/partd1.jpg)
![part D](tp6_screenshots/partd2.jpg)
![part D](tp6_screenshots/partd3.jpg)


#### Part E:
![part E](tp6_screenshots/parte1.jpg)
