# Contributing to MCX Admin for OpenMCS (formerly OpenMCX)

Thank you for helping. This file says how a change gets into openmcs-admin, the administration of the OpenMCS MCx
system. The same steps for every OpenMCS repository are on
[openmcs.com/community/contribute](https://openmcs.com/community/contribute/).

## 1. Before you start

- For anything larger than a small fix, open an issue first, or write to contact@openmcs.com, so the approach is agreed
  before you spend time on it.
- Read [how to build and test](BUILD.md), the [coding style](CODING_STYLE.md), [usage](USAGE.md) and
  [operations](OPERATIONS.md). The design of each part is in the slice documents
  ([A](SLICE_A.md), [B](SLICE_B.md), [C](SLICE_C.md)).

## 2. Contributor licence agreement

A pull request can be merged only once its author is covered by a signed contributor licence agreement. Sign once; it
covers every OpenMCS repository.

- [Individual CLA](https://openmcs.com/community/contribute/cla-individual/): you contribute on your own behalf.
- [Entity CLA](https://openmcs.com/community/contribute/cla-entity/): an organisation lets its people contribute and
  lists who is covered.

## 3. Build and test

Everything builds in the OpenMCS development image, with a throwaway MySQL 8.0 for the store and API tests; nothing is
installed on the host ([docs/BUILD.md](BUILD.md)):

```bash
tools/test                                                        # vet, build bin/, all tests
MCXADMIN_SITES=../openmcs-server/artifacts/regress-<run> tools/test    # plus the golden check on those site.json files
```

Every change comes with the tests that prove it. Changes that affect what the servers read from MCX Admin are also
checked against an openmcs-server lab.

## 4. Style

Follow the OpenMCS coding style (openmcs-server `docs/CODING_STYLE.md`, summarised in
[docs/CODING_STYLE.md](CODING_STYLE.md)). `tools/format` and `tools/lint` run the same Go configuration
(`tools/golangci.yml`) as openmcs-server. Cite the specification clause a function implements, and mark deviations.

## 5. Commits and pull requests

- Work on a branch off `main`.
- A commit subject is the area, a colon and what changes, stated as behaviour. The body explains why and says how the
  change was verified.
- The pull request says what changed, why, and which tests you ran. A maintainer reviews it; once accepted it is merged
  to `main`.

## 6. Licence

MCX Admin is licensed under the GNU Affero General Public License v3 ([LICENSE](../LICENSE), [NOTICE](../NOTICE)). Your
contribution is distributed under the same licence, and under the terms of the contributor licence agreement you
signed.

## 7. Questions

Open an issue, or write to contact@openmcs.com.
