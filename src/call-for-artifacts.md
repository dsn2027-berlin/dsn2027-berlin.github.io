---
layout: content-page.njk
title: Call for Artifacts
pageTitle: DSN 2027 Call for Artifacts
kicker: Calls
intro: Authors of every paper accepted to the DSN 2027 research track, in all paper categories, can submit their code and datasets for artifact evaluation. DSN 2027 takes place June 22–25, 2027 in Berlin.
description: DSN 2027 artifact evaluation badges, submission requirements, evaluation process, important dates, and Artifact Evaluation Committee nominations.
permalink: /call-for-artifacts/
---

DSN supports open science. The artifact track has two goals: to give readers more confidence in a paper's claims and results, and to make tools and datasets available for future research. Evaluation is optional and does not affect the acceptance decision for the paper.

### Badges

DSN is sponsored by IEEE, so artifacts earn the [IEEE Xplore reproducibility badges](https://ieeexplore.ieee.org/Xplorehelp/overview-of-ieee-xplore/about-content#reproducibility-badges), shown on the paper's page in the digital library. Authors may apply for any combination of the three badges below.

| Badge | What the committee certifies | Also implies |
| ----- | ---------------------------- | ------------ |
| Available | The code or data, with its documentation, is complete, consistent with the paper, and archived so others could use it to reproduce the results. | — |
| Reviewed | The artifact is complete, runs, and produces the outputs the paper describes. | Available |
| Reproducible | An independent evaluator regenerated the paper's computational results using the authors' code, data, methods and conditions. | Reviewed, Available |

An artifact can be code, a dataset, or both, and one paper may have one of each. IEEE also defines a Replicated badge, which is reserved for independent replication studies and is not awarded through this process.

### Submitting an artifact

Artifact submission has two steps: a declaration with the paper, and the artifact itself after acceptance.

1. **With the research paper (December 2, 2026).** Indicate in the paper submission form whether you intend to submit an artifact, and whether it will be code, a dataset, or both. This answer is not binding; you are allowed to change your mind later.
2. **After acceptance (see Important dates).** Submit your artifact through [EasyChair](https://easychair.org/conferences/?conf=dsn2027) and select **DSN 2027 - Artifacts Track**.

The artifact must be archived on [Zenodo](https://zenodo.org/) or [Figshare](https://figshare.com/). Both are open-access repositories that guarantee long-term storage and issue a DOI, which is a more stable reference than a URL. Submissions hosted only on GitHub or another software development platform are not accepted. You are welcome to keep a copy there as well, but the archived version with a DOI is the one that is evaluated and cited.

No information about artifact submissions or their evaluation is shared with the research track program committee.

### Conflicts of interest

Authors and AEC members must declare conflicts of interest during submission and bidding. A conflict exists with anyone who:

- shares an institutional affiliation with an author at the time of submission;
- has collaborated or published with an author in the last two years;
- was an advisor or advisee of an author; or
- is a relative or close personal friend of an author.

For any other potential conflict, explain it to the artifact track chairs. AEC members with a conflict, including chairs, are excluded from all discussion of that artifact.

**Artifacts by committee members.** AEC members and artifact track chairs may submit artifacts for their own accepted papers. These artifacts are assigned and overseen by a non-conflicted chair, and conflicted members are excluded from the committee's discussion of them. If every artifact track chair is conflicted, the research track chairs appoint an independent handler.

### Confidentiality

AEC members must keep papers, artifacts, reviews and discussions confidential, and may not share them outside the committee.

### What evaluators check

The AEC awards each badge using the questions below. Authors should use them as a checklist before submitting.

**Available**

- The artifact is archived on Zenodo or Figshare with a DOI.
- It is complete and consistent with the paper.
- It has user documentation, for example command-line usage.
- It could support reproducing the paper's results, even if the evaluator cannot run it.
- It carries a license that lets researchers reuse and extend it. Creative Commons licenses are a common choice for data.

**Reviewed**

- Configuration and installation are documented, including external dependencies and supported environments.
- A minimal working example is provided, and the evaluator can run it.
- The internals are documented well enough for other researchers, for example the module and folder layout and comments on non-obvious code.

**Reproducible**

- The documentation lists which claims of the paper the artifact reproduces, and how.
- The experiments run automatically, within reasonable human effort, time and compute.
- The results support the paper's claims.

**Practical advice**

- Virtual machines and containers are welcome. Include the source code and scripts used to build them.
- Keep dependencies and hardware requirements to a minimum.
- Give step-by-step instructions to install and run the artifact, and test them on a clean machine.
- For each step, state the expected output and the estimated human and compute time.

Further reading: [DSN artifact evaluation guidelines](https://www.linkedin.com/posts/robertonatella_dsn-2024-artifact-evaluation-guidelines-activity-7156309130809425920-lcJA), [Artifact Evaluation: Tips for Authors](https://blog.padhye.org/Artifact-Evaluation-Tips-for-Authors/), [HOWTO for AEC Submitters](https://docs.google.com/document/d/1pqzPtLVIvwLwJsZwCb2r7yzWMaifudHe1Xvn42T4CcA/edit).

### Evaluation process

Evaluation is single-blind and starts only after the research track has made its acceptance decisions. The research track chairs pass accepted papers to the AEC; nothing about the evaluation flows back to the research track program committee. Authors must be available to answer evaluators' questions quickly.

1. **Kick-the-tires.** Evaluators check that they can access the artifact, build it, and run a minimal example. Authors can fix blocking problems found in this phase.
2. **Full evaluation.** After kick-the-tires, communication is limited to clarifying how to read results and fixing minor issues in the submitted materials.
3. **Decision.** The committee discusses each artifact and awards badges. Every review includes feedback for the authors.

Prepare the artifact so evaluators can finish without contacting you. The best test is to follow your own instructions, exactly as written, on a fresh setup.

**Hardware and long experiments.** Most artifacts should run on a reasonably recent laptop or desktop. If yours needs special hardware, make it runnable on a community research testbed or provide remote access, for example over SSH, without revealing evaluators' identities. If reproducing all results takes a long time, as with large fault-injection campaigns, provide a shortcut or a sampled subset that evaluators can run in reasonable time.

### Distinguished Artifact Award

Every submitted artifact is considered for the [Distinguished Artifact Award](/awards/distinguished-artifact-award/), chosen by the AEC. The committee looks for the artifact that:

- is the most reproducible, easiest to use and best documented;
- makes it easiest for other researchers to build on its functionality; and
- most substantially supports the claims of its paper.

The committee expects to give at most one award and may give none if no artifact meets these criteria.

### Important dates

Artifacts are due one week after paper notification, on March 25, 2027. All deadlines are Anywhere on Earth (AoE).

| Date | Milestone | Track |
| ---- | --------- | ----- |
| November 2026 | AEC nominations open | Artifacts |
| December 2, 2026 | Paper submission, including artifact intent and type | Research |
| January 2027 | AEC finalized | Artifacts |
| March 18, 2027 | Author notification | Research |
| March 25, 2027 | Artifact submission deadline | Artifacts |
| April 1, 2027 | End of kick-the-tires phase | Artifacts |
| April 22, 2027 | Badge decisions and Distinguished Artifact Award notified | Artifacts |
| April 24, 2027 | Camera-ready deadline | Research |
| June 22–25, 2027 | DSN 2027, Berlin | Conference |

### Join the Artifact Evaluation Committee

We welcome nominations and self-nominations for the AEC. The nomination form link will be added when available. We especially invite early-career researchers, including PhD students in their second year or later, working on any topic covered by DSN.

Each member evaluates one or two artifacts, at roughly four hours per artifact. For each one, you will check its availability, functionality and, where requested, whether it reproduces the paper's results. You will discuss artifacts with other members, interact anonymously with authors when something does not work, and write a review with constructive feedback that informs the badge decision.

Please make sure you have time for bidding, reading the assigned papers, evaluating artifacts and joining online discussion around the dates above. All committee work happens online, so you can join from anywhere. You must carry out evaluations independently and keep all materials within the committee, as described under Confidentiality.

### Artifact track chairs and contact

- Andrea Ceccarelli, University of Florence, Italy
- Zitao Chen, University of Kansas, USA
- Vincent Ulitzsch, MIT, USA

For questions or problems, email [artifacts@dsn.org](mailto:artifacts@dsn.org).
