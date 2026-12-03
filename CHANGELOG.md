# Changelog

All notable changes to this project are documented here.
Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [SemVer](https://semver.org/).

## [0.2.0] - 2026-12-02

### Changed
- BREAKING: escopo reduzido a performance e backpressure do sistema; o fluxo de trabalho (comandos start/change/..., agentes, papéis por modelo) saiu para o projeto keel (https://github.com/flipb1t/keel).

### Added
- Skill `lastro` rewritten with seven sections: measure first, targets in the spec, load test as a sensor, baseline and elimination, backpressure, checklist, observability.
- Load test template (k6, limits, results table).
- Commands `measure`, `load`, `audit` (`medir`, `carga`, `auditar` in `lastro-pt`) and the read-only `performance-reviewer` agent (`revisor-performance`).

### Removed
- All previous commands, agents, role-per-model rules, AGENTS/STATE templates and the NOTICE file.

## [0.1.0] - 2026-12-02

### Added
- Initial release: marketplace with two plugins, `lastro` (English) and `lastro-pt` (Brazilian Portuguese).
- Repository skeleton, READMEs (en, pt-BR), license, contributing guide.
