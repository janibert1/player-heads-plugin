# PlayerHeads

A tiny Paper plugin for Horizons SMP that drops a player's own head item when they die.

## What it does

Whenever a player dies, the plugin drops a `PLAYER_HEAD` item at their death location, textured and
named after them (owner set to the victim, displayed as `"<PlayerName>'s Head"`). It's a small
flavor/vanity addition — a way for other players (or the victim, on their next life) to pick up and
keep a memento of that death, display it, use it in a base, etc.

There is no cooldown, chance roll, or condition — every player death drops exactly one head. The
plugin has no commands, no permissions, and no configuration file; it's just a single event listener.

This is one of several small custom plugins built for Horizons SMP. It is unrelated to the
`floatingheads` and `phantom-heads` plugins from the same server — those are separate projects with
different behavior.

## Building

Requires Java 21 and Maven.

```bash
mvn package
```

The built jar will be at `target/player-heads-1.0.jar`.

## Installing

Drop the built jar into your Paper server's `plugins/` folder and restart (or reload) the server.

Requires Paper (or a Paper-based fork) targeting Minecraft 1.21.x — the plugin is built against the
`paper-api` 1.21.11 and declares `api-version: "1.21"` in `plugin.yml`.

## Commands / Permissions / Configuration

None. The plugin only registers a `PlayerDeathEvent` listener; there is nothing to configure.
