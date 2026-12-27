---
name: zcfg
description: Integrate zcfg (Zero Dependency Configuration Utility) into Java applications. Use when adding configuration loading, reading properties files, setting up application configuration, or integrating zcfg into a Java project. Triggers on "zcfg", "add configuration", "load properties", "application configuration with zcfg", or requests to use the zcfg library for configuration management.
argument-hint: "[project and the configuration it should load]"
---

Integrate zcfg into a Java application using $ARGUMENTS. Apply all rules below.

## What is zcfg

zcfg is a zero-dependency, single-class Java configuration loader. It reads standard Java properties files from multiple sources with defined precedence and provides type-safe access to configuration values.

- Source: https://github.com/AdamBien/zcfg
- Requires: Java 21+

## Source Integration

zcfg is integrated by refactoring its single class into the target project — no Maven dependency required.

**Source location:** https://github.com/AdamBien/zcfg/blob/main/src/main/java/airhacks/zcfg/ZCfg.java

1. Choose the package as described in [Target Package](#target-package)
2. Write the following source as `ZCfg.java` into it, with the `package` declaration set accordingly
3. Remove the accessors the application does not use; `load`, `loadProperties`, and `loadFromFile` always stay
4. Keep the remaining accessors package-private, as below — in the original they are public; only `load` stays public
5. Declare `@Origin` in the base package unless the application already has it (`/java-conventions`, Copied Source)

```java
package <target-package>;

import <base-package>.Origin;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import java.util.Properties;
import java.util.stream.Stream;

@Origin(url = "https://github.com/AdamBien/zcfg", version = "49c3ea0")
public class ZCfg {

    static final String PROPERTIES_FILE = "app.properties";
    static Properties CACHE;

    public static void load(String appName) {
        CACHE = loadProperties(appName);
    }

    static Properties loadProperties(String appName) {
        var properties = new Properties();
        var userHome = System.getProperty("user.home");
        var globalConfig = Path.of(userHome, "." + appName, PROPERTIES_FILE);
        if (Files.exists(globalConfig)) {
            loadFromFile(globalConfig, properties);
        }
        var localConfig = Path.of(PROPERTIES_FILE);
        if (Files.exists(localConfig)) {
            loadFromFile(localConfig, properties);
        }
        properties.putAll(System.getProperties());
        return properties;
    }

    static void loadFromFile(Path file, Properties properties) {
        try (var is = Files.newBufferedReader(file)) {
            properties.load(is);
        } catch (IOException e) {
            throw new IllegalStateException("Cannot load properties from: " + file, e);
        }
    }

    static String string(String key) {
        if (CACHE == null)
            throw new IllegalStateException("Call ZCfg.load(appName) first");
        return CACHE.getProperty(key);
    }

    static String string(String key, String defaultValue) {
        if (CACHE == null)
            throw new IllegalStateException("Call ZCfg.load(appName) first");
        return CACHE.getProperty(key, defaultValue);
    }

    static int integer(String key, int defaultValue) {
        if (CACHE == null)
            throw new IllegalStateException("Call ZCfg.load(appName) first");
        var value = CACHE.getProperty(key);
        return value != null ? Integer.parseInt(value) : defaultValue;
    }

    static boolean bool(String key, boolean defaultValue) {
        if (CACHE == null)
            throw new IllegalStateException("Call ZCfg.load(appName) first");
        var value = CACHE.getProperty(key);
        return value != null ? Boolean.parseBoolean(value) : defaultValue;
    }

    static List<String> strings(String key) {
        if (CACHE == null)
            throw new IllegalStateException("Call ZCfg.load(appName) first");
        var value = CACHE.getProperty(key);
        if (value == null)
            return List.of();
        return split(value);
    }

    static List<String> split(String value) {
        var values = value.split(",");
        return Stream.of(values)
                .map(String::trim)
                .toList();
    }
}
```

Replace `<target-package>` with the chosen package and `<base-package>` with the package that declares `@Origin`. The import in consuming classes becomes `import <target-package>.ZCfg;`.

## Target Package

zcfg is a `«utility»` in UML's sense: a class with static members only. It is refactored into the host and becomes the host's own code. The package below is a suggestion; the host's context decides:

1. the host's existing copy is used where it is — never add a second one, and move it only when asked; a copy inside an embedded subsystem (`/bce`) belongs to that subsystem and is not the host's
2. a component of the host that already owns configuration takes it, whatever that component is called
3. otherwise name the package after the responsibility it has in the host, in the host's own terms (e.g. `settings` where the host speaks of settings)
4. only when the host suggests nothing better: `<base-package>.configuration.control`

Follow the host's structure: the layer suffix applies to a host organized by `/bce`, a flat project gets none, and a single-file script has no package at all. Never name the package after the tool.

## Configuration Loading Order

`ZCfg.load("myapp")` merges properties from three sources, each overwriting the previous:

1. `$HOME/.myapp/app.properties` — global user configuration (`user.home` system property)
2. `./app.properties` — local project configuration (current working directory)
3. System properties via `-D` flags, e.g., `-Dserver.port=9090`

The app name passed to `load()` determines the global directory name: `load("myapp")` reads from `$HOME/.myapp/`.

## Properties File Format

Standard Java properties format:

```properties
server.port=8080
db.url=localhost:5432
db.timeout=30
debug.enabled=true
tags=web,api,backend
```

## API

### Initialization

Call once at application startup before accessing any values:

```java
ZCfg.load("myapp");
```

### Typed Accessors

Package-private, called by `Configuration` only:

| Method | Returns | Behavior |
|--------|---------|----------|
| `ZCfg.string(key)` | `String` | Returns value or `null` |
| `ZCfg.string(key, default)` | `String` | Returns value or default |
| `ZCfg.integer(key, default)` | `int` | Parses with `Integer.parseInt` |
| `ZCfg.bool(key, default)` | `boolean` | Parses with `Boolean.parseBoolean` |
| `ZCfg.strings(key)` | `List<String>` | Splits comma-separated values, trims whitespace |

All methods throw `IllegalStateException` if called before `load()`.

## Integration Example

`Configuration` sits next to `ZCfg` and is the overview of all settings — key, type, default, and meaning in one place:

```java
public interface Configuration {

    /// HTTP port the server listens on
    static int serverPort() {
        return ZCfg.integer("server.port", 8080);
    }

    /// host and port of the database
    static String dbUrl() {
        return ZCfg.string("db.url", "localhost:5432");
    }

    /// verbose diagnostic output
    static boolean debugEnabled() {
        return ZCfg.bool("debug.enabled", false);
    }

    /// labels attached to the application, empty if not set
    static List<String> tags() {
        return ZCfg.strings("tags");
    }
}
```

The application loads once and reads settings through `Configuration` only:

```java
public class App {
    public static void main(String[] args) {
        ZCfg.load("myapp");

        var port = Configuration.serverPort();
        var dbUrl = Configuration.dbUrl();
        var debug = Configuration.debugEnabled();
        var tags = Configuration.tags();

        // use configuration values
    }
}
```

Override at runtime without changing files:

```bash
java -Dserver.port=9090 -Ddb.url=prod-db:5432 -jar myapp.jar
```

## Integration Rules

1. Refactor `ZCfg.java` into the package chosen in [Target Package](#target-package) — never add it as a Maven dependency
2. Remove unused accessors and keep `@Origin` with its version on the class — it is the only trace of the source once the file lives in the project. Without a base package, replace the annotation and its import with `/// Copied from https://github.com/AdamBien/zcfg, 49c3ea0`
3. Call `ZCfg.load()` exactly once, early in the application lifecycle (main method, `@Initialized(ApplicationScoped.class)` observer, or servlet context listener)
4. Use typed accessors with defaults for resilience — avoid `string(key)` without a default unless the key is mandatory
5. The app name should match the project/application name in kebab-case or lowercase (e.g., `"myapp"`, `"order-service"`)
6. For list values, use comma-separated format: `tags=web,api,backend`
7. Do not call `load()` multiple times — the configuration is cached statically
8. Declare every key exactly once, as a literal, with its type, default, and a `///` comment, as a static method of the single `Configuration` interface next to `ZCfg`. Never assemble a key from parts or move it to a constant — a search for the key has to lead to its declaration. For a key family with a runtime part, keep the prefix literal in the call and pass the rest as a parameter: `ZCfg.string("tools.permissions." + toolName)`. Every business component may depend on `Configuration`, so a setting used by only one of them is declared there too. The `ZCfg` accessors are package-private, so application code in other packages can only read settings through `Configuration`; in a flat project or a single-file script this holds by convention
