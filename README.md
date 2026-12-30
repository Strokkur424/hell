# 🌈 hell

A superfast Java build tool written in [Blood 🩸](https://blood-lang.org/).

## Syntax

`build.hell` files overall look like this:

```
repositories {
    https://repo.papermc.io/repositories/maven-public/
    https://eldonexus.de/repositories/maven-public/
}

dependencies {
    io.papermc.paper:paper-api:26.4.1.build.+       compile
    net.strokkur.commands:annotations-paper:2.3.3   compile
    net.strokkur.commands:processor-paper:2.3.3     annotation-processor

    // Guice is used for dependency injection
    com.google.inject:guice:7.0.0                   compile runtime transitive
}
```

This syntax is still WIP. More features may be added as this project is expanded.

## AI usage

No AI was used in the creation of this repository. Unbelievable, I know. I actually took the
time to learn Blood myself :D
