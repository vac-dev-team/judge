# judge

The checks that decide what merges in `vac-dev-team` repositories, and the waivers those checks accept.

- `.github/workflows/check.yml`: the workflow the organization's `protected main` ruleset requires on product repositories. It runs on pull requests and in the merge queue.
- `waivers/`: one file per repository. A check that would refuse a change reads its waivers from here, never from the repository under review, so a change cannot waive itself.

A repository does not copy these files. The ruleset names this repository, and GitHub runs the workflow from here.
