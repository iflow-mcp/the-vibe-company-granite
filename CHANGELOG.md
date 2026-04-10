# Changelog

## [0.1.9](https://github.com/The-Vibe-Company/Granite/compare/granite-mem-v0.1.8...granite-mem-v0.1.9) (2026-04-10)


### Features

* add `granite wakeup` command + MCP tool ([085006d](https://github.com/The-Vibe-Company/Granite/commit/085006d97c46f42534939d04e046ed015ea05277))
* add asset attachments (images, videos, PDFs) ([0c310be](https://github.com/The-Vibe-Company/Granite/commit/0c310becec4ee62d624b5322ced30954d7f745a7))
* add deterministic garden planning ([b51f3a0](https://github.com/The-Vibe-Company/Granite/commit/b51f3a01e86df0c797310c2a0812d705fdc919b9))
* add document import and doc-aware MCP workflows ([7dc9c91](https://github.com/The-Vibe-Company/Granite/commit/7dc9c91a1cb3d01ddac8e62fb8bba0f55e490f65))
* add explicit document extraction ([572124e](https://github.com/The-Vibe-Company/Granite/commit/572124e20371f0e5219888e39c8e5c4b5d09ec69))
* add vault-garden skill + fix graph visualization ([ef81a88](https://github.com/The-Vibe-Company/Granite/commit/ef81a88fbb2cd9d798e17e0b34d38c0a7207b17e))
* commitzen ([0986ce8](https://github.com/The-Vibe-Company/Granite/commit/0986ce8daac7895ebaa9fceb651e83f11ab3295c))
* **garden:** add explicit opportunity adjudication ([95c07a3](https://github.com/The-Vibe-Company/Granite/commit/95c07a35d82b64c6333c848305e1273090aea17e))
* improve graph preview interactions ([0451074](https://github.com/The-Vibe-Company/Granite/commit/0451074d2430a34bc786c1b67ea374f817ea018f))
* redesign graph visualization — monochrome, organic, spread-out ([09dc8d7](https://github.com/The-Vibe-Company/Granite/commit/09dc8d73ea569aaac436b3970f182ae1706838d0))
* refactor Granite MCP around workflow tools ([8a14c27](https://github.com/The-Vibe-Company/Granite/commit/8a14c27ec03afe6cb0dba9b89f173c5bb9c48d7f))
* refine graph atlas UX ([1574ade](https://github.com/The-Vibe-Company/Granite/commit/1574ade847506bb67148d97ac70cc862d8345f89))
* refine graph-first web ui ([e17b4b5](https://github.com/The-Vibe-Company/Granite/commit/e17b4b5eec439d5d40952aba6178b93a955eb7d0))
* store imported document content ([1d3cae1](https://github.com/The-Vibe-Company/Granite/commit/1d3cae1b915857ea53520dd0c1202bd8d0f7b484))
* tighten graph clustering ([f3df958](https://github.com/The-Vibe-Company/Granite/commit/f3df95893a31ba690831a1b2aa6400eefa8f9d04))


### Bug Fixes

* better node size scaling in graph visualization ([4389fa3](https://github.com/The-Vibe-Company/Granite/commit/4389fa3f9c4884b63cb3e1768c120c8c0959a602))
* make index rebuild atomic ([1be56a5](https://github.com/The-Vibe-Company/Granite/commit/1be56a5d3546d9547ac0df862b862c82eddfb5d8))
* search uses OR instead of AND for multi-word queries ([f47ca42](https://github.com/The-Vibe-Company/Granite/commit/f47ca424600a9a215c5d1aa23306ea527a39f3d7))
* sync index after CLI edit/append so wikilinks are tracked ([1153c93](https://github.com/The-Vibe-Company/Granite/commit/1153c9312e8b1f3e95a19b627fd0cf08ef892fe5))
* z.record needs two args in wakeup schema ([4180911](https://github.com/The-Vibe-Company/Granite/commit/4180911d6c750d9ebc93d1436b8fa2597a6dd265))

## [0.1.8](https://github.com/The-Vibe-Company/Granite/compare/granite-mem-v0.1.7...granite-mem-v0.1.8) (2026-04-04)


### Features

* add agent-friendly note protocol metadata ([#22](https://github.com/The-Vibe-Company/Granite/issues/22)) ([68b0527](https://github.com/The-Vibe-Company/Granite/commit/68b05277f55587fabb2b29aa05eadb95b5101dfa))
* redesign web UI with command palette, mobile nav, and accessibility ([2cb8a46](https://github.com/The-Vibe-Company/Granite/commit/2cb8a46c9b6998371051bd101437d3f6cc4f6296))
* remove sync, upgrade MCP server to knowledge compiler ([207794a](https://github.com/The-Vibe-Company/Granite/commit/207794a9f1c811663746b5c7beed9d54811e1e3f))
* split granite skill into loop-phase skills ([#25](https://github.com/The-Vibe-Company/Granite/issues/25)) ([f751d34](https://github.com/The-Vibe-Company/Granite/commit/f751d341bc26fc39b4b57077332ca22b87009d94))

## [0.1.7](https://github.com/The-Vibe-Company/Granite/compare/granite-mem-v0.1.6...granite-mem-v0.1.7) (2026-03-31)


### Features

* rename cli ([#20](https://github.com/The-Vibe-Company/Granite/issues/20)) ([14f194c](https://github.com/The-Vibe-Company/Granite/commit/14f194c6409ab207fa0b6983c2e8a2e50e5c8a41))

## [0.1.6](https://github.com/The-Vibe-Company/Granite/compare/granite-mem-v0.1.5...granite-mem-v0.1.6) (2026-03-31)


### Features

* rename mem skill to granite ([#18](https://github.com/The-Vibe-Company/Granite/issues/18)) ([9fd55e6](https://github.com/The-Vibe-Company/Granite/commit/9fd55e6cac13a95ee9ffb733d2cd28a05baf4615))

## [0.1.5](https://github.com/The-Vibe-Company/Granite/compare/granite-mem-v0.1.4...granite-mem-v0.1.5) (2026-03-31)


### Features

* multi-device sync system + Granite Cloud worker ([#15](https://github.com/The-Vibe-Company/Granite/issues/15)) ([e4126fb](https://github.com/The-Vibe-Company/Granite/commit/e4126fb42fd148b69eba1445aedf3f747139f28d))
* rename installed cli to granite ([#17](https://github.com/The-Vibe-Company/Granite/issues/17)) ([3fdba99](https://github.com/The-Vibe-Company/Granite/commit/3fdba99330478ab9c1b3639193932de724d6cebf))

## [0.1.4](https://github.com/The-Vibe-Company/Granite/compare/granite-mem-v0.1.3...granite-mem-v0.1.4) (2026-03-31)


### Features

* Add Granite MCP server ([#11](https://github.com/The-Vibe-Company/Granite/issues/11)) ([749010e](https://github.com/The-Vibe-Company/Granite/commit/749010e60452c4ee4e9e1ee8bd59a6b0fea5c6a5))


### Bug Fixes

* align release workflow with companion ([#13](https://github.com/The-Vibe-Company/Granite/issues/13)) ([717e55e](https://github.com/The-Vibe-Company/Granite/commit/717e55e10ab49caa1034a1b6ef967653a33bc992))
* harden CI and release-please workflow ([#12](https://github.com/The-Vibe-Company/Granite/issues/12)) ([94182cf](https://github.com/The-Vibe-Company/Granite/commit/94182cff781b8c87fa19653ce6f0b858e7d24658))

## [0.1.3](https://github.com/The-Vibe-Company/Granite/compare/granite-mem-v0.1.2...granite-mem-v0.1.3) (2026-03-30)


### Bug Fixes

* default vault location for mem init ([#9](https://github.com/The-Vibe-Company/Granite/issues/9)) ([7db715b](https://github.com/The-Vibe-Company/Granite/commit/7db715b1aa08bec582e845629bffc7178a921f19))

## [0.1.2](https://github.com/The-Vibe-Company/Granite/compare/granite-mem-v0.1.1...granite-mem-v0.1.2) (2026-03-30)


### Features

* add local note recommendations ([#6](https://github.com/The-Vibe-Company/Granite/issues/6)) ([51ce939](https://github.com/The-Vibe-Company/Granite/commit/51ce939c2078487d903d77aa9da8fe6f59aab566))


### Bug Fixes

* rebuild recommendations after durable note updates ([#8](https://github.com/The-Vibe-Company/Granite/issues/8)) ([2f4dff3](https://github.com/The-Vibe-Company/Granite/commit/2f4dff3ff2b59a897351c41fc9ec66a816c7fa30))

## [0.1.1](https://github.com/The-Vibe-Company/Granite/compare/granite-mem-v0.1.0...granite-mem-v0.1.1) (2026-03-30)


### Features

* add CI/CD pipeline with release-please and NPM publishing ([cd6afa1](https://github.com/The-Vibe-Company/Granite/commit/cd6afa1871f70d9a24aad1ce605ab829ba1fbdda))
* add CI/CD pipeline with release-please and NPM publishing ([cd6afa1](https://github.com/The-Vibe-Company/Granite/commit/cd6afa1871f70d9a24aad1ce605ab829ba1fbdda))
* add CI/CD pipeline with release-please and NPM publishing ([72468e1](https://github.com/The-Vibe-Company/Granite/commit/72468e16d6538bd159f1ea275b272ff31ebad4a3))
