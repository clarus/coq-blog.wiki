[OPAM](http://opam.ocamlpro.com/) is the package manager for [Coq](https://coq.inria.fr/), providing today [28 stable](https://github.com/coq/repo-stable/tree/master/packages) and [346 unstable](https://github.com/coq/repo-unstable/tree/master/packages) packages (counting two different versions of a package as two different packages). This number is growing, so we needed a bench system to automatically check that all packages are compiling. The [bench system](http://coq-bench.github.io/) will help both:

* packages developers, to check that their programs are compiling with correct dependency constraints;
* Coq developers, to monitor the changes breaking compatibility.

## Use the bench
The results of the bench are available on [coq-bench.github.io](http://coq-bench.github.io/), using the two installation strategies `clean` and `tree`. The results are presented in a colored table with the installation times for valid packages. The best column is the best score obtained for each package.

We check:
* that packages are well-formed, using our [lint](https://github.com/coq-bench/run/blob/master/lint.rb) checker
* the installation of dependencies (with a timeout of 5 minutes)
* the installation of the package (with a timeout of 30 minutes)
* the removing of the package (by comparing the list of files before installation and after removing)

We record the duration of each operation and compute the installation size.

Because your dependencies may evolve, it is good practice to regularly check the bench results for your packages. The `clean` strategy installs each package in a clean environment whereas the `tree` strategy installs as many packages as possible before to remove incompatible ones. In practice, the `tree` strategy yields more errors because packages are tested in an environment polluted by many other packages.

## Architecture
The bench system is hosted on GitHub in the organization [coq-bench](https://github.com/coq-bench). There are four projects:
* [run](https://github.com/coq-bench/run): run the benchmarks
* [database](https://github.com/coq-bench/database): the backup of the benchmarks
* [make-html](https://github.com/coq-bench/make-html): generate the web pages
* [coq-bench.github.io](https://github.com/coq-bench/coq-bench.github.io): the website itself

### Run
### Database
### Make HTML
### coq-bench.github.io

## Strategies
### Clean
### Tree

## Related work
* [OPAM Weather Service](http://ows.irill.org/)
* [OPAM Bulk](http://www.recoil.org/~avsm/opam-bulk/)