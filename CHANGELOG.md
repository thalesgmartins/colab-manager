# Changelog

## [0.4.0](https://github.com/thalesgmartins/colab-manager/compare/v0.3.1...v0.4.0) (2026-12-21)


### Features

* **api:** add per-GPU rate estimates and actionable error hints ([46729cd](https://github.com/thalesgmartins/colab-manager/commit/46729cdffb8db2bfe8fadf765039241562559eac))
* **api:** session tools for chat test and file transfer ([4698dc4](https://github.com/thalesgmartins/colab-manager/commit/4698dc40b4eee1e0fe4db71461b3ca71a095cbd7))
* **ui:** detail sheet for sessions, environments and history ([1d904b6](https://github.com/thalesgmartins/colab-manager/commit/1d904b6be60b1547a4db7059698769e96672dfeb))
* **ui:** lighter, more fluid motion ([66ba89d](https://github.com/thalesgmartins/colab-manager/commit/66ba89dd41c34135287044e96f1d07d762f5391e))
* **ui:** redesign the web panel ([8275532](https://github.com/thalesgmartins/colab-manager/commit/827553257bfc641d2de4408fb720d6c20da96128))
* **ui:** redesign the web panel and add a detail view ([33644a4](https://github.com/thalesgmartins/colab-manager/commit/33644a4cab1a27d0942f5190f330af0f802b32c7))


### Bug Fixes

* **api:** download .py files byte-for-byte ([4dbc483](https://github.com/thalesgmartins/colab-manager/commit/4dbc4839654566f20485bacf750d8dc0d3ab3ed7))
* **ui:** honest cost copy and zero-balance hint ([645f3ce](https://github.com/thalesgmartins/colab-manager/commit/645f3ce5a42b985caddfbf96e1f3b4b8b1147d9e))


### Documentation

* add redesign audit and change log ([e2d6af6](https://github.com/thalesgmartins/colab-manager/commit/e2d6af685e38874872e414a1ea42d3923070fb65))
* describe the redesigned panel in the README ([0b4d8ea](https://github.com/thalesgmartins/colab-manager/commit/0b4d8eaf4919230f188faf0cbef65b69b93dd175))

## [0.3.1](https://github.com/thalesgmartins/colab-manager/compare/v0.3.0...v0.3.1) (2026-12-19)


### Bug Fixes

* use Google OIDC v1 userinfo endpoint and allow Ollama cross-host origins ([377c12f](https://github.com/thalesgmartins/colab-manager/commit/377c12fa205958d47a2dd87c8f9bedbba56daf09))

## [0.3.0](https://github.com/thalesgmartins/colab-manager/compare/v0.2.1...v0.3.0) (2026-12-19)


### Features

* complete v0.3.0 hardening, modular refactor, contextual UX, history filters/CSV, and mypy/coverage CI ([561f3c0](https://github.com/thalesgmartins/colab-manager/commit/561f3c0be7b2e207fdb2f557753444b6e2c0beb5))

## [0.2.1](https://github.com/thalesgmartins/colab-manager/compare/v0.2.0...v0.2.1) (2026-12-18)


### Documentation

* improve quickstart, Google OAuth2 setup, and token troubleshooting ([5b96a5f](https://github.com/thalesgmartins/colab-manager/commit/5b96a5f57cbc6b2c4181e816d889c3afbc0e960c))

## [0.2.0](https://github.com/thalesgmartins/colab-manager/compare/v0.1.0...v0.2.0) (2026-12-18)


### Features

* decouple standalone colab-manager with dual-plane auth and core resilience ([9802643](https://github.com/thalesgmartins/colab-manager/commit/980264347572689ad34f705f9ae8db5329277eb2))

## 0.1.0 (2026-12-16)


### Features

* add interactive WebSocket PTY terminal (xterm.js) with SSH ControlMaster multiplexing ([ac0395c](https://github.com/thalesgmartins/colab-manager/commit/ac0395cb535dc24eed6530a0866f6b83fbac7780))
* initial Colab AI Manager web dashboard, YAML presets, Docker setup, and CLI scripts ([e19c31d](https://github.com/thalesgmartins/colab-manager/commit/e19c31d4af2ef092d6e86c23e82af415355fcf19))
* refactor dashboard with SSE live logs, tabbed UI, preset form CRUD, and upgraded terminal ([95dfb4f](https://github.com/thalesgmartins/colab-manager/commit/95dfb4f81cadebb790ad445ecff9de3d92a47b23))
* release v0.1.0 architecture, Midas API, tests, and CI/CD workflows ([4dc94a0](https://github.com/thalesgmartins/colab-manager/commit/4dc94a004d89957b00a682d877608d5567298baf))


### Bug Fixes

* pass -F /dev/null to ssh to ignore mounted ~/.ssh/config ownership in Docker ([e2d7f19](https://github.com/thalesgmartins/colab-manager/commit/e2d7f194479748b288cd21feab3a56f80b34d334))
