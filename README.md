# ATP031 — Kubernetes Fundamentals

An Astrona **training path**: a course track that groups training series
(`ATSxxx`) as its domains. Each stage in `path.yaml` is one domain and points
at the repository that teaches it. The track has no certification exam of its
own, so the domains and weights are Astrona's own and `examPreparation` is
off. Each module maps to a competency of the Kubernetes and Cloud Native
Associate (KCNA) curriculum: the track is the bridge to KCNA preparation and
the CNCF tracks. It assumes the learner has finished the Foundation courses.

| Stage | Domain | Weight | Content | Status |
| --- | --- | --- | --- | --- |
| STG001 | Why Kubernetes And Cloud Native | 10 % | [ATS164](https://github.com/astrona-io/ATS164) | Alpha, labs not yet tested |
| STG002 | Kubernetes Architecture | 15 % | [ATS165](https://github.com/astrona-io/ATS165) | Alpha, labs not yet tested |
| STG003 | kubectl And The API | 10 % | [ATS166](https://github.com/astrona-io/ATS166) | Alpha, labs not yet tested |
| STG004 | Workloads | 25 % | [ATS167](https://github.com/astrona-io/ATS167) | Alpha, labs not yet tested |
| STG005 | Networking, Configuration And Storage | 25 % | [ATS168](https://github.com/astrona-io/ATS168) | Alpha, labs not yet tested |
| STG006 | Delivering And Running Apps | 15 % | [ATS169](https://github.com/astrona-io/ATS169) | Alpha, labs not yet tested |

Versions: Kubernetes v1.35.0 (`kindest/node`), kind v0.31.0, Envoy Gateway
v1.10.0, Flux v2.10.1 and metrics-server v0.9.0. The source for every fact is
the Kubernetes documentation, <https://kubernetes.io/docs/>, and the
documentation of each project.

The site picks it up through [astrona-content](https://github.com/astrona-io/astrona-content):
a file in `courses/` that points at this repository, and the content sync
builds the course — one section per stage, one module per `modules:` entry of
the stage repository's `astrona.yaml`, with the readings, playgrounds and labs
each module lists.
