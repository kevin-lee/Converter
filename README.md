<p align="center">
    <img width="300" src="https://raw.githubusercontent.com/ScalablyTyped/Converter/d946f2a8a894f318f4ad6d4786fadedb08267923/website/static/img/logo-1.svg"/>
</p>
<h1 align="center">ScalablyTyped</h1>
<p align="center"><i>Typescript to Scala.js converter</i></p>
<p align="center">
    <a href="https://scalablytyped.org/docs/readme">
        www.scalablytyped.org  
    </a> 
</p>
<p align="center">
  <a href="https://gitter.im/ScalablyTyped/community">
    <img src="https://badges.gitter.im/ScalablyTyped/community.svg"/>
  </a>
  <a href="https://circleci.com/gh/ScalablyTyped/Converter">
    <img src="https://img.shields.io/circleci/build/github/ScalablyTyped/Converter?logo=circleci&style=flat"/>
  </a>
  <a href="https://github.com/scala/scala/releases">
    <img src="https://img.shields.io/badge/scala.js-1.0.0+-red.svg?logo=scala&logoColor=red"/>
  </a>    
</p>
## Unofficial fork

This repository ([kevin-lee/Converter](https://github.com/kevin-lee/Converter)) is an **unofficial fork** of [ScalablyTyped/Converter](https://github.com/ScalablyTyped/Converter). It is not the official ScalablyTyped project, and the ScalablyTyped maintainers do not support it.

The fork exists because the last upstream release (`1.0.0-beta45`) does not work with a Scala.js project on Scala 3.9.0 ([ScalablyTyped/Converter#776](https://github.com/ScalablyTyped/Converter/issues/776)). Upstream `master` has the fix, but no release has it.

The fork publishes the converter to Maven Central under its own groupId, `io.kevinlee.scalablytyped`. The Scala packages and the sbt plugin names do not change.

```scala
// project/plugins.sbt
addSbtPlugin("io.kevinlee.scalablytyped" % "sbt-converter" % "<version>")
```

Changes in the fork (see [`changelogs/`](changelogs) for each release):

- 2026-12-12: Publish under `io.kevinlee.scalablytyped`. Add Kevin Lee to the developers. Add a test with a Scala 3.9.0 user project. Release from the fork's GitHub Actions on a `v*` tag.

The fork keeps the license of the original project, GPL-3.0 (see [`LICENSE`](LICENSE)). The original work is by Øyvind Raddum Berg and the ScalablyTyped contributors.
