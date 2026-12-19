# awesome-coq

A curated list of awesome Coq frameworks, libraries and software.

* Learning and Reference
	* [Tutorials and Books](#tutorials-and-books)
	* [Examples and Exercises](#examples-and-exercises)
* Language and Tooling
	* [Compilers and Interpreters](#compilers-and-interpreters)
* Networking and Distributed
	* [Distributed Systems](#distributed-systems)
* User Interface
	* [Applications and End User Tools](#applications-and-end-user-tools)
* Utilities
	* [General Purpose Libraries](#general-purpose-libraries)
* Science and Math
	* [Mathematics](#mathematics)
	* [Formal Methods and Proofs](#formal-methods-and-proofs)
* [Other](#other)

## Learning and Reference

### Tutorials and Books

* [rocq-community/rocq-tricks](https://github.com/rocq-community/rocq-tricks) - Tricks you wish the Coq manual told you [maintainer=@tchajed]
* [ilyasergey/pnp](https://github.com/ilyasergey/pnp) - Lecture notes for a short course on proving/programming in Coq via SSReflect.
* [xavierleroy/cdf-mech-sem](https://github.com/xavierleroy/cdf-mech-sem) - Coq development for the course "Mechanized semantics", Collège de France, 2019-2020
* [tchajed/iris-simp-lang](https://github.com/tchajed/iris-simp-lang) - We define a simple programming language, simp_lang, then instantiate Iris to verify simple simp_lang programs with concurrent separation logic.
* [rocq-community/semantics](https://github.com/rocq-community/semantics) - A survey of semantics styles in Coq, from natural semantics through structural operational, axiomatic, and denotational semantics, to abstract interpretation [maintainer=@k4rtik]
* [philzook58/nand2coq](https://github.com/philzook58/nand2coq) - Build an educational formally verified version of the Nand 2 Tetris course using Coq (and other formal tools).
* [anton-trunov/coq-lecture-notes](https://github.com/anton-trunov/coq-lecture-notes) - Coq Lecture Notes (WIP)
* [tchajed/ltac2-tutorial](https://github.com/tchajed/ltac2-tutorial) - Ltac2 tutorial
* [arthuraa/poleiro](https://github.com/arthuraa/poleiro) - A blog about Coq
* [xavierleroy/cdf-program-logics](https://github.com/xavierleroy/cdf-program-logics) - Companion Coq development for Xavier Leroy's 2021 lectures on program logics
* [choukh/Baby-Set-Theory](https://github.com/choukh/Baby-Set-Theory) - Coq集合论中文教程
* [vlopezj/coq-course](https://github.com/vlopezj/coq-course) - Coq course at Chalmers CSE
* [codyroux/broad-coq-tutorial](https://github.com/codyroux/broad-coq-tutorial) - Some unstructured notes concerning the Broad tutorial to take place in March 2020
* [rocq-prover/platform-docs](https://github.com/rocq-prover/platform-docs) - A project of short tutorials and how-to guides for Coq features and Coq Platform packages.
* [xavierleroy/cdf-sem-meca](https://github.com/xavierleroy/cdf-sem-meca) - Développement Coq pour le cours "Sémantiques mécanisées", Collège de France, 2019-2020
* [rocq-community/hoare-tut](https://github.com/rocq-community/hoare-tut) - A Tutorial on Reflecting in Coq the generation of Hoare proof obligations [maintainer=@k4rtik]
* [mgrabovsky/fm-notes](https://github.com/mgrabovsky/fm-notes) - Unassorted scribbles on formal methods, type theory, category theory, and so on, and so on *(archived)*

### Examples and Exercises

* [Lysxia/advent-of-coq-2018](https://github.com/Lysxia/advent-of-coq-2018) - Advent of Code 2018, in Coq! (https://adventofcode.com/2018)
* [rocq-community/coq-art](https://github.com/rocq-community/coq-art) - Coq code and exercises from the Coq'Art book [maintainers=@ybertot,@Casteran]
* [marshall-lee/software_foundations](https://github.com/marshall-lee/software_foundations) - My solutions to Software Foundations course in Coq proof assistant.
* [rocq-community/rocq-program-verification-template](https://github.com/rocq-community/rocq-program-verification-template) - Template project for program verification in the Rocq Prover, showcasing reasoning on CompCert's Clight language using the Verified Software Toolchain [maintainer=@palmskog]
* [mmcco/verified-parser-example](https://github.com/mmcco/verified-parser-example) - A minimal example of a formally verified parser using ocamllex and Menhir's Coq backend.

## Language and Tooling

### Compilers and Interpreters

* [AbsInt/CompCert](https://github.com/AbsInt/CompCert) - The CompCert formally-verified C compiler
* [jasmin-lang/jasmin](https://github.com/jasmin-lang/jasmin) - Language for high-assurance and high-speed cryptography
* [antalsz/hs-to-coq](https://github.com/antalsz/hs-to-coq) - Convert Haskell source code to Coq source code *(archived)*
* [CertiRocq/certirocq](https://github.com/CertiRocq/certirocq) - A Verified Compiler for Gallina, Written in Gallina
* [mit-plv/koika](https://github.com/mit-plv/koika) - A core language for rule-based hardware design 🦑
* [ymherklotz/vericert](https://github.com/ymherklotz/vericert) - A formally verified high-level synthesis tool based on CompCert and written in Coq.
* [plclub/hs-to-rocq](https://github.com/plclub/hs-to-rocq) - Convert Haskell source code to Coq source code.
* [mit-plv/rupicola](https://github.com/mit-plv/rupicola) - Gallina to Bedrock2 compilation toolkit
* [INRIA/velus](https://github.com/INRIA/velus) - A Lustre compiler in Coq
* [sigurdschneider/lvc](https://github.com/sigurdschneider/lvc) - LVC verified compiler
* [formal-land/rocq-of-python](https://github.com/formal-land/rocq-of-python) - Translate Python code to Rocq code for formal verification. Applied to the reference implementation of the Ethereum VM in Python (WIP, in pause)
* [pedrotst/coquedille](https://github.com/pedrotst/coquedille) - A Coq to Cedille compiler written in Coq
* [peregrine-project/peregrine-tool](https://github.com/peregrine-project/peregrine-tool) - Verified compiler from LambdaBox to WebAssembly, C, Rust, and OCaml
* [AU-COBRA/coq-rust-extraction](https://github.com/AU-COBRA/coq-rust-extraction) - Coq plugin for extracting Rust code
* [coq-ext-lib/coq-compile](https://github.com/coq-ext-lib/coq-compile) - A compiler for Coq *(archived)*
* [smorimoto/coq-to-ocaml-to-js](https://github.com/smorimoto/coq-to-ocaml-to-js) - Proof of concept to generate safe and fast JavaScript

## Networking and Distributed

### Distributed Systems

* [uwplse/verdi](https://github.com/uwplse/verdi) - A framework for formally verifying distributed systems implementations in Coq
* [mit-pdos/perennial](https://github.com/mit-pdos/perennial) - Verifying concurrent storage and distributed systems
* [uwplse/verdi-raft](https://github.com/uwplse/verdi-raft) - An implementation of the Raft distributed consensus protocol, verified in Coq using the Verdi framework
* [AU-COBRA/ConCert](https://github.com/AU-COBRA/ConCert) - A framework for smart contract verification in Coq
* [verse-lab/toychain](https://github.com/verse-lab/toychain) - A minimalistic blockchain consensus implemented and verified in Coq
* [DistributedComponents/disel](https://github.com/DistributedComponents/disel) - Distributed Separation Logic: a framework for compositional verification of distributed protocols and their implementations in Coq
* [sec-bit/tokenlibs-with-proofs](https://github.com/sec-bit/tokenlibs-with-proofs) - Correctness proofs of Ethereum token contracts
* [cmeiklejohn/distributed-data-structures](https://github.com/cmeiklejohn/distributed-data-structures) - Distributed Data Structures in Coq
* [pirapira/evmverif](https://github.com/pirapira/evmverif) - An EVM code verification framework in Coq
* [logsem/aneris](https://github.com/logsem/aneris) - Program logic for developing and verifying distributed systems
* [vrahli/Velisarios](https://github.com/vrahli/Velisarios) - A Coq-based framework to verify the correctness of Byzantine fault-tolerant distributed systems
* [rocq-community/chapar](https://github.com/rocq-community/chapar) - A framework for verification of causal consistency for distributed key-value stores and their clients in Coq [maintainer=@palmskog]
* [novifinancial/LibraChain](https://github.com/novifinancial/LibraChain) - A library providing mechanized proofs of the LibraBFT consensus using the Coq theorem prover *(archived)*
* [tezos/tezoscoq](https://github.com/tezos/tezoscoq) - working with coq and tezos
* [AU-COBRA/PoS-NSB](https://github.com/AU-COBRA/PoS-NSB) - A formalization of a Proof-of-Stake Nakamoto-style blockchain in Coq
* [Zilliqa/scilla-coq](https://github.com/Zilliqa/scilla-coq) - State-Transition Systems for Smart Contracts *(archived)*

## User Interface

### Applications and End User Tools

* [clarus/coq-chick-blog](https://github.com/clarus/coq-chick-blog) - 🐣 A blog engine written and proven in Coq
* [MichaelBurge/pornview](https://github.com/MichaelBurge/pornview) - Porn browser formally-verified in Coq
* [formal-land/coq-bonsai](https://github.com/formal-land/coq-bonsai) - 🌳 Generate a fresh bonsai in your terminal
* [rocq-community/coqoban](https://github.com/rocq-community/coqoban) - Sokoban (in Coq) [maintainer=@erikmd]
* [thery/T2048](https://github.com/thery/T2048) - a version of the 2048 game for Coq
* [rocq-community/sudoku](https://github.com/rocq-community/sudoku) - A certified Sudoku solver in Coq [maintainers=@siraben,@thery]

## Utilities

### General Purpose Libraries

* [rocq-community/coq-ext-lib](https://github.com/rocq-community/coq-ext-lib) - A library of Coq definitions, theorems, and tactics. [maintainers=@gmalecha,@liyishuai]
* [coq-io/io](https://github.com/coq-io/io) - A library for effects in Coq.
* [mit-plv/coqutil](https://github.com/mit-plv/coqutil) - Coq library for tactics, basic definitions, sets, maps
* [math-comp/finmap](https://github.com/math-comp/finmap) - Finite sets, finite maps, multisets and generic sets
* [tchajed/coq-record-update](https://github.com/tchajed/coq-record-update) - Library to create Coq record update functions
* [charguer/tlc](https://github.com/charguer/tlc) - Library for Classical Coq
* [arthuraa/extructures](https://github.com/arthuraa/extructures) - Finite sets and maps for Coq with extensional equality
* [vafeiadis/hahn](https://github.com/vafeiadis/hahn) - Hahn: A Coq library
* [uwplse/StructTact](https://github.com/uwplse/StructTact) - Coq utility and tactic library.
* [rocq-community/bits](https://github.com/rocq-community/bits) - A formalization of bitset operations in Coq and the corresponding axiomatization and extraction to OCaml native integers [maintainer=@anton-trunov]

## Science and Math

### Mathematics

* [HoTT/Coq-HoTT](https://github.com/HoTT/Coq-HoTT) - A Coq library for Homotopy Type Theory
* [UniMath/UniMath](https://github.com/UniMath/UniMath) - This rocq library aims to formalize a substantial body of mathematics using the univalent point of view.
* [jwiegley/category-theory](https://github.com/jwiegley/category-theory) - An axiom-free formalization of category theory in Coq for personal study and practical work
* [math-comp/math-comp](https://github.com/math-comp/math-comp) - Mathematical Components
* [stepchowfun/proofs](https://github.com/stepchowfun/proofs) - My personal repository of formally verified mathematics.
* [rocq-community/fourcolor](https://github.com/rocq-community/fourcolor) - Formal proof of the Four Color Theorem [maintainer=@ybertot]
* [math-comp/analysis](https://github.com/math-comp/analysis) - Mathematical Components compliant Analysis Library (HTML rendering: https://math-comp.github.io/analysis/htmldoc/1_20_0/index.html)
* [UniMath/Foundations](https://github.com/UniMath/Foundations) - Voevodsky's original development of the univalent foundations of mathematics in Coq
* [LogicalAtomist/principia-rewrite](https://github.com/LogicalAtomist/principia-rewrite) - The Principia Rewrite
* [GeoCoq/GeoCoq](https://github.com/GeoCoq/GeoCoq) - A formalization of geometry in Coq based on Tarski's axiom system
* [rocq-community/math-classes](https://github.com/rocq-community/math-classes) - A library of abstract interfaces for mathematical structures in Coq [maintainer=@spitters,@Lysxia]
* [uds-psl/coq-library-undecidability](https://github.com/uds-psl/coq-library-undecidability) - A library of mechanised undecidability proofs in the Coq proof assistant.
* [rocq-community/corn](https://github.com/rocq-community/corn) - Coq Repository at Nijmegen [maintainers=@spitters,@VincentSe,@Lysxia]
* [amintimany/Categories](https://github.com/amintimany/Categories) - A formalization of category theory in the Coq proof assistant.
* [rocq-community/hydra-battles](https://github.com/rocq-community/hydra-battles) - Variations on Kirby & Paris' hydra battles and other entertaining math in Coq (collaborative, documented, includes exercises) [maintainer=@Casteran]
* [affeldt-aist/infotheo](https://github.com/affeldt-aist/infotheo) - A Rocq formalization of information theory and linear error-correcting codes
* [rocq-community/coqeal](https://github.com/rocq-community/coqeal) - The Coq Effective Algebra Library [maintainers=@CohenCyril,@proux01]
* [meithecatte/busycoq](https://github.com/meithecatte/busycoq) - Busy Beaver deciders backed by Coq proof
* [rocq-community/coq-100-theorems](https://github.com/rocq-community/coq-100-theorems) - Statements of famous theorems proven in Coq [maintainer=@jmadiot]
* [choukh/Set-Theory](https://github.com/choukh/Set-Theory) - A formalization of the textbook Elements of Set Theory
* [vladimirias/Foundations](https://github.com/vladimirias/Foundations) - Voevodsky's original development of the univalent foundations of mathematics in Coq
* [jtassarotti/coq-proba](https://github.com/jtassarotti/coq-proba) - A Probability Theory Library for the Coq Theorem Prover
* [geohot/coq-hardy](https://github.com/geohot/coq-hardy) - Formalizing the Theorems from Hardy's "An Introduction to the Theory of Numbers" in coq
* [damien-pous/relation-algebra](https://github.com/damien-pous/relation-algebra) - Relation algebra library for Coq
* [rocq-community/topology](https://github.com/rocq-community/topology) - General topology in Coq [maintainers=@amiloradovsky,@Columbus240,@stop-cran]
* [rocq-community/dedekind-reals](https://github.com/rocq-community/dedekind-reals) - A formalization of the Dedekind real numbers in Coq [maintainer=@andrejbauer]
* [rocq-community/reglang](https://github.com/rocq-community/reglang) - Regular Language Representations in Coq [maintainers=@chdoc,@palmskog]
* [rocq-community/graph-theory](https://github.com/rocq-community/graph-theory) - Graph Theory [maintainers=@chdoc,@damien-pous]
* [dschepler/coq-sequent-calculus](https://github.com/dschepler/coq-sequent-calculus) - Coq formalizations of Sequent Calculus, Natural Deduction, etc. systems for propositional logic
* [thery/coqprime](https://github.com/thery/coqprime) - Prime numbers for Coq
* [math-comp/Coq-Combi](https://github.com/math-comp/Coq-Combi) - Algebraic Combinatorics in Coq
* [math-comp/odd-order](https://github.com/math-comp/odd-order) - The formal proof of the Odd Order Theorem
* [langston-barrett/coq-big-o](https://github.com/langston-barrett/coq-big-o) - A general yet easy-to-use formalization of Big O, Big Theta, and more based on seminormed vector spaces.
* [artagnon/bonak](https://github.com/artagnon/bonak) - 🧊 An indexed construction of semi-simplicial and semi-cubical sets
* [bmsherman/topology](https://github.com/bmsherman/topology) - Formal topology (and some probability) in Coq
* [rocq-archive/zfc](https://github.com/rocq-archive/zfc) - An encoding of Zermelo-Fraenkel Set Theory in Coq
* [math-comp/Abel](https://github.com/math-comp/Abel) - A proof of Abel-Ruffini theorem.
* [rocq-community/gaia](https://github.com/rocq-community/gaia) - Implementation of books from Bourbaki's Elements of Mathematics in Coq [maintainer=@thery]
* [rocq-community/goedel](https://github.com/rocq-community/goedel) - Archived since the contents have been moved to the Hydras & Co. repository *(archived)*
* [llee454/functional-algebra](https://github.com/llee454/functional-algebra) - This package provides a Coq formalization of abstract algebra using a functional programming style. The modules contained within the package span monoids, groups, rings, and fields and provides both axiom definitions for these structures and proofs of foundational results. The current package contains over 800 definitions and proofs.
* [thery/hanoi](https://github.com/thery/hanoi) - Hanoi tower in Coq
* [rocq-community/alea](https://github.com/rocq-community/alea) - Coq library for reasoning on randomized algorithms [maintainers=@anton-trunov,@volodeyka]
* [rocq-community/apery](https://github.com/rocq-community/apery) - A formal proof of the irrationality of zeta(3), the Apéry constant [maintainer=@amahboubi,@pi8027]
* [rocq-community/bignums](https://github.com/rocq-community/bignums) - Coq library of arbitrarily large numbers, providing BigN, BigZ, BigQ that used to be part of the standard library [maintainers=@proux01,@erikmd]
* [sudgy/math-from-nothing](https://github.com/sudgy/math-from-nothing) - Developing mathematics in Rocq from the ground up
* [Coq-Polyhedra/Coq-Polyhedra](https://github.com/Coq-Polyhedra/Coq-Polyhedra) - Formalizing convex polyhedra in Coq
* [choukh/CategoryTheory](https://github.com/choukh/CategoryTheory) - A Coq formalization of the textbook Categories and Toposes: Visualized and Explained
* [Yosuke-Ito-345/Actuary](https://github.com/Yosuke-Ito-345/Actuary) - Formalization of the basic actuarial mathematics using Coq
* [kai-qu/linear-logic](https://github.com/kai-qu/linear-logic) - An encoding of linear logic in Coq with minimal Sokoban and blocks world examples
* [rocq-community/HighSchoolGeometry](https://github.com/rocq-community/HighSchoolGeometry) - Geometry in Coq for French high school [maintainer=@thery]
* [styzystyzy/Axiomatic_Set_Theory](https://github.com/styzystyzy/Axiomatic_Set_Theory) - Formalization of Axiomatic Set Theory in Coq
* [hivert/Coq-Combi](https://github.com/hivert/Coq-Combi) - Algebraic Combinatorics in Coq

### Formal Methods and Proofs

* [formal-land/rocq-of-rust](https://github.com/formal-land/rocq-of-rust) - Formal verification tool for Rust: check 100% of execution cases of your programs to make safer applications.
* [magmide/magmide](https://github.com/magmide/magmide) - A dependently-typed proof language intended to make provably correct bare metal code possible for working software engineers.
* [uwdb/Cosette](https://github.com/uwdb/Cosette) - Cosette is an automated SQL solver.
* [MetaRocq/metarocq](https://github.com/MetaRocq/metarocq) - Metaprogramming, verified meta-theory and implementation of Rocq in Rocq
* [PrincetonUniversity/VST](https://github.com/PrincetonUniversity/VST) - Verified Software Toolchain
* [vellvm/vellvm](https://github.com/vellvm/vellvm) - The Vellvm (Verified LLVM) coq development.
* [DeepSpec/InteractionTrees](https://github.com/DeepSpec/InteractionTrees) - A Library for Representing Recursive and Impure Programs in Coq
* [rocq-prover/equations](https://github.com/rocq-prover/equations) - A function definition package for Rocq
* [sifive/Kami](https://github.com/sifive/Kami) - Kami - a DSL for designing Hardware in Coq, and the associated semantics and theorems for proving its correctness. Kami is inspired by Bluespec. It is actually a complete rewrite of an older version from MIT
* [barry-jay-personal/tree-calculus](https://github.com/barry-jay-personal/tree-calculus) - Proofs in Coq for the book Reflective Programs in Tree Calculus
* [jscert/jscert](https://github.com/jscert/jscert) - A Coq specification of ECMAScript 5 (JavaScript) with verified reference interpreter
* [LPCIC/coq-elpi](https://github.com/LPCIC/coq-elpi) - Rocq plugin embedding Elpi
* [mit-plv/kami](https://github.com/mit-plv/kami) - A Platform for High-Level Parametric Hardware Specification and its Modular Verification
* [jwiegley/coq-haskell](https://github.com/jwiegley/coq-haskell) - A library for formalizing Haskell types and functions in Coq
* [smtcoq/smtcoq](https://github.com/smtcoq/smtcoq) - Communication between Coq and SAT/SMT solvers
* [discus-lang/iron](https://github.com/discus-lang/iron) - Coq formalizations of functional languages.
* [neelsomani/vericuda](https://github.com/neelsomani/vericuda) - Mechanized Coq semantics for Rust GPU kernels, with memory model proofs for message passing and tree reduction
* [project-oak/silveroak](https://github.com/project-oak/silveroak) - Formal specification and verification of hardware, especially for security and privacy. *(archived)*
* [verse-lab/ceramist](https://github.com/verse-lab/ceramist) - Verified hash-based AMQ structures in Coq
* [mit-plv/riscv-coq](https://github.com/mit-plv/riscv-coq) - RISC-V Specification in Coq
* [SkyLabsAI/BRiCk](https://github.com/SkyLabsAI/BRiCk) - Formalization of C++ for verification purposes.
* [clarus/falso](https://github.com/clarus/falso) - A proof of false in Coq.
* [math-comp/hierarchy-builder](https://github.com/math-comp/hierarchy-builder) - High level commands to declare a hierarchy based on packed classes
* [SSProve/ssprove](https://github.com/SSProve/ssprove) - A foundational framework for modular cryptographic proofs in Coq
* [imdea-software/htt](https://github.com/imdea-software/htt) - Hoare Type Theory
* [pi8027/lambda-calculus](https://github.com/pi8027/lambda-calculus) - A Formalization of Typed and Untyped λ-Calculi in Coq and Agda2
* [affeldt-aist/monae](https://github.com/affeldt-aist/monae) - Monadic effects and equational reasoning in Rocq
* [rocq-community/autosubst](https://github.com/rocq-community/autosubst) - Automation for de Bruijn syntax and substitution in Coq [maintainers=@RalfJung,@co-dan]
* [rocq-archive/coq-in-coq](https://github.com/rocq-archive/coq-in-coq) - A formalisation of the Calculus of Constructions
* [mit-plv/bedrock](https://github.com/mit-plv/bedrock) - Coq library for verified low-level programming
* [snu-sf/paco](https://github.com/snu-sf/paco) - A Coq library for parametric coinduction
* [impermeable/rocq-waterproof](https://github.com/impermeable/rocq-waterproof) - The Waterproof plugin for the Rocq proof assistant allows you to write Rocq proofs in a style that resembles handwritten mathematical proofs, designed to help university students with learning how to prove mathematical statements.
* [lthms/FreeSpec](https://github.com/lthms/FreeSpec) - A framework for implementing and certifying impure computations in Coq
* [uwplse/pumpkin-pi](https://github.com/uwplse/pumpkin-pi) - An extension to PUMPKIN PATCH with support for proof repair across type equivalences.
* [rocq-community/fav-ssr](https://github.com/rocq-community/fav-ssr) - Functional Data Structures and Algorithms in SSReflect [maintainer=@clayrat]
* [CertiRocq/VeriFFI](https://github.com/CertiRocq/VeriFFI) - VeriFFI: Verified Foreign Function Interface for connecting Coq programs to C programs at the operational and specification/verification levels; part of CertiCoq project
* [foreverbell/verified](https://github.com/foreverbell/verified) - Coq formalizations and proofs of (data) structures and algorithms.
* [wouter-swierstra/xmonad](https://github.com/wouter-swierstra/xmonad) - xmonad in Coq
* [logsem/clutch](https://github.com/logsem/clutch) - Probabilistic separation logics for verifying higher-order probabilistic programs.
* [vrahli/NuprlInCoq](https://github.com/vrahli/NuprlInCoq) - Implementation of Nuprl's type theory in Coq
* [rocq-community/paramcoq](https://github.com/rocq-community/paramcoq) - Old Coq plugin for parametricity [maintainer=@ppedrot]
* [snu-sf/promising-coq](https://github.com/snu-sf/promising-coq) - The Coq development of A Promising Semantics for Relaxed-Memory Concurrency
* [takanuva/cps](https://github.com/takanuva/cps) - A formalization of continuation-passing style calculi in Coq [WIP]
* [EasyCrypt/certicrypt](https://github.com/EasyCrypt/certicrypt) - CertiCrypt Coq Framework
* [math-comp/algebra-tactics](https://github.com/math-comp/algebra-tactics) - Ring, field, lra, nra, and psatz tactics for Mathematical Components *(archived)*
* [CoqHott/logrel-coq](https://github.com/CoqHott/logrel-coq) - Logical Relation for MLTT in Coq
* [fblanqui/color](https://github.com/fblanqui/color) - Coq library on rewriting theory and termination
* [Lysxia/system-F](https://github.com/Lysxia/system-F) - Formalization of the polymorphic lambda calculus and its parametricity theorem
* [Blaisorblade/dot-iris](https://github.com/Blaisorblade/dot-iris) - Scala Step-by-Step: Soundness for DOT with Step-Indexed Logical Relations in Iris — Coq Formalization
* [gangtan/CPUmodels](https://github.com/gangtan/CPUmodels) - GoNative project: formal machines models in Coq
* [VeriNum/vcfloat](https://github.com/VeriNum/vcfloat) - VCFloat: A Unified Coq Framework for Verifying C Programs with Floating-Point Computations
* [imdea-software/fcsl-pcm](https://github.com/imdea-software/fcsl-pcm) - Partial Commutative Monoids
* [rocq-community/trocq](https://github.com/rocq-community/trocq) - A modular parametricity plugin for proof transfer in Coq [maintainers=@CohenCyril,@ecranceMERCE,@amahboubi,@lweqx,@MysaaJava]
* [weakmemory/imm](https://github.com/weakmemory/imm) - Intermediate Memory Model (IMM) and compilation correctness proofs for it
* [huynhtrankhanh/CoqCP](https://github.com/huynhtrankhanh/CoqCP) - We combat sloppy arguments in competitive programming and raise the standard of rigor
* [reynir/Brainfuck](https://github.com/reynir/Brainfuck) - Brainfuck formalized in Coq
* [damien-pous/coinduction](https://github.com/damien-pous/coinduction) - coinduction library for Coq
* [math-comp/mczify](https://github.com/math-comp/mczify) - Micromega tactics for Mathematical Components
* [rocq-community/dblib](https://github.com/rocq-community/dblib) - Coq library for working with de Bruijn indices [maintainer=@KevOrr]
* [acorrenson/SATurne](https://github.com/acorrenson/SATurne) - Tiny verified SAT-solver
* [pa-ba/calc-comp](https://github.com/pa-ba/calc-comp) - Coq proofs for the paper "Calculating Correct Compilers"
* [verif-scop/PolCert](https://github.com/verif-scop/PolCert) - End-to-end Verified Polyhedral Compilation
* [dboulytchev/miniKanren-coq](https://github.com/dboulytchev/miniKanren-coq) - A certified semantics for relational programming workout.
* [rafaelcgs10/W-in-Coq](https://github.com/rafaelcgs10/W-in-Coq) - This is a Coq formalization of Damas-Milner type system and its algorithm W.
* [arthuraa/deriving](https://github.com/arthuraa/deriving) - Class instances for Coq inductive types with little boilerplate
* [rocq-community/lemma-overloading](https://github.com/rocq-community/lemma-overloading) - Libraries demonstrating design patterns for programming and proving with canonical structures in Coq [maintainer=@anton-trunov]
* [sweirich/graded-haskell](https://github.com/sweirich/graded-haskell) - Graded Dependent Type systems
* [pi8027/stablesort](https://github.com/pi8027/stablesort) - Stable sort algorithms and their stability proofs in Rocq
* [lastland/ClairvoyanceMonad](https://github.com/lastland/ClairvoyanceMonad) - The Coq formalization of the paper Reasoning about the garden of forking paths.
* [rocq-community/atbr](https://github.com/rocq-community/atbr) - Coq library and tactic for deciding Kleene algebras [maintainer=@tchajed]
* [bobatkey/system-f-parametricity-model](https://github.com/bobatkey/system-f-parametricity-model) - A Model of Relationally Parametric System F in Coq
* [dunnl/tealeaves](https://github.com/dunnl/tealeaves) - A Coq library for abstract syntactical reasoning
* [Matafou/LibHyps](https://github.com/Matafou/LibHyps) - A Coq library providing tactics to deal with hypothesis
* [jwiegley/coq-cds4ltl](https://github.com/jwiegley/coq-cds4ltl) - A formal verification of Linear Temporal Logic in Coq
* [rems-project/islaris](https://github.com/rems-project/islaris) - isla coq infrastructure
* [CertiKOS/coqrel](https://github.com/CertiKOS/coqrel) - Binary logical relations library for the Coq proof assistant
* [charguer/formalmetacoq](https://github.com/charguer/formalmetacoq) - Arthur's Formal Metatheory in Coq
* [sifive/ProcKami](https://github.com/sifive/ProcKami) - Kami based processor implementations and specifications
* [xavierleroy/canonical-binary-tries](https://github.com/xavierleroy/canonical-binary-tries) - Coq development accompanying the paper "Efficient Extensional Binary Tries"
* [LS-Lab/Coq-dL](https://github.com/LS-Lab/Coq-dL) - A formally verified implementation of differential dynamic logic in Coq
* [rodrigogribeiro/unification](https://github.com/rodrigogribeiro/unification) - Formalisation of a type unification algorithm in Coq proof assistant.
* [aslanix/SmallStepNI](https://github.com/aslanix/SmallStepNI) - Mechanization of a noninterference proof for a toy imperative language with small-step semantics in Coq
* [CertiGraph/CertiGraph](https://github.com/CertiGraph/CertiGraph) - A library for verifying graph-manipulating programs. Powered by Coq and VST. Compatible with CompCert.
* [Huxpro/WasmCert](https://github.com/Huxpro/WasmCert) - A (in-development) Coq mechanization of WebAssembly specification.
* [jwiegley/coq-lattice](https://github.com/jwiegley/coq-lattice) - A reflection-based proof tactic for lattices in Coq
* [micro-policies/micro-policies-coq](https://github.com/micro-policies/micro-policies-coq) - Coq formalization accompanying the paper: Micro-Policies: A Framework for Verified, Tag-Based Security Monitors
* [heades/System-F-Coq](https://github.com/heades/System-F-Coq) - System F in coq.
* [Ptival/HaysTac](https://github.com/Ptival/HaysTac) - A pile of Ltac tactics that might contain the needle you're looking for...
* [aspiwack/cosa](https://github.com/aspiwack/cosa) - A thing about Coq-verified Shape Analysis

## Other

* [gustavo-depaula/stalin-sort](https://github.com/gustavo-depaula/stalin-sort) - Add a stalin sort algorithm in any language you like ❣️ if you like give us a ⭐️
* [hazelgrove/hazel](https://github.com/hazelgrove/hazel) - Hazel, a live functional programming environment with typed holes
* [mit-plv/fiat-crypto](https://github.com/mit-plv/fiat-crypto) - Cryptographic Primitive Code Generation by Fiat
* [achlipala/frap](https://github.com/achlipala/frap) - Formal Reasoning About Programs
* [rocq-prover/vsrocq](https://github.com/rocq-prover/vsrocq) - Visual Studio Code extension for Rocq
* [princeton-vl/CoqGym](https://github.com/princeton-vl/CoqGym) - A Learning Environment for Theorem Proving with the Coq proof assistant
* [ccz181078/Coq-BB5](https://github.com/ccz181078/Coq-BB5)
* [mit-plv/bedrock2](https://github.com/mit-plv/bedrock2) - A work-in-progress language and compiler for verified low-level programming
* [QuickChick/QuickChick](https://github.com/QuickChick/QuickChick) - Randomized Property-Based Testing Plugin for Coq
* [lulinchen/cnn_open](https://github.com/lulinchen/cnn_open) - A hardware implementation of CNN, written by Verilog and synthesized on FPGA
* [mit-pdos/fscq](https://github.com/mit-pdos/fscq) - FSCQ is a certified file system written and proven in Coq
* [hacspec/hacspec](https://github.com/hacspec/hacspec) - Please see https://github.com/hacspec/hax *(archived)*
* [plclub/sf-in-lean](https://github.com/plclub/sf-in-lean) - Development repo for translating Software Foundations to Lean
* [theorem-labs/oss-verify-proofs](https://github.com/theorem-labs/oss-verify-proofs) - Theorem statements about OSS-Fuzz fuzz targets as compiled RISC-V binaries, and machine-checked Rocq proofs of them
* [accordproject/ergo](https://github.com/accordproject/ergo) - Programming Language for Smart Legal Contracts *(archived)*
* [mit-plv/fiat](https://github.com/mit-plv/fiat) - Mostly Automated Synthesis of Correct-by-Construction Programs
* [mbrock/filnix](https://github.com/mbrock/filnix) - Fil-C as a Nix C/C++ toolchain and cross platform
* [rocq-archive/coq-serapi](https://github.com/rocq-archive/coq-serapi) - Coq Protocol Playground with Se(xp)rialization of Internal Structures.
* [fraunhoferfokus/acsl-by-example](https://github.com/fraunhoferfokus/acsl-by-example) - Public snapshots of "ACSL by Example"
* [WasmCert/WasmCert-Rocq](https://github.com/WasmCert/WasmCert-Rocq) - A mechanisation of Wasm in Rocq
* [uds-psl/MPCTT](https://github.com/uds-psl/MPCTT) - Modeling and Proving in Computational Type Theory
* [PrimeMHD/FPGA_ThreeLevelStorage](https://github.com/PrimeMHD/FPGA_ThreeLevelStorage) - 【原创，已被编入官方教材】Three-level storage subsystem(SD+DDR2 SDRAM+Cache), based on Nexys4 FPGA board. 同济大学计算机系统结构课程设计，FPGA三级存储子系统。
* [UniMath/TypeTheory](https://github.com/UniMath/TypeTheory) - The mathematical study of type theories, in univalent foundations
* [inQWIRE/QWIRE](https://github.com/inQWIRE/QWIRE) - A quantum circuit language and formal verification tool
* [logsem/iris-tutorial](https://github.com/logsem/iris-tutorial)
* [inQWIRE/SQIR](https://github.com/inQWIRE/SQIR) - A Small Quantum Intermediate Representation
* [Ptival/PeaCoq](https://github.com/Ptival/PeaCoq) - PeaCoq is a pretty Coq, isn't it?
* [jonleivent/mindless-coding](https://github.com/jonleivent/mindless-coding) - Mindless, verified (erasably) coding using dependent types
* [rocq-community/coq-dpdgraph](https://github.com/rocq-community/coq-dpdgraph) - Build dependency graphs between Coq objects [maintainers=@Karmaki,@ybertot]
* [jwiegley/coq-pipes](https://github.com/jwiegley/coq-pipes)
* [TiarkRompf/collapsing-towers](https://github.com/TiarkRompf/collapsing-towers) - Collapsing Towers of Interpreters
* [TheoWinterhalter/formal-type-theory](https://github.com/TheoWinterhalter/formal-type-theory) - Formalising Type Theory in a modular way for translations between type theories
* [EugeneLoy/coq_jupyter](https://github.com/EugeneLoy/coq_jupyter) - Jupyter kernel for Coq
* [DeepSpec/dsss17](https://github.com/DeepSpec/dsss17) - Lecture material for DeepSpec Summer School 2017
* [UniMath/Schools](https://github.com/UniMath/Schools)
* [robbertkrebbers/ch2o](https://github.com/robbertkrebbers/ch2o)
* [TiarkRompf/minidot](https://github.com/TiarkRompf/minidot) - Dependent Object Types (DOT), bottom up
* [coq-concurrency/pluto](https://github.com/coq-concurrency/pluto) - A web server written in Coq.
* [NVlabs/ptxmemorymodel](https://github.com/NVlabs/ptxmemorymodel)
* [lanyonai/AdvectionDiffusion](https://github.com/lanyonai/AdvectionDiffusion) - End-to-end formally verified solvers for the linear advection, isotropic advection-diffusion, and full (anisotropic) advection-diffusion equations in 1D, 2D, and 3D.
* [plclub/metalib](https://github.com/plclub/metalib) - The Penn Locally Nameless Metatheory Library
* [IBM/FormalML](https://github.com/IBM/FormalML) - Formalization of Machine Learning Theory with Applications to Program Synthesis
* [ml4tp/gamepad](https://github.com/ml4tp/gamepad) - A Learning Environment for Theorem Proving
* [awslabs/aws-lc-verification](https://github.com/awslabs/aws-lc-verification) - This repository contains specifications, proof scripts, and other artifacts required to formally verify portions of AWS libcrypto. Formal verification is used to locate bugs and increase assurance of the correctness and security of the library.
* [gtjennings1/UPDuino_v2_0](https://github.com/gtjennings1/UPDuino_v2_0) - UPDuino v2.0 - PCB Design Files, Designs, Documentation
* [theorem-labs/rocq-linux-process-semantics](https://github.com/theorem-labs/rocq-linux-process-semantics) - A Rocq model of a Linux process that runs a RISC-V binary
* [sfja/sfja](https://github.com/sfja/sfja) - SoftwareFoundations(Ja)
* [codyroux/name-the-biggest-number](https://github.com/codyroux/name-the-biggest-number)
* [samuelgruetter/dot-calculus](https://github.com/samuelgruetter/dot-calculus) - Formalization of the Dependent Object Types (DOT) calculus
* [TiarkRompf/scala-escape](https://github.com/TiarkRompf/scala-escape) - A compiler plug-in to control object lifetimes in Scala
* [sweirich/corespec](https://github.com/sweirich/corespec) - A Specification for Dependent Types in Haskell (Core)
* [QinxiangCao/QualifiedCProgramming](https://github.com/QinxiangCao/QualifiedCProgramming) - QCP (Qualified C Programming), a C program verification tool
* [querycert/qcert](https://github.com/querycert/qcert) - Compilation and Verification of Data-Centric Languages
* [TiarkRompf/reachability](https://github.com/TiarkRompf/reachability)
* [Mtac2/Mtac2](https://github.com/Mtac2/Mtac2)
* [sipa/safegcd-bounds](https://github.com/sipa/safegcd-bounds) - Bounds on divsteps iterations in safegcd
* [adampetcher/fcf](https://github.com/adampetcher/fcf) - Foundational Cryptography Framework for machine-checked proofs of cryptography.
* [peterlefanulumsdaine/general-type-theories](https://github.com/peterlefanulumsdaine/general-type-theories) - A (formalised) general definition of type theories
* [tcarstens/verlang](https://github.com/tcarstens/verlang)
* [ChezJrk/verified-scheduling](https://github.com/ChezJrk/verified-scheduling)
* [Lysxia/profunctor-monad](https://github.com/Lysxia/profunctor-monad) - Bidirectional programming in Haskell with monadic profunctors
* [rocq-community/parseque](https://github.com/rocq-community/parseque) - Total Parser Combinators in Coq [maintainer=@womeier]
* [MetaRocq/Rocq4All](https://github.com/MetaRocq/Rocq4All) - A sound and complete type checker for Lean and Rocq, verified in Rocq
* [sweirich/replib](https://github.com/sweirich/replib) - Replib: generic programming & Unbound: generic treatment of binders
* [rocq-prover/stdlib](https://github.com/rocq-prover/stdlib) - Stdlib for the Rocq Prover
* [Veridise/Coda](https://github.com/Veridise/Coda)
* [garrigue/certint](https://github.com/garrigue/certint) - A Certified Interpreter for ML with Structural Polymorphism
* [UCSD-PL/proverbot9001](https://github.com/UCSD-PL/proverbot9001)
* [yugithub/OFDM-baseband](https://github.com/yugithub/OFDM-baseband) - Verilog实现OFDM基带
* [Lysxia/advent-of-coq-2021](https://github.com/Lysxia/advent-of-coq-2021)
* [inQWIRE/QuantumLib](https://github.com/inQWIRE/QuantumLib) - Coq library for reasoning about quantum programs
* [pirapira/dry-analyzer](https://github.com/pirapira/dry-analyzer) - Dr. Y's Ethereum Contract Analyzer
* [plclub/cis670-16fa](https://github.com/plclub/cis670-16fa) - Advanced Topics in Programming Languages, Penn CIS 670, Fall 2016
* [rems-project/archsem](https://github.com/rems-project/archsem) - Rocq framework to define the semantics of CPU architectures
* [Beluga-lang/McTT](https://github.com/Beluga-lang/McTT) - Building A Correct-By-Construction Proof Checkers For Type Theories
* [dbp/howtoproveacompiler](https://github.com/dbp/howtoproveacompiler) - Writeup that goes along with this:
* [smtcoq/sniper](https://github.com/smtcoq/sniper)
* [HIPERFIT/contracts](https://github.com/HIPERFIT/contracts) - Symbolic financial contract EDSL
* [liufengyun/stoic](https://github.com/liufengyun/stoic) - a capability-based system
* [OUPL/MLCert](https://github.com/OUPL/MLCert) - Certified Machine Learning
* [RSPwFPGAs/opae-xilinx](https://github.com/RSPwFPGAs/opae-xilinx) - OPAE porting to Xilinx FPGA devices.
* [welltyped-pl/iceVM](https://github.com/welltyped-pl/iceVM) - Register VM in C with a verified Rocq compiler + checked bytecode optimisations
* [rocq-archive/stdlib2](https://github.com/rocq-archive/stdlib2)
* [tlringer/proof-demos](https://github.com/tlringer/proof-demos) - Repository where I'll collect some demos of proof assistants that I show to various people in order to spread the magic
* [vzaliva/helix](https://github.com/vzaliva/helix) - Formally verified operator language and rewriting engine for high-performance computing
* [bit-mips/bitmips_experiments](https://github.com/bit-mips/bitmips_experiments) - 北京理工大学 MIPS 指令集 CPU 设计系列教学实验
* [uds-psl/coq-library-complexity](https://github.com/uds-psl/coq-library-complexity)
* [aa755/ROSCoq](https://github.com/aa755/ROSCoq) - Robots powered by Constructive Reals
* [affeldt-aist/robot-rocq](https://github.com/affeldt-aist/robot-rocq) - Mathematics of Robotic Manipulation using Rocq and MathComp
* [formal-land/garden](https://github.com/formal-land/garden) - Make your zero-knowledge circuits safe with formal verification. 🍀
* [vellvm/vellvm-legacy](https://github.com/vellvm/vellvm-legacy)
* [jwiegley/bytestring-fiat](https://github.com/jwiegley/bytestring-fiat) - An implementation of the Haskell ByteString library using the Fiat system from MIT
* [Lysxia/rocq-simple-io](https://github.com/Lysxia/rocq-simple-io) - IO for Gallina
* [welltyped-pl/litany](https://github.com/welltyped-pl/litany) - MLIR dialect for the Timbda-0 Verse calculus, with continuation passing SSA construction proved in Rocq + extracted to OCaml
* [pedagand/MPRI-2.4-DTP](https://github.com/pedagand/MPRI-2.4-DTP) - MPRI-2.4 Dependently-typed Functional Programming
* [KevinHexin/FPGA-Bicubic-interpolation](https://github.com/KevinHexin/FPGA-Bicubic-interpolation) - use Verilog HDL implemente bicubic interpolation in FPGA
* [mit-frap/spring23](https://github.com/mit-frap/spring23) - Problem Sets for MIT 6.512 Formal Reasoning About Programs, Spring 2023
* [0xf3cd/CPU54-Pipeline](https://github.com/0xf3cd/CPU54-Pipeline) - CPU based on MIPS with 5-stage pipeline and cache, working with DDR2 memory and SD card.
* [coq-quantum/CoqQ](https://github.com/coq-quantum/CoqQ)
* [ichistmeinname/free-proving](https://github.com/ichistmeinname/free-proving) - Resources for "One Monad to Prove Them All"
* [tchajed/coq-tla](https://github.com/tchajed/coq-tla)
* [barry-jay-personal/typed_tree_calculus](https://github.com/barry-jay-personal/typed_tree_calculus) - types for various combinatory systems, especialy tree calculi
* [mit-plv/bbv](https://github.com/mit-plv/bbv) - Deprecated Bedrock Bit Vector Library. Example replacement: *(archived)*
* [fredfeng/CS292C](https://github.com/fredfeng/CS292C)
* [kcrary/istari](https://github.com/kcrary/istari)
* [logsem/cerise](https://github.com/logsem/cerise) - Formalisation of a capability machine and principles for reasoning about security properties
* [rocqetry/rocqet](https://github.com/rocqetry/rocqet) - Rocqet proof language
* [konne88/bagpipe](https://github.com/konne88/bagpipe) - BGP Policy Verification
* [mit-plv/rewriter](https://github.com/mit-plv/rewriter) - Reflective PHOAS rewriting/pattern-matching-compilation framework for simply-typed equalities and let-lifting
* [PrincetonUniversity/DeepSpecDB](https://github.com/PrincetonUniversity/DeepSpecDB)
* [RiccardoBiosas/LeanGPT](https://github.com/RiccardoBiosas/LeanGPT) - Experiments with interactive theorem provers, LLMs and formal systems
* [Agnishom/lregex](https://github.com/Agnishom/lregex) - Verified and Efficient Matching of Regular Expressions with Lookaround
* [barry-jay-personal/typing-rules-as-programs](https://github.com/barry-jay-personal/typing-rules-as-programs) - In tree calculus, typing becomes programming. The paper is supported by proofs in Rocq
* [CategoricalData/HoTT-categories](https://github.com/CategoricalData/HoTT-categories) - A category theory library built on top of Homotopy Type Theory, by Jason Gross
* [CharlesCNorton/intel-4004-verified](https://github.com/CharlesCNorton/intel-4004-verified) - Formalizing the Intel 4004 microprocessor
* [runtimeverification/algorand-verification](https://github.com/runtimeverification/algorand-verification) - Formal verification of the Algorand consensus protocol
* [dricketts/teaching-concurrency](https://github.com/dricketts/teaching-concurrency) - Specifications and safety proofs in different tools of a simple concurrent algorithm
* [kunalg123/riscv_workshop_collaterals](https://github.com/kunalg123/riscv_workshop_collaterals) - This repository is created for conducting RISC-V 5-day workshops
* [LLM4Rocq/miniF2F-rocq](https://github.com/LLM4Rocq/miniF2F-rocq) - A Rocq version of the miniF2F dataset
* [max2468tw/IC_Lab](https://github.com/max2468tw/IC_Lab) - NCTU 2018 Spring Integrated Circuit Design Laboratory
* [uwplse/cheerios](https://github.com/uwplse/cheerios) - Formally verified Coq serialization library with support for extraction to OCaml
* [ynot-harvard/ynot](https://github.com/ynot-harvard/ynot) - The Ynot Project source code.
* [Javran/Thinking-dumps](https://github.com/Javran/Thinking-dumps) - This repo keeps track of my codes, answers and thinkings when exploring books.
* [MudroadWhite/Neo-Principia](https://github.com/MudroadWhite/Neo-Principia) - Continuation to Principia Rewrite
* [QinxiangCao/UnifySL](https://github.com/QinxiangCao/UnifySL)
* [vellvm/ctrees](https://github.com/vellvm/ctrees) - An itree-like data-structure to additionally support internal non-determinism
* [ankitku/TAL0](https://github.com/ankitku/TAL0) - Based on paper by Greg Morrisett , TAL-0 is the design of a RISC-style typed assembly language which focuses on control-flow safety.
* [coq-io/system](https://github.com/coq-io/system) - Library of Unix effects for Coq.
* [dongjaelee1/refinement-tutorial](https://github.com/dongjaelee1/refinement-tutorial) - Tutorial for refinement based verification
* [mit-frap/spring18](https://github.com/mit-frap/spring18) - Problem Sets for MIT 6.822 Formal Reasoning About Programs, Spring 2018
* [rocq-archive/automata](https://github.com/rocq-archive/automata) - Beginning of formal language theory
* [ropas/zooberry](https://github.com/ropas/zooberry) - A software framework for global sparse analyzers and their verified validators
* [daniellustig/pipecheck](https://github.com/daniellustig/pipecheck)
* [fplaunchpad/cs6225_s25_iitm](https://github.com/fplaunchpad/cs6225_s25_iitm) - Programs and Proofs -- Spring 2025 -- IITM
* [joom/rocqman](https://github.com/joom/rocqman) - A Pacman implementation in Rocq, extracted to C++ via Crane.
* [katydid/regex-deriv-coq](https://github.com/katydid/regex-deriv-coq) - Moved to https://git.katydid.org.za/regex-deriv-coq *(archived)*
* [MetaRocq/rocq-verified-extraction](https://github.com/MetaRocq/rocq-verified-extraction) - Verified Extraction from Rocq to OCaml/Malfunction
* [picodma/picodma-fpga](https://github.com/picodma/picodma-fpga)
* [robbertkrebbers/compcert](https://github.com/robbertkrebbers/compcert) - Fork of http://compcert.inria.fr/
* [rocq-archive/ltl](https://github.com/rocq-archive/ltl) - Linear Temporal Logic
* [uds-psl/autosubst-ocaml](https://github.com/uds-psl/autosubst-ocaml)
* [bloomberg/game-trees](https://github.com/bloomberg/game-trees) - Functions and proofs about game trees in Rocq, implemented as rose trees.
* [braibant/Synthesis](https://github.com/braibant/Synthesis)
* [gmalecha/mirror-core](https://github.com/gmalecha/mirror-core) - A framework for extensible, reflective decision procedures.
* [harp-project/Core-Erlang-Formalization](https://github.com/harp-project/Core-Erlang-Formalization)
* [inQWIRE/VyZX](https://github.com/inQWIRE/VyZX) - Verifying the ZX Calculus
* [JasonGross/autoformalization-transpilation](https://github.com/JasonGross/autoformalization-transpilation) - Using LLMs to transpile from Coq to Lean (public version, may be out of date)
* [jonsterling/coq-guarded-computational-type-theory](https://github.com/jonsterling/coq-guarded-computational-type-theory)
* [joscoh/why3-semantics](https://github.com/joscoh/why3-semantics) - Formal Semantics for Why3
* [katamaran-project/katamaran](https://github.com/katamaran-project/katamaran) - Katamaran is a semi-automated separation logic verifier for the Sail specification language. It works on an embedded version of Sail called μSail and verifies separation logic-based contracts of functions by generating (succinct) first-order verification conditions.
* [mozow01/A1-2024-vill](https://github.com/mozow01/A1-2024-vill)
* [tymmym/software-foundations](https://github.com/tymmym/software-foundations) - Solutions to the exercises from the 'Software Foundations' book by Benjamin Pierce et al.
* [uds-psl/coq-synthetic-computability](https://github.com/uds-psl/coq-synthetic-computability)
* [arthuraa/cryptis](https://github.com/arthuraa/cryptis)
* [arthuraa/memory-safe-language](https://github.com/arthuraa/memory-safe-language) - A formalization of properties of a simple imperative, memory-safe language.
* [atungare/coq-software-foundations](https://github.com/atungare/coq-software-foundations)
* [julesjacobs/cgraphs](https://github.com/julesjacobs/cgraphs) - Deadlock freedom by type checking
* [l2ctsinghua/l2c](https://github.com/l2ctsinghua/l2c)
* [liyishuai/coq-http](https://github.com/liyishuai/coq-http) - HTTP specification in Coq, testable and verifiable
* [Lysxia/coq-ceres](https://github.com/Lysxia/coq-ceres) - Coq library for serialization to S-expressions
* [maximedenes/coq-amd64](https://github.com/maximedenes/coq-amd64)
* [mit-frap/spring17](https://github.com/mit-frap/spring17) - Problem Sets for MIT 6.887 Formal Reasoning About Programs, Spring 2017
* [mit-frap/spring22](https://github.com/mit-frap/spring22) - Problem Sets for MIT 6.822 Formal Reasoning About Programs, Spring 2022
* [rocq-community/tarjan](https://github.com/rocq-community/tarjan) - Coq formalization of algorithms due to Tarjan and Kosaraju for finding strongly connected graph components using Mathematical Components and SSReflect [maintainers=@CohenCyril,@palmskog]
* [vsdip/vsdflow](https://github.com/vsdip/vsdflow) - VSDFLOW is an automated solution to programmers, hobbyists and small scale semiconductor technology entrepreneurs who can craft their ideas in RTL language, and convert the design to hardware using VSD (RTL-to-GDS) FLOW. VSDFLOW is completely build using OPHW tools, where the user gives input RTL in verilog. From here on the VSDFLOW takes control, RTL is synthesized (using Yosys).
