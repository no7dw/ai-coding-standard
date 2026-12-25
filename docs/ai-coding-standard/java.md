# Java

Java repositories use Java 25 LTS and [Google Java Style](https://google.github.io/styleguide/javaguide.html) via [Spotless](https://github.com/diffplug/spotless) `googleJavaFormat()`. The repository keeps the build tool it already has. Maven selects tests with Surefire and Failsafe. Gradle selects them with the JVM Test Suite plugin. Both are the build tool's own split. Error Prone fails the build.

![Where Java sits in the shared gate](images/language-gates.png)

| | |
| --- | --- |
| Runtime | Java 25 LTS, set by the build tool's toolchain |
| Format | Spotless, step `googleJavaFormat()` |
| Style | Google Java Style, indent 2 |
| Static analysis | Error Prone, failing the build |
| Tests | JUnit Jupiter. Maven: Surefire `*Test.java`, Failsafe `*IT.java`. Gradle: `src/test` and `src/integrationTest` |
| Hook | [pre-commit](https://pre-commit.com) 4 or newer. The hook runs Spotless in check mode. |

Java 21 remains allowed on an existing service until that service's next planned runtime upgrade. New work starts on 25. The toolchain line is what makes CI and a laptop compile with the same JDK.

Use `org.junit.jupiter.api.Assertions` in tests. The Java `assert` keyword needs `-ea`, which the test task does not turn on.

## Shared rules

Copy [Java.gitignore](https://github.com/github/gitignore/blob/main/Java.gitignore) unchanged. Append the secret lines, which that template does not contain, and the Gradle wrapper exception when the repo uses Gradle:

```gitignore
!gradle/wrapper/gradle-wrapper.jar

.env
.env.*
!.env.example
*.pem
*.key
credentials.json
secrets/
```

`*.jar` in the upstream file ignores the wrapper jar. The `!` line is the exception Gradle's wrapper docs require so `gradlew` and `gradle/wrapper/` stay committed.

EditorConfig follows Google Java Style:

```ini
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true
indent_style = space

[*.java]
indent_size = 2

[*.{kts,toml,xml,yml,yaml}]
indent_size = 2
```

Install the google-java-format plugin in the IDE, or the Spotless IDE hook, and format on save.

The hook file starts with the same two repositories as the [Python page](python.md): `pre-commit/pre-commit-hooks` at `v6.0.0`, and `compilerla/conventional-pre-commit` at `v4.4.0` on the `commit-msg` stage. Then one local hook runs the build tool's Spotless check. Install with:

```bash
pre-commit install
pre-commit install --hook-type commit-msg
```

`spotlessCheck` is check mode, the same mode CI uses. If a repository's check grows past about ten seconds, format on save in the IDE, and CI still runs `spotlessCheck`. Leave `ignoreFailures` unset, so an Error Prone finding fails `lint`.

Versions in the Gradle snippet are the releases checked for this proposal on 25 December 2026: Spotless Gradle plugin 8.12.0 (21 November 2026), Error Prone Gradle plugin 5.2.0 (30 October 2026), Error Prone 2.54.0 (14 December 2026), JUnit BOM 6.1.3 (the general-availability line; 6.2 was still a milestone), Testcontainers BOM 2.0.5. The Spotless Maven plugin is a different artifact. Pin its current release in the template. Generate a Gradle wrapper with 9.9.4 or later, the line that includes the December 2026 Gradle security fixes. CI calls `./gradlew` and does not install a second Gradle.

## Gradle

Layout:

```text
settings.gradle.kts
build.gradle.kts
gradlew
gradle/wrapper/gradle-wrapper.jar
gradle/wrapper/gradle-wrapper.properties
.gitignore
.editorconfig
.pre-commit-config.yaml
src/main/java/
src/test/java/
src/integrationTest/java/
```

The Java plugin already applies the [JVM Test Suite plugin](https://docs.gradle.org/current/userguide/jvm_test_suite_plugin.html). Register `integrationTest`. Gradle creates `src/integrationTest/java` and a task of the same name.

```kotlin
import org.gradle.api.plugins.jvm.JvmTestSuite

plugins {
    java
    id("com.diffplug.spotless") version "8.12.0"
    id("net.ltgt.errorprone") version "5.2.0"
}

java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(25))
    }
}

repositories {
    mavenCentral()
}

dependencies {
    errorprone("com.google.errorprone:error_prone_core:2.54.0")
}

testing {
    suites {
        val test by getting(JvmTestSuite::class) {
            useJUnitJupiter("6.1.3")
        }
        val integrationTest by registering(JvmTestSuite::class) {
            useJUnitJupiter("6.1.3")
            dependencies {
                implementation(project())
                implementation(platform("org.testcontainers:testcontainers-bom:2.0.5"))
                implementation("org.testcontainers:junit-jupiter")
                implementation("org.testcontainers:postgresql")
            }
            targets {
                all {
                    testTask.configure {
                        shouldRunAfter(tasks.named("test"))
                    }
                }
            }
        }
    }
}

tasks.named("check") {
    dependsOn(testing.suites.named("integrationTest"))
}

spotless {
    java {
        target("src/**/*.java")
        googleJavaFormat()
        removeUnusedImports()
        trimTrailingWhitespace()
        endWithNewline()
    }
}
```

`googleJavaFormat()` with no version uses the version Spotless ships, which implements Google Java Style. The platform template may move the coordinates into `gradle/libs.versions.toml`. The snippet keeps them inline so the file stands alone.

An integration test is a normal JUnit class under `src/integrationTest/java`:

```java
import static org.junit.jupiter.api.Assertions.assertFalse;

import org.junit.jupiter.api.Test;
import org.testcontainers.containers.PostgreSQLContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;

@Testcontainers
class OrderStoreIT {
    @Container
    static final PostgreSQLContainer<?> POSTGRES = new PostgreSQLContainer<>("postgres:16");

    @Test
    void connects() {
        assertFalse(POSTGRES.getJdbcUrl().isBlank());
    }
}
```

Hook entry, appended after the shared repositories:

```yaml
  - repo: local
    hooks:
      - id: spotless-check
        name: spotlessCheck
        entry: ./gradlew spotlessCheck compileJava compileTestJava --no-daemon
        language: system
        pass_filenames: false
```

`compileJava` and `compileTestJava` are in the hook because Error Prone reports during compilation. The integration source set compiles when the `integrationTest` task runs.

| Stage | Command |
| --- | --- |
| lint | `pre-commit run --all-files` |
| unit | `./gradlew --no-daemon test` |
| integration | `./gradlew --no-daemon integrationTest` |

## Maven

Keep the Maven build that the repository already has. Formatting is the Spotless Maven plugin's `googleJavaFormat` goal. Tests follow Maven's default names: Surefire runs `*Test.java`, Failsafe runs `*IT.java`.

```xml
<plugin>
  <groupId>com.diffplug.spotless</groupId>
  <artifactId>spotless-maven-plugin</artifactId>
  <configuration>
    <java>
      <googleJavaFormat/>
    </java>
  </configuration>
</plugin>
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-failsafe-plugin</artifactId>
  <executions>
    <execution>
      <goals>
        <goal>integration-test</goal>
        <goal>verify</goal>
      </goals>
    </execution>
  </executions>
</plugin>
```

Pin the current stable release of each plugin in the template. Enable Error Prone on the compiler plugin and fail the build.

Hook entry:

```yaml
  - repo: local
    hooks:
      - id: spotless-check
        name: spotlessCheck
        entry: mvn -B spotless:check compile
        language: system
        pass_filenames: false
```

| Stage | Command |
| --- | --- |
| lint | `pre-commit run --all-files` |
| unit | `mvn -B test` |
| integration | `mvn -B failsafe:integration-test failsafe:verify` |

Put integration tests in classes named `*IT.java`, for example `OrderStoreIT`. Surefire will not pick them up. Failsafe will.

The job names in GitHub Actions and GitLab CI stay `lint`, `unit`, `integration`, and `package`. The integration job needs a Docker daemon for Testcontainers.

## New repository

Use the build tool the team already runs. Add the Spotless block, the test split from that tool's own docs, Java.gitignore plus the secret lines, and the hook file.

```bash
pre-commit install
pre-commit install --hook-type commit-msg
pre-commit run --all-files
```

Add a root `AGENTS.md` as in [AGENTS.md](agents.md), with the commands from this page. Create `develop` from `master` as in [Git branching](git-branching.md). Wire the commands into the pipeline in [CI and integration tests](cicd-integration-tests.md).
