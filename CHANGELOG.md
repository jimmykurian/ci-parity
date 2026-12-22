# Changelog

## [1.0.1](https://github.com/jimmykurian/ci-parity/compare/v1.0.0...v1.0.1) (2026-12-22)


### Bug Fixes

* **action:** extract the Windows archive with PowerShell when unzip is missing ([629b81c](https://github.com/jimmykurian/ci-parity/commit/629b81ca350ad433c1dd139f895ce523b8a3fd79))
* build with Go 1.27.5 for the encoding/json fix (GO-2026-7038) ([629b81c](https://github.com/jimmykurian/ci-parity/commit/629b81ca350ad433c1dd139f895ce523b8a3fd79))

## [1.0.0](https://github.com/jimmykurian/ci-parity/compare/v0.10.0...v1.0.0) (2026-10-29)


### Documentation

* prepare 1.0: drop the pre-1.0 wording and point examples at `@v1` ([#83](https://github.com/jimmykurian/ci-parity/issues/83)) ([7cf166c](https://github.com/jimmykurian/ci-parity/commit/7cf166c8f344a4243ab73ff2860cefdb4e9c6d6b))

## [0.10.0](https://github.com/jimmykurian/ci-parity/compare/v0.9.0...v0.10.0) (2026-10-29)


### Features

* allow setup and info commands by default, with builtin_allow to turn it off ([#80](https://github.com/jimmykurian/ci-parity/issues/80)) ([bcd9970](https://github.com/jimmykurian/ci-parity/commit/bcd99707afc3fb3d8469646ff8e1df7e079fe5fc)), closes [#50](https://github.com/jimmykurian/ci-parity/issues/50)


### Documentation

* record the field trial re-run: no false positives ([#82](https://github.com/jimmykurian/ci-parity/issues/82)) ([cba3d5d](https://github.com/jimmykurian/ci-parity/commit/cba3d5d9b0f53cd026b4ba783967de6e1ff00a5a))

## [0.9.0](https://github.com/jimmykurian/ci-parity/compare/v0.8.3...v0.9.0) (2026-10-29)


### Bug Fixes

* count names a make pattern rule makes as defined ([#76](https://github.com/jimmykurian/ci-parity/issues/76)) ([69c8ea4](https://github.com/jimmykurian/ci-parity/commit/69c8ea4aea88d8d081e9d3876e18067224f89096)), closes [#54](https://github.com/jimmykurian/ci-parity/issues/54)
* keep make targets that start with a dot ([#74](https://github.com/jimmykurian/ci-parity/issues/74)) ([2672f6f](https://github.com/jimmykurian/ci-parity/commit/2672f6ffdf9d6abe48639bebcc977b507d84dea3)), closes [#47](https://github.com/jimmykurian/ci-parity/issues/47)
* lower the go directive to 1.26.0 so go install works on Go 1.26 ([#78](https://github.com/jimmykurian/ci-parity/issues/78)) ([3612387](https://github.com/jimmykurian/ci-parity/commit/361238733b37e6e41fe48828a79867ecae0c727b)), closes [#49](https://github.com/jimmykurian/ci-parity/issues/49)
* name mise file tasks as mise does, and let includes replace the task dirs ([#72](https://github.com/jimmykurian/ci-parity/issues/72)) ([24bf089](https://github.com/jimmykurian/ci-parity/commit/24bf089193069b2325fafc85fbdc1db29ef95030)), closes [#45](https://github.com/jimmykurian/ci-parity/issues/45)
* read just lines with trailing comments, and every just 1.59 flag ([#73](https://github.com/jimmykurian/ci-parity/issues/73)) ([4a874a6](https://github.com/jimmykurian/ci-parity/commit/4a874a69bc6325ad31a27cd51e3c96e278f09638)), closes [#46](https://github.com/jimmykurian/ci-parity/issues/46)
* recognize go tool and go run of task's module as calling task ([#75](https://github.com/jimmykurian/ci-parity/issues/75)) ([33a1131](https://github.com/jimmykurian/ci-parity/commit/33a113151376086fa2f8788c59cebc1ea5108fe8)), closes [#55](https://github.com/jimmykurian/ci-parity/issues/55)
* skip the values of every task flag that takes one ([#69](https://github.com/jimmykurian/ci-parity/issues/69)) ([4e3f2b1](https://github.com/jimmykurian/ci-parity/commit/4e3f2b11ebaef391152bc46878eeb39260409052)), closes [#44](https://github.com/jimmykurian/ci-parity/issues/44)
* suggest a task only when every word of the inline command is literal ([#77](https://github.com/jimmykurian/ci-parity/issues/77)) ([6f0dfe6](https://github.com/jimmykurian/ci-parity/commit/6f0dfe69f4298c5bec9f99a7240c45f2e71a2fec)), closes [#48](https://github.com/jimmykurian/ci-parity/issues/48)
* suggest only tasks that run exactly the step's command ([#71](https://github.com/jimmykurian/ci-parity/issues/71)) ([8667610](https://github.com/jimmykurian/ci-parity/commit/86676100ca8b1fbd229fc7a8f72ca398b48d7775)), closes [#53](https://github.com/jimmykurian/ci-parity/issues/53)


### Documentation

* move the docs site to ci-parity.is-a.dev ([#60](https://github.com/jimmykurian/ci-parity/issues/60)) ([1809f78](https://github.com/jimmykurian/ci-parity/commit/1809f78b800485e0dba0ef8beb262102141d1c1a))


### Miscellaneous Chores

* release the v0.9.0 correctness fixes as 0.9.0 ([#79](https://github.com/jimmykurian/ci-parity/issues/79)) ([a49b98f](https://github.com/jimmykurian/ci-parity/commit/a49b98fdbe70579b0781eece5d2d1614e515ca19))

## [0.8.3](https://github.com/jimmykurian/ci-parity/compare/v0.8.2...v0.8.3) (2026-10-29)


### Documentation

* lead the README with the demo, install and quick start ([#67](https://github.com/jimmykurian/ci-parity/issues/67)) ([f843757](https://github.com/jimmykurian/ci-parity/commit/f8437578f2412bcbddd33b8e2b7b952068693c16))

## [0.8.2](https://github.com/jimmykurian/ci-parity/compare/v0.8.1...v0.8.2) (2026-10-29)


### Documentation

* name every supported runner in the action's description ([#63](https://github.com/jimmykurian/ci-parity/issues/63)) ([a639b04](https://github.com/jimmykurian/ci-parity/commit/a639b045a8de18fdbca32273db4bcfc2aff9002e)), closes [#43](https://github.com/jimmykurian/ci-parity/issues/43)

## [0.8.1](https://github.com/jimmykurian/ci-parity/compare/v0.8.0...v0.8.1) (2026-10-29)


### Bug Fixes

* suggest a task only where it runs in the step's working directory ([#61](https://github.com/jimmykurian/ci-parity/issues/61)) ([2d2e53e](https://github.com/jimmykurian/ci-parity/commit/2d2e53ec1f5f504bc7a2ad271d152bc80dc50a86)), closes [#42](https://github.com/jimmykurian/ci-parity/issues/42)

## [0.8.0](https://github.com/jimmykurian/ci-parity/compare/v0.7.0...v0.8.0) (2026-10-28)


### Features

* harden for 1.0: cross-platform tests, action download test, performance test, compatibility and JSON Schemas ([#35](https://github.com/jimmykurian/ci-parity/issues/35)) ([e0d461c](https://github.com/jimmykurian/ci-parity/commit/e0d461c8141ad906a1f6c0594c3f4b5dfd10e36a))

## [0.7.0](https://github.com/jimmykurian/ci-parity/compare/v0.6.0...v0.7.0) (2026-10-28)


### Features

* add a docs site with guides and rule pages, and link SARIF rules to them ([#32](https://github.com/jimmykurian/ci-parity/issues/32)) ([c64e68b](https://github.com/jimmykurian/ci-parity/commit/c64e68bb10a474346fdb723d7ddd5470590b6508))

## [0.6.0](https://github.com/jimmykurian/ci-parity/compare/v0.5.1...v0.6.0) (2026-10-28)


### Features

* add a pre-commit hook and mise install instructions ([#23](https://github.com/jimmykurian/ci-parity/issues/23)) ([37d3660](https://github.com/jimmykurian/ci-parity/commit/37d36605644a19d46f375793cb400070238825c0))

## [0.5.1](https://github.com/jimmykurian/ci-parity/compare/v0.5.0...v0.5.1) (2026-10-28)


### Documentation

* replace SPEC, PLAN and DECISIONS with topic docs ([#20](https://github.com/jimmykurian/ci-parity/issues/20)) ([2952e7a](https://github.com/jimmykurian/ci-parity/commit/2952e7ab8d52e617af78f093366f2eb02cd843a4))

## [0.5.0](https://github.com/jimmykurian/ci-parity/compare/v0.4.0...v0.5.0) (2026-10-28)


### Features

* **cli:** fix quoted values, one-line blocks and wrapped commands ([#17](https://github.com/jimmykurian/ci-parity/issues/17)) ([a3bf0c3](https://github.com/jimmykurian/ci-parity/commit/a3bf0c324e40d0a4f9a7ea93b33454236f47f4b2))

## [0.4.0](https://github.com/jimmykurian/ci-parity/compare/v0.3.0...v0.4.0) (2026-10-28)


### Features

* **cli:** add ci-parity fix to rewrite safe inline steps to their task ([#15](https://github.com/jimmykurian/ci-parity/issues/15)) ([f80e68b](https://github.com/jimmykurian/ci-parity/commit/f80e68bb84605ac264758464ef4ee49289905f48))

## [0.3.0](https://github.com/jimmykurian/ci-parity/compare/v0.2.0...v0.3.0) (2026-10-28)


### Features

* **runner:** read justfiles with runner: just ([#13](https://github.com/jimmykurian/ci-parity/issues/13)) ([cd17b86](https://github.com/jimmykurian/ci-parity/commit/cd17b86d05d516e60ed2a44dbbe7ccc78d9bea78))
* **runner:** read Makefiles with runner: make ([#11](https://github.com/jimmykurian/ci-parity/issues/11)) ([64b380b](https://github.com/jimmykurian/ci-parity/commit/64b380baacc89a8912bb7b4e7b23cef759511b6b))
* **runner:** read mise tasks with runner: mise ([#14](https://github.com/jimmykurian/ci-parity/issues/14)) ([d6c36de](https://github.com/jimmykurian/ci-parity/commit/d6c36dea39bef4768b97b67f5a1639ea31c61ee3))

## [0.2.0](https://github.com/jimmykurian/ci-parity/compare/v0.1.1...v0.2.0) (2026-10-28)


### Features

* **report:** add SARIF output ([#8](https://github.com/jimmykurian/ci-parity/issues/8)) ([129f39e](https://github.com/jimmykurian/ci-parity/commit/129f39e488e6a36c512bb0ace45d58f558377ce4))
* **rules:** look through package runners when suggesting tasks ([#9](https://github.com/jimmykurian/ci-parity/issues/9)) ([4a952ec](https://github.com/jimmykurian/ci-parity/commit/4a952ec2fba90484893aa8f1ee5969778851401d))


## [0.1.1](https://github.com/jimmykurian/ci-parity/compare/v0.1.0...v0.1.1) (2026-10-27)


### Bug Fixes

* **action:** write outputs and annotations when there are findings ([#5](https://github.com/jimmykurian/ci-parity/issues/5)) ([8697361](https://github.com/jimmykurian/ci-parity/commit/869736117deefd941e01081a019cef2eb9220c24))


### Documentation

* add the ci-parity logo and social preview ([#3](https://github.com/jimmykurian/ci-parity/issues/3)) ([cd31d29](https://github.com/jimmykurian/ci-parity/commit/cd31d2957ea0818f8a9736ec7d10e37ae1768a5d))

## 0.1.0 (2026-10-27)


### Features

* **action:** add the GitHub Action, releases and complete README ([b3dab72](https://github.com/jimmykurian/ci-parity/commit/b3dab72cb64a1cb02fb3a712396747a27a0e69c3))
* **baseline:** read, write and apply the inline-tool ratchet ([db0a183](https://github.com/jimmykurian/ci-parity/commit/db0a183aae8cac67d45135a080c0dfc926677625))
* **cli:** add subcommand dispatch and version command ([d5e9b58](https://github.com/jimmykurian/ci-parity/commit/d5e9b58e4ad842c4d579e1775898f4226d341bd4))
* **cli:** add the baseline subcommand and check --strict, --baseline and formats ([d58c51a](https://github.com/jimmykurian/ci-parity/commit/d58c51af186b505b55c64f5be0be9ecd887aab7b))
* **cli:** load the Taskfile for check ([f3442b0](https://github.com/jimmykurian/ci-parity/commit/f3442b0e8ee8dfda9085001f3fb8a97a2659237a))
* **cli:** wire check end to end in text format ([1342cde](https://github.com/jimmykurian/ci-parity/commit/1342cde038b11a08e14ee880a7bd5b06e0f160f0))
* **config:** load and validate .ci-parity.yml ([2be8ea2](https://github.com/jimmykurian/ci-parity/commit/2be8ea2b1784d3ed9872f0108dd0453b5cc4bf6a))
* **report:** add github and json formats and the text ratchet block ([9e2eac9](https://github.com/jimmykurian/ci-parity/commit/9e2eac95b05c306912a08a61cd95399b16efec4e))
* **report:** add text reporter ([6c268f6](https://github.com/jimmykurian/ci-parity/commit/6c268f6d362715ea1fdcd282dd3b4ea09d4968e7))
* **rules:** report P001 inline tools and P005 unsupported steps ([2647c35](https://github.com/jimmykurian/ci-parity/commit/2647c35427521e8c5f5aa9ba9e15270290e2bc0c))
* **rules:** report P002 unknown and P003 internal tasks with suggestions ([0ca22e7](https://github.com/jimmykurian/ci-parity/commit/0ca22e7a02f00e10ad1c05a06aae7c2f218a3aa4))
* **rules:** treat pnx as a built-in inline tool ([c932967](https://github.com/jimmykurian/ci-parity/commit/c93296701d49630687b17f9173c9053c8fd1c283))
* **runner:** add Runner interface and static Taskfile reader ([a0bd431](https://github.com/jimmykurian/ci-parity/commit/a0bd43105ff471305902ebe4422e68254d5186f1))
* **shell:** extract tool and invoker calls from run scripts ([1785c9e](https://github.com/jimmykurian/ci-parity/commit/1785c9e9659e027dc0898688d3734c34dc050201))
* **shell:** keep argument and action input positions ([1395a56](https://github.com/jimmykurian/ci-parity/commit/1395a56e5708be8c1a43767923f0afc2e42d4cb2))
* **workflow:** enumerate steps with source positions ([7e0c1a6](https://github.com/jimmykurian/ci-parity/commit/7e0c1a61247525f160f7c16a10b9fd062d5e3318))


### Bug Fixes

* **ci:** install actionlint with mise-action ([921bf72](https://github.com/jimmykurian/ci-parity/commit/921bf72116d26a64daa9413aa6f9686d4b8cea08))
* **ci:** pin actionlint to a version install-action supports ([8195bae](https://github.com/jimmykurian/ci-parity/commit/8195bae2aa27964665726a5b37b8138bfa91ca2c))
* **cli:** report a missing -C directory and pluralize baseline output ([21a341d](https://github.com/jimmykurian/ci-parity/commit/21a341d66b9dacadbc189094ab0859576d059f64))
* **fixtures:** check only listed formats and require every golden ([339eda3](https://github.com/jimmykurian/ci-parity/commit/339eda3addb5a7cb2be2ffdccbc1e06b7a5847a8))
* **release:** start Release Please at v0.1.0 ([174219f](https://github.com/jimmykurian/ci-parity/commit/174219f0dd21996feb045a6998a56d03f31dbc1b))
* **rules:** give P002 suggestions the task &lt;name&gt; form ([607b465](https://github.com/jimmykurian/ci-parity/commit/607b4650882eb330f478008c36a33255cd08cb36))
* **rules:** report parse errors at the parser's position ([3b1e5ca](https://github.com/jimmykurian/ci-parity/commit/3b1e5cabd289a2eeb6bdbdb066702233dff13a2f))
* **shell:** skip wrapper flag values and map positions through expressions ([65a5cf9](https://github.com/jimmykurian/ci-parity/commit/65a5cf9c7a286cd82f00e155194a912ca91c2bcb))
* **tooling:** mark the devcontainer workspace safe for git and lock the mise feature ([339162d](https://github.com/jimmykurian/ci-parity/commit/339162dd0a88f711b5945d264cdb332f7c64888f))
* **tooling:** skip the generated CHANGELOG in markdownlint and typos ([#2](https://github.com/jimmykurian/ci-parity/issues/2)) ([4c2580b](https://github.com/jimmykurian/ci-parity/commit/4c2580be0c311d2985e545d9ceee753ce4e07b0f))
* **workflow:** report exact lines for folded and multi-line plain values ([00e24ad](https://github.com/jimmykurian/ci-parity/commit/00e24ad6058447d729480752c048831f6625b92c))


### Documentation

* add a status table to the README ([32013f1](https://github.com/jimmykurian/ci-parity/commit/32013f16ecb42350ae35ae5fd7529d728e12ed7b))
* add ACCESSIBILITY.md with output and documentation rules ([6193b2a](https://github.com/jimmykurian/ci-parity/commit/6193b2ad30cac2b1b2d7a62b4a2885cb5c2182d6))
* add issue and pull request templates and community files ([caf26cf](https://github.com/jimmykurian/ci-parity/commit/caf26cfe80d16f404c7e8e83596f9870b0228b4c))
* add README and decisions log ([77529c6](https://github.com/jimmykurian/ci-parity/commit/77529c6f78a449ca0961da0f8d677cd2b8e732cb))
* add v0.1 spec, build plan and agent instructions ([8dbda98](https://github.com/jimmykurian/ci-parity/commit/8dbda98944e5b907c41d2a1c2bbd8ad6acd1ffb3))
* adopt a clean-architecture package layout ([1ef5cca](https://github.com/jimmykurian/ci-parity/commit/1ef5cca6353b4503bf00de43275e6a00b4473ec7))
* document the baseline and JSON schema ([a721173](https://github.com/jimmykurian/ci-parity/commit/a7211734d03100aaa77f69d0ea07ef7505712305))
* drop the CLAUDE.md rule from AGENTS.md ([38a9ad2](https://github.com/jimmykurian/ci-parity/commit/38a9ad20fdf25c883c4c7d6ed59c78c7ef6c3b1f))
* make AGENTS.md the only agent instruction file ([b35a4c3](https://github.com/jimmykurian/ci-parity/commit/b35a4c32c3f7de428e2d5c5a74419c3572b50f7e))
* specify invoker, include and suggestion rules ([562875c](https://github.com/jimmykurian/ci-parity/commit/562875c864cf886900281a2f7b57dd69ecdd7b6f))
* specify wrapper value flags and clarify the spec ([ca28490](https://github.com/jimmykurian/ci-parity/commit/ca284909bf9f66b4c3ec53861db39c3d4eeb7b45))


### Code Refactoring

* add app use cases and slim cmd to a composition root ([b4f35a2](https://github.com/jimmykurian/ci-parity/commit/b4f35a2f840b0b584a8c6c385a61b61fed9cdda8))
* **config:** keep YAML key names out of domain.Config ([aaf69cc](https://github.com/jimmykurian/ci-parity/commit/aaf69cc56ff6ded4cbdd3d6dbf0e12f55a687e5f))
* extract types and pure logic into internal/domain ([a48d388](https://github.com/jimmykurian/ci-parity/commit/a48d388343ec4f67901200c8f9303f62ef04b6b4))
* move parsers and I/O behind ports into internal/adapters ([ccab24a](https://github.com/jimmykurian/ci-parity/commit/ccab24ac9c9c7ecb3a0fe961a7828b63a17682e6))
