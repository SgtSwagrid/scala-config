<div align="center">
  <h1>⚙️ Scala Config</h1>
  <p>Common configuration for all of my <a href="https://www.scala-lang.org/">Scala 3</a> projects.</p>
</div>

## 👷 What's the workflow?

Changes made to the configuration files contained herein are automatically copied into each dependent project using [GitHub Graph](https://github.com/SgtSwagrid/github-graph).
Updates to these files should be made _here_, not in any of the downstream repositories, lest they be overwritten later.

## 📋 What's included?

### Continuous integration

- Git settings including `.gitignore` and `.gitattributes`.
- Config for [Scalafmt](https://scalameta.org/scalafmt/), the main [linter](https://en.wikipedia.org/wiki/Lint_(software)) of the Scala ecosystem.
- GitHub [Actions](https://github.com/features/actions) workflows to verify build integrity.
- [Scala Steward](https://github.com/scala-steward-org/scala-steward) integration for automatic dependency updates.

### Dependencies between projects

- [`Sources`](project/Sources.scala), with which a project depends on another of my repositories built from its source at a given commit, rather than on a published artefact, so that nothing need be released for one project to use a change to another.
  Third-party dependencies are still taken from [Maven Central](https://central.sonatype.com/).
  - A project depends on a project of another repository's build by reference, as in `.dependsOn(Sources.project("SgtSwagrid/megalingual", V.megalingual, "megalingualJS"))`.
  - The commit is a full commit id, written where the build keeps the versions of its other dependencies (`val megalingual = "<full commit id>"`).
  - Every build names the commits of its own dependencies, and nothing overrides them.
    Where two builds loaded together depend on the same repository, both must name the same commit of it, or sbt refuses to load them (`Overlapping output directories`).
    So the commit of a repository that a dependency also depends on is moved in the dependency first.
  - `sbt -Dsources.SgtSwagrid/megalingual=../megalingual` builds a local checkout instead, whichever build depends on it, to try out a change before it is pushed.
  - A published library still names versions in its POM, so releasing one is refused unless each commit is that of a release.
  - The one sbt that builds a project compiles every repository it builds from source too, so a project with several may need more heap than sbt's default of 1 GB, given in its `.sbtopts` (`-J-Xmx3G`).
    With too little, a build may hang rather than fail.

### JavaScript

- [`ManagedNode`](project/ManagedNode.scala), which downloads the [Node.js](https://nodejs.org/) that runs whatever a build compiles to JavaScript, such as the tests of a [Scala.js](https://www.scala-js.org/) project, so that nobody need install one.
  - It is downloaded from nodejs.org when a task first asks for `ManagedNode.nodeExecutable`, at the version fixed there, and checked against the SHA-256 written there before it is unpacked.
    No other is ever used, not even one on the `PATH`, so the same Node.js runs everywhere.
  - It is kept beside sbt's own cache (`~/.cache/sbt/node` on Linux), outside any repository, where every build shares it.
    A build that compiles nothing to JavaScript never asks for it, and so downloads nothing.
  - A configuration downstream that brings Scala.js points its `jsEnv` there, as [Scala Website Config](https://github.com/SgtSwagrid/scala-website-config) does.

### IDE configuration

- Some config for [IntelliJ IDEA](https://www.jetbrains.com/idea/) and [Visual Studio Code](https://code.visualstudio.com/).
  Including IDE config can be controversial, but it is sanitized and helps to enable a consistent development experience.
- [Claude Code](https://claude.com/product/claude-code) integration with IntelliJ.

### Licensing

- The [MIT](https://tlo.mit.edu/understand-ip/exploring-mit-open-source-license-comprehensive-guide) licence,
  a permissive default choice.

## 🏗️ Where is this used?

The full list of projects that rely on this configuration is defined in [graph.json](.github/graph.json).

## 🤔 Should I use this in my projects too?

Only if you want to, but this exists mainly for my own convenience.
I would, however, argue that these settings are reasonable defaults for most Scala 3 projects.

## 🔨 How can this be used?

You have several options:

1. If you want continuous updates as this repository evolves, open a PR to add your project(s) to [graph.json](.github/graph.json).
   You'll also need to send me a [PAT](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) with write access to the corresponding repositories.
2. If you want continuous updates, but want to deviate from my template according to your own needs, fork this repository and _then_ add your project(s) to [graph.json](.github/graph.json) (after removing the existing projects from the list). In this case, you can add the PAT yourself.
3. If you just want the settings without the updates, click '**Use this template**' on GitHub (for a new project), or simply copy and paste the files (for an existing project).

## 👮‍♂️ Licence

The included MIT licence should be considered only as part of the template, and is not binding.
This repository is hereby released to the public domain, to be used freely.
In particular, and contra [LICENSE.md](LICENSE.md), you may remove the licence text from copies.

## 👁️ See also

- [GitHub Config](https://github.com/SgtSwagrid/github-config) is an upstream template for GitHub projects in general.
- [Scala Website Config](https://github.com/SgtSwagrid/scala-website-config) is a downstream template for Scala _websites_ in particular.
- [Scala Library Config](https://github.com/SgtSwagrid/scala-library-config) is a downstream template for Scala _libraries_ in particular.
- [Scala Browser Plugin Config](https://github.com/SgtSwagrid/scala-browser-plugin-config) is a downstream template for Scala _browser plugins_ in particular.
