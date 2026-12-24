# AGENTS.md

IntelliJ plugin: runs an external Java formatter (google-java-format and variants) as its own process.

- The formatter runs on the **project's SDK**, never the IDE's JVM: it must read newer Java syntax than the IDE's
  runtime knows.
- Default formatter = trick77/configurable-google-java-format, JAR downloaded from its GitHub release at build time
  (`configurableJavaFormatVersion`): a clean build needs the network.
- Before a PR: `./gradlew check verifyPlugin` (`verifyPlugin` = compatibility with the supported IDEs). By hand:
  `./gradlew runIde`.
- Release: push tag `vX.Y.Z` on `master`; the workflow takes the version from the tag.
