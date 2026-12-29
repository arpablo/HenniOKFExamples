# Example bundles

Bundles in the [Open Knowledge Format](https://okf.md) to try the OKF
Viewer with. Each folder is one bundle. All of them are read as OKF 0.3
and are conformant.

| Folder | What it is | License |
| --- | --- | --- |
| `okf-acme-retail/` | the example bundle of the OKF project: tables, metrics, policies, skills and Attested Computations of an invented retailer, with trust fields | Apache 2.0 |
| `okf-ga4/` | the example bundle of the OKF project over the Google Analytics 4 sample data set | Apache 2.0 |
| `okf-stackoverflow/` | the example bundle of the OKF project over the Stack Overflow data set | Apache 2.0 |
| `okf-crypto-bitcoin/` | the example bundle of the OKF project over the Bitcoin blockchain data set | Apache 2.0 |
| `fina-s1/` | "Portafilter espresso machine Fina S1": the operating manual of an invented espresso machine in 32 pages, with photos, warning blocks, a glossary and trust fields | CC BY 4.0 |
| `fina-s2/` | "Portafilter espresso machine Fina S2": the manual of a variant of the Fina S1 with a steam boiler in place of the thermoblock; most pages are those of `fina-s1` | CC BY 4.0 |
| `fina-s1-scp/`, `fina-s2-scp/` | copies of `fina-s1` and `fina-s2` that use the OKF Structured Concept Profile (draft 0.2): the map `x-okf-scp` with a concept id (`urn:uuid:…`) and a revision on every concept; pages with the same text in both manuals share their id, the others of the Fina S2 name their page of the Fina S1 with `variant-of`. Both hold the same map `first-espresso.md`, a reading path for the first cup (`type: OKF-Map`). Their safety messages are pages of the type `OKF-Hazard` under `safety/hazards/`, and the pages they belong to name them with the relation `has-hazard` and embed each where it stood in the text, with a link of the title `embed` | CC BY 4.0 |
| `fina-s1-scp-de/`, `fina-s2-scp-de/` | German translations of `fina-s1-scp` and `fina-s2-scp` as parallel bundles: every page carries the concept id, revision and relations of its English page, the root the language `de`, so the viewer shows both languages as one concept. Pages the two manuals share read the same in both translations | CC BY 4.0 |
| `fina-scp-combined/` | the four bundles above with the profile in one bundle, a folder for each, the German pages with the language `de`. A page that is the same for both machines stands only once, in the folder of the Fina S1. One map for each former bundle gives its manual (`maps/`). The links of six pages of the Fina S2 to shared pages find no target (`link-broken`), because a link keeps the text of its former bundle | CC BY 4.0 |
| `okf-review-skills/` | "Skills for OKF bundles": four skills for an agent, each a concept of the type `OKF-Skill`. One writes or extends a bundle, three review one against OKF 0.3, against the OKF Structured Concept Profile and against a set of writing rules. A concept of the type `OKF-Plugin` names two of the reviews, and a guide says how to use them. The viewer offers them as plugins for Claude Code and Codex at `/plugins` | CC BY 4.0 |
| `my-virtual-gallery/` | "My Virtual Gallery": the most famous paintings since 1500 with their painters, styles and museums, six pages on the art market and two maps, a history of painting and paintings as investments | texts CC BY 4.0, each image its own licence (`image-credits.md` in the bundle) |
| `my-cookbook/` | "My Cookbook": twenty recipes from twelve countries, a page for each of the 76 ingredients and 26 kitchen tools, and nine maps, such as recipes by origin, by season and by time, and a path to a first carbonara | CC BY 4.0 |
| `my-vocabulary/` | "My Vocabulary": what the types and tags of these bundles mean and which other names they have, 27 types and 76 tags, to be chosen as the shared vocabulary of a library | CC BY 4.0 |
| `build-a-cookbook/` | "Build a cookbook": a tutorial that explains OKF and what it gives its readers, builds such a bundle in seven steps with one recipe as its example, and has a map as the path through it | CC BY 4.0 |

Where they come from and what was changed is in
[THIRD-PARTY.md](THIRD-PARTY.md).

To add this folder to an OKF Viewer, add a source of the kind Git with
these values:

| Field | Value |
| --- | --- |
| URL | `https://github.com/arpablo/HenniOKFExamples` |
| Branch | `main` |
| Path | `bundles` |
| Holds | one bundle per folder |
