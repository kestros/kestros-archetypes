${hashSymbol} ${artifactName} - Community Hub

This module builds the one file a Community Hub package version is made of: a zip holding this
project's application and content packages, plus `META-INF/kestros/community-hub.json`, which
describes the package to the hub.

${hashSymbol}${hashSymbol} 1. Describe your package

Open the project's root `pom.xml` and fill in the `kestros.hub.*` properties:

| Property                    | What to put in it                                                        | Example                          |
|-----------------------------|--------------------------------------------------------------------------|----------------------------------|
| `kestros.hub.id`            | A short id, unique on the hub. Lowercase letters, numbers and dashes.    | `mysite-theme`                   |
| `kestros.hub.title`         | The name people see on the hub.                                          | `My Site Theme`                  |
| `kestros.hub.description`   | One sentence about what it adds.                                         | `A clean theme for small sites.` |
| `kestros.hub.tags`          | Comma-separated tags. One must be a `type:` tag.                         | `type:ui-framework,blog`         |
| `kestros.hub.dependencies`  | Other hub packages this one needs, separated by spaces. Leave empty if none. | `bootstrap:1.0.1`            |
| `kestros.hub.license`       | Set when the project was generated. `none`, `GPL-3.0`, `Apache-2.0` or `MIT`. | `Apache-2.0`                |

Each dependency is a package id and a version: either one exact version, `bootstrap:1.0.1`, or a
range, `bootstrap:[1.0.0,2.0.0)`, meaning 1.0.0 or later but below 2.0.0. Versions in a dependency
have no `-SNAPSHOT`.

The package version is the project version, so it must look like `1.0.0` or `1.0.0-SNAPSHOT`.

${hashSymbol}${hashSymbol} 2. Build it

From the project root:

```
mvn clean install
```

The package is written to `community-hub/target/${artifactId}-community-hub-<version>.zip`.

A newly generated project fails this module's build until the properties are filled in. The build
lists every problem on one line, for example:

```
Community Hub descriptor is incomplete: kestros.hub.id is empty; kestros.hub.title is empty; kestros.hub.tags has no type: tag
```

Fix each property it names and build again.

${hashSymbol}${hashSymbol} 3. Publishing

Uploading packages to the public Community Hub is not open to everyone yet. For now, this module
gets your package built and ready.

Check back at the Community Hub page in your kestros.io account to find out when uploading
opens.
