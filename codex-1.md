# Codex Task: Update obsidian-mitre-attack to latest MITRE ATT&CK data with minimal changes

## Goal

Update the cloned `vincenzocaputo/obsidian-mitre-attack` repository so it generates Obsidian notes from the latest MITRE ATT&CK STIX data.

Use the least amount of change possible.

Do not rewrite the project.
Do not change the output structure unless required for compatibility.
Do not refactor templates, note layout, graph generation, or naming conventions unless the current code fails against the latest ATT&CK data.

## Current situation

The repository already pulls ATT&CK data from:

```yaml
repository-url: https://raw.githubusercontent.com/mitre-attack/attack-stix-data/master
```

The current `config.yml` pins ATT&CK to an older version:

```yaml
version: 17.0
```

The latest Enterprise ATT&CK collection currently available in `attack-stix-data` is:

```yaml
version: 19.1
```

## Required change

Edit only `config.yml` first.

Change:

```yaml
version: 17.0
```

To:

```yaml
version: 19.1
```

Keep the rest of the file unchanged:

```yaml
repository-url: https://raw.githubusercontent.com/mitre-attack/attack-stix-data/master
version: 19.1

mitre-object-types:
  tactics: true
  techniques: true
  mitigations: true
  groups: true
  software: true
```

## Alternative option

If the user wants this repository to always pull the latest ATT&CK data in the future, remove the `version:` line entirely.

That would cause the script to pull:

```text
enterprise-attack/enterprise-attack.json
```

instead of:

```text
enterprise-attack/enterprise-attack-19.1.json
```

Do not choose this option unless explicitly requested. Prefer the pinned `19.1` value because it is reproducible.

## Validation steps

After changing `config.yml`, run:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

rm -rf /tmp/obsidian-mitre-attack-test
mkdir -p /tmp/obsidian-mitre-attack-test

python run.py -d enterprise-attack -o /tmp/obsidian-mitre-attack-test
```

Confirm these directories are created:

```bash
find /tmp/obsidian-mitre-attack-test -maxdepth 2 -type d | sort
```

Expected directories:

```text
/tmp/obsidian-mitre-attack-test
/tmp/obsidian-mitre-attack-test/groups
/tmp/obsidian-mitre-attack-test/mitigations
/tmp/obsidian-mitre-attack-test/software
/tmp/obsidian-mitre-attack-test/tactics
/tmp/obsidian-mitre-attack-test/techniques
```

Run basic spot checks:

```bash
grep -R "TA0003" /tmp/obsidian-mitre-attack-test/tactics /tmp/obsidian-mitre-attack-test/techniques | head
grep -R "T1053" /tmp/obsidian-mitre-attack-test/techniques | head
grep -R "mitre-attack:" /tmp/obsidian-mitre-attack-test | head
```

The script should complete without traceback.

## Only if the latest STIX data causes runtime errors

Do not make these changes pre-emptively. Apply them only if the script fails.

### Compatibility fix 1: missing `revoked`

If the script fails with:

```text
KeyError: 'revoked'
```

In `src/stix_parser.py`, change:

```python
and not tech['revoked']
```

To:

```python
and not tech.get('revoked', False)
```

### Compatibility fix 2: missing `description`

If the script fails with a missing `description` key on software, groups, mitigations, or techniques, change direct dictionary access to safe `.get()` access.

Examples:

```python
technique_obj.description = tech.get('description', '')
software_obj.description = sw.get('description', '')
mitigation_obj.description = mitigation.get('description', '')
group_obj.description = group.get('description', '')
```

Only apply this where the traceback proves it is needed.

### Compatibility fix 3: deprecated objects

If deprecated objects appear unexpectedly, normalise checks to boolean style.

For groups, change:

```python
if group.get('x_mitre_deprecated', False) != 'true':
```

To:

```python
if not group.get('x_mitre_deprecated', False):
```

Again, only apply if validation shows deprecated objects are being included or causing issues.

## Do not change

Do not change:

- `res/templates/*`
- generated markdown layout
- folder names
- canvas generation
- hyperlink generation
- object model classes
- dependency versions

Unless required to make ATT&CK `19.1` run successfully.

## Commit expectations

Create a small patch.

Preferred patch:

```text
config.yml
```

Only include source code changes if validation fails and a small compatibility fix is required.

Suggested commit message:

```text
Update MITRE ATT&CK data version to 19.1
```

## Final response required from Codex

After completing the task, report:

1. Files changed.
2. Whether the parser ran successfully.
3. Output directory used for validation.
4. Any compatibility fixes applied.
5. Any unresolved errors.
