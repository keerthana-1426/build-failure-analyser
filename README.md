# build-failure-analyser

## Guardian local validation profile

The repository is configured for isolated Guardian feature testing. Enable the temporary profile with:

```yaml
guardian.validation.mode=true
```

The profile excludes `commit_report.txt`, `.guardian.yml`, `guardian.personal.yml`, Markdown/text files, `target/`, and `.git/`.

### Personal rules

Add or change `guardian.personal.yml`:

```yaml
custom_rules:
  - rule: "Every controller must log rejected requests"
    severity: WARNING
```

Run a commit/Guardian analysis and confirm only the personal rule contributes an extra finding.

### Rule merge

Personal rules are merged on top of project rules from `.guardian.yml`. Repeat a rule with the same text to verify duplicate entries are collapsed; keep distinct rules to verify merged output.

```yaml
# Project: .guardian.yml
custom_rules:
  - rule: "Every controller must have exception handling"
    severity: ERROR

# Personal: guardian.personal.yml
custom_rules:
  - rule: "Every controller must log rejected requests"
    severity: WARNING
```

### AI custom rules

Test agentic AI rules independently:

```yaml
ai:
  enabled: true
custom_rules:
  - rule: "Every controller must have exception handling"
    severity: ERROR
```

Temporarily add code that omits exception handling, then verify the AI finding appears under `AI Findings`, not in the static-analysis section.

### Risk score

Risk uses real findings, AI findings, and security findings only. It must not infer failure from passing tests:

```yaml
guardian:
  validation:
    mode: true
  risk_scoring:
    sources:
      - real_findings
      - ai_findings
      - security_findings
    infer_failed_tests: false
```

### Rule packs

A temporary pack can be represented as a named group of custom rules:

```yaml
rule_packs:
  controllers:
    - rule: "Every controller must have exception handling"
      severity: ERROR
    - rule: "Controllers should not expose stack traces"
      severity: ERROR
```

Enable one pack at a time while validating its findings.

### Plugins

Enable one analyzer at a time:

```yaml
java:
  quality_checks:
    checkstyle:
      enabled: true
    naming:
      enabled: true
    duplication:
      enabled: true
    dependency_security:
      enabled: true
```

Static analysis is limited to five displayed violations, followed by `... and N additional violations`.

### Console sections

```text
AI Findings (1)
----------------
Missing exception handling

Keyword Findings (0)

Static Analysis Findings (2)
----------------------------
Unused import
Naming violation

Risk Score: 40/100
```