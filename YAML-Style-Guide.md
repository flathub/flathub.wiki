YAML is a very flexible language so to make it easier for everybody involved there are a few guidelines to follow when submitting manifests to Flathub.

- 2 spaces for indentation

- Insert whitespace between modules

```yaml
modules:
  - name: module-one
    sources:
      - type: archive
        url: 'https://example.org'
 
  - name: module-two
    sources:
      - type: archive
        url: 'https://example.org'

  - name: module-three
    sources:
      - type: archive
        url: 'https://example.org'
```

- Always indent child elements

```yaml
# GOOD:
modules:
  - name: foo
    sources:
      - type: bar

# BAD:
modules:
- name: foo
  sources:
  - type: bar
```