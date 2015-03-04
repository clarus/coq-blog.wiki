We will explain how to write scripts in [Coq](https://coq.inria.fr/) with the example of [repos2web](https://github.com/clarus/repos2web), a website generator. This generator parses an [OPAM](http://opam.ocaml.org/) repository with Coq packages (for example, the [repo-stable](https://github.com/coq/repo-stable)) and generates an HTML page (see the [repo-stable page](http://clarus.github.io/repos2web/)).

## Get started
We first create an empty Coq project. Add the following files in a new directory:
* `configure.sh`:

    #!/bin/sh

    coq_makefile -f Make -o Makefile

* `Make`:

    -R src Repos2Web

    src/Main.v

* `src/Main.v`:Require Import Coq.Lists.List.
Require Import Io.All.
Require Import Io.System.All.
Require Import ListString.All.

Import ListNotations.
Import C.Notations.

(** The main function. *)
Definition main (argv : list LString.t) : C.t System.effects unit :=
  System.log (LString.s "test").

(** The extracted program. *)
Definition repos2web := Extraction.run main.
Extraction "extraction/repos2web" repos2web.

* `extraction/Makefile`:

build:
	ocamlbuild repos2web.native -use-ocamlfind -package io-system

clean:
	ocamlbuild -clean

Install the [coq:io:system](https://github.com/clarus/io-system) package with [OPAM](http://coq-blog.clarus.me/use-opam-for-coq.html) to enable the system effects:

    opam repo add coq-stable https://github.com/coq/repo-stable.git
    opam install coq:io:system

Compile your Coq code to [OCaml](http://ocaml.org/):

    ./configure.sh
    make

Compile and run the generated OCaml:

    cd extraction/
    make
    ./repos2web.native

This should print you the message `test`!
