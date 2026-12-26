# Cauldron

Cauldron is Procyonsoft's reusable CMS and AI application platform foundation, publicly available for self-hosting. Websites and applications install Cauldron as a versioned dependency, update it like a conventional CMS, and extend it through supported modules, themes, configuration, and content.

Cauldron is not copy-and-modify boilerplate. Django and Astro remain upstream dependencies; their source code is not vendored, forked, or embedded here.

## Repository map

- `src/cauldron/` — installable Python package and Django app integration.
- `packages/cauldron-astro/` — separately packaged Astro integration layer.
- `examples/django-consumer/` — Django project consuming the installed Cauldron package.
- `examples/astro-consumer/` — Astro site consuming `@procyonsoft/cauldron-astro`.
- `tests/` — Python tests for package, Django, health, and boundary behavior.
- `docs/` — architecture and development notes.

## Packages

- Python distribution/import name: `cauldron` version `0.1.0`.
- Astro package: `@procyonsoft/cauldron-astro` version `0.1.0`.
- `packages/cauldron-content` — value types, hash algorithm, registry, router.
- `packages/cauldron-cms-flatfile` — flat-file Markdown CMS provider.
- `packages/cauldron-workspace-flatfile` — change-set store, snapshots, file locks.
- `packages/cauldron-django-state` — Django state management module.
- `packages/cauldron-django-auth` — Django authentication module.
- `packages/cauldron-django-admin` — Django Admin integration module.
- `packages/cauldron-content-operations` — permissioned content control plane service.
- `packages/cauldron-content-api` — JSON HTTP API for content operations.
- `packages/cauldron-admin-content` — Django Admin integration for content operations.

## Quick start

```bash
python -m pip install -e '.[dev]'
pytest
cd packages/cauldron-astro
npm install
npm run build
npm run typecheck
```

See `docs/architecture.md` and `docs/development.md` for boundaries, commands, and deferred scope.

## License

Cauldron is licensed under the [Elastic License 2.0](LICENSE) (SPDX `Elastic-2.0`). You are free to use, modify, and self-host Cauldron. Offering Cauldron to third parties as a hosted or managed service is prohibited without a commercial license from Procyonsoft.
