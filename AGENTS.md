# UNITE repository instructions

Before changing this repository, read the shared UNITE instructions and
relevant project documentation maintained in
[dkfz-unite/.github](https://github.com/dkfz-unite/.github/blob/main/README.md).

1. Prefer the local shared checkout: `../unite-meta/AGENTS.md`, relative to this
   repository root. A sibling `.github/AGENTS.md` or a user-provided path is also
   valid. Resolve its document links relative to that shared checkout.
2. Read the shared `AGENTS.md`, project overview, repository map, and topic
   documents relevant to the task, following the shared README's task index.
3. If no shared checkout is accessible, use the GitHub versions beginning with
   [shared AGENTS.md](https://github.com/dkfz-unite/.github/blob/main/AGENTS.md).
   If those are unavailable too, report the missing context and proceed only
   with what local documentation/code establishes; do not invent shared rules.
4. Read this repository's README and relevant local docs; inspect Git status.
   More specific instructions here supplement the shared guidance.

Keep common rules in `.github`; keep component details in this repository.

## Donors feed

Status: reviewed with the owner (2026-10-12).

The donors feed ingests donors with clinical data, project and study
assignments, and treatments; writes them to the domain database; and builds the
donors **and projects** indexes. It follows the same pattern as the
[omics feed](../unite-feed-omics/AGENTS.md) (submission staging, review, SQL
writers, indexing workers), without annotation or resources. Background:
[Data ingestion](../unite-meta/docs/data-ingestion.md),
[Processing pipeline](../unite-meta/docs/processing-pipeline.md),
[Domain model](../unite-meta/docs/domain.md#projects-and-visibility).

### Projects

| Project | Contents |
| --- | --- |
| `Unite.Donors.Feed.Web` | Controllers, submission models (donors, treatments), Mongo staging, workers and handlers (submissions, donors indexing, projects indexing) |
| `Unite.Donors.Feed` | SQL writers (`DonorsWriter`, `TreatmentsWriter`), `DonorsRemover`, `ProjectsRemover`, repositories |
| `Unite.Donors.Indices` | Donor and project index creators (`ProjectIndexCreator` also computes project statistics and members) |

There are no test projects.

### Build and run

All projects target .NET 11 (`net11.0`) and the Dockerfile uses the
`aspnet:11.0`/`sdk:11.0` images, so local builds need the .NET 11 SDK.

```sh
dotnet build Unite.Donors.Feed.slnx
dotnet run --project Unite.Donors.Feed.Web --launch-profile Unite.Donors.Feed.Web
```

- Local URL `http://localhost:5100`; Docker `donors.feed.unite.net`. Needs
  PostgreSQL, MongoDB and Elasticsearch.
- To test against the running platform, stop `unite.feed.donors` first; see
  [Running a service locally](../unite-meta/docs/development-validation.md#running-a-service-locally-instead-of-its-container).

### Configuration and API

Environment variables are in the [README](README.md); endpoints and models in
[Docs/api.md](Docs/api.md). Routes, task types and write semantics:

| Route | Task type | Notes |
| --- | --- | --- |
| `api/entries[/tsv]` | `DON` | Donor and clinical data, upsert. Projects follow the rules below; provided `studies` and `treatments` replace the donor's previous ones |
| `api/treatments[/tsv]` | `DON_TRT` | Treatments, replaced per donor |
| `api/entry/{id}` (DELETE) | – | Deletes a donor with its data and index entry |
| `api/project/{id}` (DELETE) | – | Deletes a project and its index entry |
| `api/indexing/donors`, `api/indexing/projects` (POST) | – | Administrator reindexing |
| `api/indexing/projects/{id}` (POST) | – | Reindexes one project without dropping the index; used by Composer's project admin endpoints |

`review=false` creates the submission task as `Prepared`. Replacing the
provided studies and treatments while keeping omitted ones is correct (owner,
2026-10-12). A general switch to "replace" semantics for all
data except SM is under consideration (Improvements and Ideas, dkfz-unite/unite-tracking#35).

### Projects and visibility

Intended project assignment (owner, 2026-10-12; the current code does not
implement it yet, dkfz-unite/unite-tracking#90, do not change it without that issue):

- a new donor without projects goes to the default project `Other`;
- given projects are existing ones, or new ones created **private**, and are
  **merged** with the donor's assignments, never replaced: two projects may
  share a donor and submit it independently;
- `Other` is a placeholder for "no project yet": it is removed when the donor
  gets a real project;
- omitted projects leave an existing donor's assignments unchanged;
- data is opened by making a project public, not by moving donors.

- Projects named in a submission are created if missing, **private**; only the
  default project `Other` is created public (`ProjectRepository.IsDefault`).
  See [Projects and visibility](../unite-meta/docs/domain.md#projects-and-visibility).
- The projects index carries visibility and members; Composer's project admin
  endpoints (members, `is-public`) change SQL and then call this feed's
  single-project reindexing (`api/indexing/projects/{id}`). Keep that endpoint
  working when changing project indexing.
- Whether other feeds' submissions should wait for pending donor submissions,
  so that donors get their real projects before other data creates them in
  `Other`, is under consideration by the owner; see the omics feed notes.

### Shared libraries

`Unite.Data.Context` 13.0.0, `Unite.Indices.Context` 14.0.0, `Unite.Cache` 2.0.0
(the .NET 11 versions), `Unite.Essentials.Tsv` 4.1.0 (latest 4.2.0).

### CI

`docker-images.yml` builds amd64 and arm64 images under one manifest on pushes
to `main`.

### Known issues

Defects are tracked in the private `dkfz-unite/unite-tracking`; see the shared
[Track defects](../unite-meta/AGENTS.md#track-defects).
