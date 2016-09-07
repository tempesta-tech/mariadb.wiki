# Development guidelines
## Development branches
### Trunk: natsys/trunk

Main development branch. All development is accumulated into this branch.

### Upstream fixes: natsys/upstream

General fixes compatible with upstream should be merged into this branch from where upstream developers can easily pick them.

### Release branches

Each release, i.e the version publicly used (1.0, not 0.1) should have its own branch to go through the stabilizing process (accumulate bug fixes, new features are generally prohibited). Release branches are named like this:

```
natsys/1.0
natsys/2.0
```

Bugfix releases are fixated inside release branches as tags with minor version counter (e.g. 1.1, 1.2, 2.1).

### Developer branches

Any developer can have his own personal fork where he can create as many branches as he wants. He can then issue merge requests to merge his branch into trunk. Commits that break the integrity of product (produce compilation or runtime errors) should go to separate branch.

## Coding guidelines

All code committed to trunk should conform to [MySQL General Development Guidelines](https://dev.mysql.com/doc/internals/en/general-development-guidelines.html).

## Links
* [TR: SQL support for time-related information (PDF)](http://jtc1sc32.org/doc/N2401-2450/32N2439-text_for_ballot-PDTR_19075-2.pdf)
* [MySQL Internals Manual](https://dev.mysql.com/doc/internals/en/)
