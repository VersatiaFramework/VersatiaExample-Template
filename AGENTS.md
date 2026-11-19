# AGENTS.md

How to work on this plugin, for AI coding assistants. It is a Paper plugin built on
[Versatia](https://versatia.dev/), a Kotlin framework: the plugin declares what it has, and the
framework wires it into the server. Keep this file and add the plugin's own rules at the end.

## Read first

- <https://versatia.dev/llms.txt>: the documentation's index for assistants, with the rules, the
  Bukkit code Versatia replaces and every page. Each page is Markdown at its address plus `.md`;
  its Kotlin snippets carry the Versatia imports they need.
- <https://versatia.dev/symbols.md>: the package, signature and summary of every public
  declaration of VersatiaAPI and the module APIs. Look up an import here instead of guessing it.
- <https://versatia.dev/llms-full.txt>: the whole developer documentation in one file.

Read the page of a feature before using it.

## Stack

- Kotlin on Java 25 for Paper 26.3, built with Gradle (Kotlin DSL).
- `build.gradle.kts` compiles against VersatiaAPI with `compileOnly` and runs its KSP processor
  with `ksp`; every version comes from VersatiaCatalog (`libs.*`), picked by `versatiaVersion` in
  `gradle.properties`. A plugin using a module (such as the Database module) depends on
  VersatiaStarter instead of VersatiaAPI.
- On the server, VersatiaCore provides Kotlin, kotlinx.coroutines and VersatiaAPI.

## Build and check

- `./gradlew build -x deployPlugin` compiles, runs the compile-time checks and `checkPluginYml`.
  Build after every change; without `-x deployPlugin` the JAR is also copied to the `pluginsDir`
  of `local.properties`.
- A compile-time error says what is wrong, where, and how to fix it: apply that fix. Never
  silence it by widening visibility, adding reflection or moving code out of a bean.
- `build/generated/ksp/main/kotlin` holds the generated descriptor: exactly what the runtime
  executes.

## Rules

- The main class extends `VersatiaPlugin`, which seals `onEnable` and `onDisable`; work at start,
  reload or stop is an `@AutoInvoke` function (`Phase.PLUGIN_RELOAD_OR_START` for what a reload
  repeats).
- `src/main/resources/plugin.yml` lists `VersatiaCore` under `depend:`. Never add a
  `paper-plugin.yml`, and never shade or list Kotlin, kotlinx.coroutines, VersatiaAPI or Paper.
- Objects the plugin needs are beans (`@LocalBean`) with constructor injection; an optional
  dependency is a parameter with a default value. A bean that only logs takes `logger: Logger`,
  not the plugin.
- Configuration is `@Value` properties declared `var`; their defaults live in the shipped file,
  `src/main/resources/resources/config.yml`, which is extracted to the data folder. What derives
  from a value is rebuilt in a `PLUGIN_RELOAD_OR_START` function, never computed in a
  constructor.
- Every class implementing `Listener` is registered by itself. Timed work is a `BackgroundTask` or
  a coroutine of the injected `PluginScope`, not the Bukkit scheduler.
- Player-facing text is a message in `src/main/resources/resources/messages/*.yml` that names
  styles (`<positive>`, `<negative>`, `<accent>`), never colours.
- Server-wide calls go through `VersatiaEngine` (`VersatiaEngine.playerOrNull(name)`) instead of
  `Bukkit`. A password, token or API key is a `Secret`, never a `String`.
- The code compiles without warnings.
