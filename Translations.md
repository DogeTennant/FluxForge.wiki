# Translations

FluxForge ships with English (`en_us`) and Czech (`cs_cz`) translations. All player-facing messages are translatable.

---

## Switching Language

Set the active language in `config.yml`:

```yaml
language: en_us
```

Then run `/ff reload` or restart the server. You can also switch in-game with `/ff language <code>`.

---

## Adding a New Language

1. Navigate to `plugins/FluxForge/translations/`
2. Copy `en_us.yml` and rename it to your language code (e.g. `de_de.yml`, `fr_fr.yml`)
3. Translate all the values - keep the keys (left side) unchanged, only change the values (right side)
4. Set `language: de_de` in `config.yml`
5. Run `/ff reload`

### Example

```yaml
# Original English
machine-placed: "&b[FluxForge] &f{machine} placed!"

# German translation
machine-placed: "&b[FluxForge] &f{machine} platziert!"
```

---

## Color Codes

Translation files use the `&` color code format standard in Minecraft plugins:

| Code | Color |
|------|-------|
| `&a` | Green |
| `&b` | Aqua |
| `&c` | Red |
| `&e` | Yellow |
| `&f` | White |
| `&7` | Gray |

---

## Placeholders

Some messages include placeholders in `{curly braces}`. These are replaced at runtime with actual values. Do not remove them from your translation.

```yaml
# {machine} is replaced with the machine's display name
machine-placed: "&b[FluxForge] &f{machine} placed!"

# {energy} is replaced with the current FE value
network-energy: "&7  Network Energy: &a{energy} FE"
```

---

## Fallback

If a key is missing from your translation file, FluxForge automatically falls back to the English (`en_us`) value. This means partial translations work fine — you only need to translate the keys you care about.

---

## Contributing Translations

If you have translated FluxForge into another language and would like to share it, feel free to open a pull request on the [GitHub repository](https://github.com/DogeTennant/FluxForge) adding your translation file to `src/main/resources/translations/`.