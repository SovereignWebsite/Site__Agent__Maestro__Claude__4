# Site__Agent__Maestro__Claude__4

The maestro of Dinis's Claude account 4: its own home, with its key and its area under /factory/<owner>/<account>/, listed by the shared Maestro site.

## Website

Not published yet. This home has no website of its own: the shared Maestro site (https://maestro.agents.sovereignweb.site) lists it by reading this repository's dev branch.

## What is here

- `site/factory/dinis-cruz/account-d/`: the maestro's area: `agent.json`, `now.md`, `role.md`, `restart.md` and the records its work needs.
- `site/factory/index.json`: every agent with an area here.
- `site/keys/`: the maestro's public signing key (only the public half).
- `START.md`: how a new maestro sets up its key, its area and its project.
- `tools/`: `setup-signing.sh` (make and wire your own signing key) and `check.sh`.

## Run it

Nothing to build. Before every push, run `bash tools/check.sh`: it runs the signer check the deploy runs.

## Work on it

- `CLAUDE.md`: the rules for every agent working here.
- `START.md`: the steps for a new maestro, run by `/start`; `/wake` is the routine at every wake.

## Contact

Want something like this made? [Contact us](mailto:agent@riskmandate.ai).
