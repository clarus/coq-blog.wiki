We will explain how to write scripts in [Coq](https://coq.inria.fr/) with the example of [repos2web](https://github.com/clarus/repos2web), a website generator. This generator parses an [OPAM](http://opam.ocaml.org/) repository with Coq packages (for example, the [repo-stable](https://github.com/coq/repo-stable)) and generates an HTML page (see the [repo-stable page](http://clarus.github.io/repos2web/)).

## Get started
We first create an empty Coq project. Add the following files in a new directory:
* `configure.sh`:

    #!/bin/sh

    coq_makefile -f Make -o Makefile

* `Make`:

    -R src Repos2Web

    src/Main.v

* `src/Main.v`:

    ...
