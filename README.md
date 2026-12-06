# Quarkus RSQL

[![CI](https://github.com/matheuslealpa/quarkus-rsql/actions/workflows/ci.yml/badge.svg)](https://github.com/matheuslealpa/quarkus-rsql/actions/workflows/ci.yml)
[![Maven Central](https://img.shields.io/maven-central/v/io.github.matheuslealpa/quarkus-rsql)](https://central.sonatype.com/artifact/io.github.matheuslealpa/quarkus-rsql)
[![License](https://img.shields.io/github/license/matheuslealpa/quarkus-rsql)](https://github.com/matheuslealpa/quarkus-rsql/blob/master/LICENSE)
[![Docs](https://img.shields.io/badge/docs-EN%20%7C%20PT--BR-blue)](https://matheuslealpa.github.io/quarkus-rsql/)
![Java](https://img.shields.io/badge/Java-21%2B-orange?logo=openjdk)
![Quarkus](https://img.shields.io/badge/Quarkus-4.x-4695EB?logo=quarkus)

Filter Hibernate ORM with Panache entities using [RSQL](https://github.com/jirutka/rsql-parser) query strings, such as `name==Apple;weight=gt=100`.

```java
@GET
public List<Fruit> list(@QueryParam("filter") String filter) {
    RsqlQuery query = Rsql.toQuery(filter, Fruit.class);
    return Fruit.find(query.query(), query.parameters()).list();
}
```

Supported operators: `==`, `!=`, `=gt=`, `=ge=`, `=lt=`, `=le=`, `=in=`, `=out=`, `=null=` and `=notnull=`, combined with `;` (and) and `,` (or).
Results can be sorted with a separate parameter, such as `-weight,farm.name`, through `RsqlSort` or `Rsql.toQuery(filter, sort, Fruit.class)`.
Selectors can be fields of the entity or paths through its associations, embeddables and collections, such as `farm.name` or `tags`, which are joined with left joins or restricted with `exists` subqueries.
Selectors must be persistent attributes of the entity, and values are always bound as parameters, so filters can't inject HQL.
Hide sensitive attributes with `@RsqlIgnore`, or accept only some selectors with `Rsql.toQuery(filter, Fruit.class, Set.of("name", "farm.name"))`.
Invalid filters are reported as `400 Bad Request` when Quarkus REST is present.
Filters are bounded in length, depth, number of comparisons and `=in=` values, see the [documentation](https://matheuslealpa.github.io/quarkus-rsql/#_security).

## Requirements

* Java 21 or later (tested on 21 and 25)
* Quarkus 4.0 or later
* Hibernate ORM, with or without Panache

These are the requirements of the 2.x line. For Quarkus 3, use the 1.x line, see the table below.

## Compatibility

| quarkus-rsql               | Quarkus       | Java |
|----------------------------|---------------|------|
| 2.x                        | 4.x           | 21+  |
| 1.2.x                      | 3.27+ (3.x)   | 17+  |
| 1.0.2 – 1.1.x              | 3.27+ (3.x)   | 17+  |
| 1.0.0 – 1.0.1              | 3.40          | 17+  |

Version 1.2.0 also runs on Quarkus 4.0 with Java 21, but 2.x is the line maintained for Quarkus 4.

## Installation

Set `quarkus-rsql.version` to the version that matches your Quarkus version in the table above, such as `2.0.0` for Quarkus 4 or `1.2.0` for Quarkus 3.

```xml
<properties>
    <quarkus-rsql.version>2.0.0</quarkus-rsql.version>
</properties>

<dependency>
    <groupId>io.github.matheuslealpa</groupId>
    <artifactId>quarkus-rsql</artifactId>
    <version>${quarkus-rsql.version}</version>
</dependency>
```

See the [documentation](https://matheuslealpa.github.io/quarkus-rsql/) for details, also available in [Portuguese](https://matheuslealpa.github.io/quarkus-rsql/pt-br/).

> **Status:** preview. Native mode works and has been tested with the [demo project](https://github.com/matheuslealpa/quarkus-rsql-demo), but isn't tested in CI yet.

## Building

```shell
mvn install
```
