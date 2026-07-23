# Inline Backends for Plugins

The core's `storage.yml` routes **EverNifeCore's** data (PlayerData, PDSections, accounts). Sometimes a
plugin wants to route its **own** data - a big payload that doesn't belong in a PDSection - to a backend
its **own** config declares. `ECStorage.openBackend(...)` is that door: a plugin depending on
EverNifeCore opens a fresh, **plugin-owned** [EveryDatabase](https://github.com/EverNife/EveryDatabase/wiki)
`Storage` from an inline single-backend block, using the same engine and the same drivers the core
already downloaded at boot.

This is the *"store a pointer in PlayerData, the volume elsewhere"* pattern: keep a small per-player
index in a [PDSection](PlayerData-and-PDSections) (routed by the core's `storage.yml`) and put the fat
data on a backend the plugin's config points at.

---

## The inline backend shape

An inline backend is a simplified form of a `storage.yml` backend: the **single child key IS the backend
type**, enabling is implicit (declaring it *is* enabling it), and **exactly one** is declared - there is
no `enabled` and no separate `type` field.

```yaml
# in YOUR plugin's config.yml
storage:
  mongo:                          # the child key names the type
    url: "mongodb://localhost:27017"
    db: myplugin
```

Switching backend means replacing that one block with another type:

```yaml
storage:
  groupedfile:
    path: plugins/MyPlugin/Data/groupedfile
    format: yaml
```

Valid types are the same as `storage.yml`: `groupedfile | localfile | sql | postgresql | h2 | mongo |
memory` (see [Storage Backends](Storage-Backends)).

---

## Seeding the block: `writeInlineBackendTemplate`

Rather than ship a static default, seed the block programmatically so it arrives commented and with your
plugin's preferred default. It is **idempotent**: if a backend is already declared it returns untouched,
keeping the admin's choice - safe to call on every load.

```java
import br.com.finalcraft.evernifecore.storage.config.StorageYamlDefaults;
import br.com.finalcraft.everyconfig.config.section.ConfigSection;

ConfigSection storage = config.getConfigSection("storage");

// Convenience default: a groupedfile (YAML) backend, fully documented.
StorageYamlDefaults.writeInlineBackendTemplate(storage, "plugins/MyPlugin/Data");
```

The full signature lets you pick the seeded type, the file format and a compact vs. full header:

```java
StorageYamlDefaults.writeInlineBackendTemplate(
    storage,
    "plugins/MyPlugin/Data",              // base folder; each file backend gets a /<type> subfolder
    BackendType.MONGO,                    // the type to seed (null = groupedfile)
    null,                                 // FileFormat (null = YAML); ignored for non-file types
    false);                               // false = full type catalog in the comment; true = compact
```

`format` is meaningful only for the file backends (`groupedfile`/`localfile`); on any other type it is
dropped (there is no file format to pick). Each file backend is rooted in its own
`baseStoragePath/<type>` subfolder, so switching type never makes two backends share a directory.

---

## Opening it: `ECStorage.openBackend`

```java
import br.com.finalcraft.evernifecore.storage.ECStorage;
import br.com.finalcraft.evernifecore.storage.OwnedBackend;
import br.com.finalcraft.everydatabase.Repository;
import br.com.finalcraft.everydatabase.codec.Codec;

// onEnable - the storage is created AND connected before this returns:
OwnedBackend backend = ECStorage.openBackend(config.getConfigSection("storage"));
Repository<UUID, Snapshot> repo = backend.storage().repository(MY_DESCRIPTOR);
Codec<Snapshot> codec = backend.defaultCodec(Snapshot.class); // a codec that honours the configured format

repo.save(new Snapshot(...)).join();
```

`openBackend` parses the inline block, creates the storage, and `init()`s (connects) it before returning
an `OwnedBackend` - a small handle pairing the live `Storage` (`backend.storage()`) with the backend
definition it came from (`backend.definition()`, and the `backend.defaultCodec(Class)` shortcut above). A
backend that cannot be reached **throws a `StorageConfigException` directly** - the exception is unwrapped
from the `CompletionException` that `join()` would otherwise nest it in, so a plain
`catch (StorageConfigException e)` catches it, and `e.getCause()` is the original connection failure. On
that failure the half-created storage is torn down for you, so a failed open leaves no orphaned pool or
handle. Because the drivers are already on the classpath from the core's boot, whichever type the admin
picks just works - no per-plugin driver management.

There is also an overload taking an explicit `StorageLogConfig` when you want to tune the storage log.

### Lifecycle: it's yours to close

Unlike `ECStorage.backend(name)` / `ECStorage.defaultBackend()` (which hand you the core's shared,
core-managed backends), `openBackend` returns an `OwnedBackend` that is **yours**. It does **not** touch
the core's registry, and you must close it when your plugin disables:

```java
// onDisable
backend.close().join();
```

Access it only after the core's storage bootstrap has run - i.e. from your `onEnable`, not `onLoad`.
`ECStorage` throws a clear `IllegalStateException` if you reach it too early.

---

## The on-disk format comes from your codec

> ⚠️ **Gotcha worth knowing.** For a plugin-owned backend opened this way, the file `format` field in
> the inline block does **not** automatically decide how your entities are written to disk - the **codec
> on your `EntityDescriptor`** does. `openBackend` hands you the storage through an `OwnedBackend`, but it
> does not attach a codec to your descriptor for you; your descriptor's codec (e.g. a `JacksonJsonCodec`)
> is what serialises your entity. So if you want YAML files, give your descriptor a YAML codec - flipping
> `format: yaml` on the inline block alone will not change what your repository writes. The shortcut is
> `backend.defaultCodec(Type.class)`: it derives exactly the codec the core would use for that `format`
> (a file backend picks YAML or pretty JSON; every other backend uses compact JSON), so you can honour
> the configured `format` without hand-picking one.

Define your entity and its codec the EveryDatabase way -
[Defining Entities](https://github.com/EverNife/EveryDatabase/wiki/Defining-Entities) and
[Codecs](https://github.com/EverNife/EveryDatabase/wiki/Codecs).

---

## See also

- [Storage Backends](Storage-Backends) - the core's `storage.yml` and the shared backends.
- [PlayerData & PDSections](PlayerData-and-PDSections) - the "pointer" half of the pattern.
- [EveryDatabase: Quick Start](https://github.com/EverNife/EveryDatabase/wiki/Quick-Start) - the
  describe → open → use → close lifecycle in full.
