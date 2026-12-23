## @anolilab/commitlint-config [12.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@11.0.0...@anolilab/commitlint-config@12.0.0) (2026-12-23)

### ⚠ BREAKING CHANGES

* **commitlint-config:** commitizen 6 and cz-conventional-changelog require Node.js ^22.23.5, ^24.22.3 or
>=26.13.1.

Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com>

### Features

* **commitlint-config:** follow the Node.js range of commitizen 6 ([3b37179](https://github.com/anolilab/javascript-style-guide/commit/3b371798354cd53e77e69b94640f903235e82ae6))


### Dependencies

* **@anolilab/eslint-config:** upgraded to 32.0.0
* **@anolilab/prettier-config:** upgraded to 11.0.1
* **commitizen:** ^4.3.2 → ^6.1.0
* **@commitlint/config-conventional:** 21.2.4 → 21.3.0
* **@commitlint/core:** 21.2.4 → 21.3.0
* **cz-conventional-changelog:** ^3.3.0 → ^6.1.3

## @anolilab/commitlint-config [11.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@10.1.5...@anolilab/commitlint-config@11.0.0) (2026-10-21)

### ⚠ BREAKING CHANGES

* **oxlint-config:** run the JS-plugin and native rules eslint-config enables (#1245)

### Features

* **oxlint-config:** run the JS-plugin and native rules eslint-config enables ([#1245](https://github.com/anolilab/javascript-style-guide/issues/1245)) ([ca63d08](https://github.com/anolilab/javascript-style-guide/commit/ca63d084e0b1d8a569a045dd79ec48eb13ea6ee7))


### Dependencies

* **@anolilab/eslint-config:** upgraded to 31.0.0
* **@anolilab/prettier-config:** upgraded to 11.0.0
* **@commitlint/config-conventional:** 21.2.2 → 21.2.4
* **@commitlint/core:** 21.2.2 → 21.2.4

## @anolilab/commitlint-config [10.1.5](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@10.1.4...@anolilab/commitlint-config@10.1.5) (2026-10-06)


### Dependencies

* **@anolilab/eslint-config:** upgraded to 30.0.4

## @anolilab/commitlint-config [10.1.4](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@10.1.3...@anolilab/commitlint-config@10.1.4) (2026-10-06)

### Miscellaneous Chores

* **deps:** consolidate pending dependency updates ([#1169](https://github.com/anolilab/javascript-style-guide/issues/1169)) ([ef0ef8e](https://github.com/anolilab/javascript-style-guide/commit/ef0ef8e11717f6ac480d5d587ca0821e980a85fa))


### Dependencies

* **@anolilab/eslint-config:** upgraded to 30.0.3

## @anolilab/commitlint-config [10.1.3](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@10.1.2...@anolilab/commitlint-config@10.1.3) (2026-09-07)


### Dependencies

* **@anolilab/eslint-config:** upgraded to 30.0.2

## @anolilab/commitlint-config [10.1.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@10.1.1...@anolilab/commitlint-config@10.1.2) (2026-08-19)


### Dependencies

* **@anolilab/eslint-config:** upgraded to 30.0.1

## @anolilab/commitlint-config [10.1.1](https://github.com/anolilab/javascript-style-guide/compare/%40anolilab%2Fcommitlint-config%4010.1.0...%40anolilab%2Fcommitlint-config%4010.1.1) (2026-08-17)


### Dependencies

* **@anolilab/eslint-config:** upgraded to 30.0.0

## @anolilab/commitlint-config [10.1.0](https://github.com/anolilab/javascript-style-guide/compare/%40anolilab%2Fcommitlint-config%4010.0.2...%40anolilab%2Fcommitlint-config%4010.1.0) (2026-07-21)


### Dependencies

* **@anolilab/eslint-config:** upgraded to 28.1.0

## @anolilab/commitlint-config [10.0.2](https://github.com/anolilab/javascript-style-guide/compare/%40anolilab%2Fcommitlint-config%4010.0.1...%40anolilab%2Fcommitlint-config%4010.0.2) (2026-07-20)


### Dependencies

* **@anolilab/eslint-config:** upgraded to 28.0.2
* **@anolilab/prettier-config:** upgraded to 10.0.2

## @anolilab/commitlint-config [10.0.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@10.0.0...@anolilab/commitlint-config@10.0.1) (2026-05-04)


### Dependencies

* **@anolilab/eslint-config:** upgraded to 27.0.2
* **@anolilab/prettier-config:** upgraded to 10.0.1

## @anolilab/commitlint-config [10.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@9.5.0...@anolilab/commitlint-config@10.0.0) (2026-04-07)

### ⚠ BREAKING CHANGES

* Minimum Node.js version raised from 20.18 to 22.12.0
(current active LTS). Node 20 lacks Object.groupBy which is required by
eslint-flat-config-utils and lint-staged-config. Updated engines in all
packages and .nvmrc.

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>

### Features

* require Node.js >=22.12.0 ([7c491c6](https://github.com/anolilab/javascript-style-guide/commit/7c491c660ea3ec96262dd4d9a17cc3e280b91579))

### Bug Fixes

* **commitlint-config:** fix eslint errors in bin.ts ([8ed1304](https://github.com/anolilab/javascript-style-guide/commit/8ed1304c3197d3c3376300d8185dbe3825e57694))


### Dependencies

* **@anolilab/eslint-config:** upgraded to 27.0.0
* **@anolilab/prettier-config:** upgraded to 10.0.0

## @anolilab/commitlint-config [9.5.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@9.4.0...@anolilab/commitlint-config@9.5.0) (2026-04-01)


### Dependencies

* **@anolilab/eslint-config:** upgraded to 26.0.0

## @anolilab/commitlint-config [9.4.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@9.3.0...@anolilab/commitlint-config@9.4.0) (2026-03-28)


### Dependencies

* **@anolilab/eslint-config:** upgraded to 25.0.0

## @anolilab/commitlint-config [9.3.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@9.2.0...@anolilab/commitlint-config@9.3.0) (2026-03-28)


### Dependencies

* **@anolilab/eslint-config:** upgraded to 24.0.0

## @anolilab/commitlint-config [9.2.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@9.1.1...@anolilab/commitlint-config@9.2.0) (2026-03-27)

### Styles

* cs fixes on md files ([1262ea8](https://github.com/anolilab/javascript-style-guide/commit/1262ea848750c22d227f3591787356f048f02741))


### Dependencies

* **@anolilab/eslint-config:** upgraded to 23.0.0

## @anolilab/commitlint-config [9.1.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@9.1.0...@anolilab/commitlint-config@9.1.1) (2026-02-28)

### Bug Fixes

* **eslint-config:** disable css/no-invalid-at-rules for Tailwind CSS … ([#1000](https://github.com/anolilab/javascript-style-guide/pull/1000)) ([aa8b26b](https://github.com/anolilab/javascript-style-guide/commit/aa8b26b4cb711ad956a8d6360e2cc9f45d50565e))


### Dependencies

* **@anolilab/eslint-config:** upgraded to 22.0.2

## @anolilab/commitlint-config [9.1.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@9.0.0...@anolilab/commitlint-config@9.1.0) (2026-02-21)

### Miscellaneous Chores

* **commitlint-config:** add ESLint config and replace .prettierrc.cjs with ESM ([bba4cbd](https://github.com/anolilab/javascript-style-guide/commit/bba4cbd53a18153816b8d63b823b8ea909442429))


### Dependencies

* **@anolilab/eslint-config:** upgraded to 22.0.0
* **@anolilab/prettier-config:** upgraded to 9.1.1

## @anolilab/commitlint-config [9.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@8.1.0...@anolilab/commitlint-config@9.0.0) (2026-01-11)

### Bug Fixes

* Update package versions and configurations ([d4c690d](https://github.com/anolilab/javascript-style-guide/commit/d4c690d6132fb7c1734a299f64fbc1020190a300))

## @anolilab/commitlint-config [8.1.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@8.0.0...@anolilab/commitlint-config@8.1.0) (2026-01-05)

### Bug Fixes

* Update package versions and configurations ([6a83bb6](https://github.com/anolilab/javascript-style-guide/commit/6a83bb692298f0f037c4af6e5830865cb0a6d847))

## @anolilab/commitlint-config [8.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@7.0.0...@anolilab/commitlint-config@8.0.0) (2025-12-22)

### Bug Fixes

* Update package versions and configurations ([ad6cb2c](https://github.com/anolilab/javascript-style-guide/commit/ad6cb2c90ed4049ea8f136c583c0db1e477b20e7))

### Styles

* Update package configurations and dependencies ([98475c5](https://github.com/anolilab/javascript-style-guide/commit/98475c5e5e7bc5d832ef10d3d723f75340223347))

### Miscellaneous Chores

* Update configuration and scripts ([5d6a44f](https://github.com/anolilab/javascript-style-guide/commit/5d6a44f99568b5f67939dfc52047fa742fd2bf58))

## @anolilab/commitlint-config [7.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@6.0.7...@anolilab/commitlint-config@7.0.0) (2025-12-10)

### Miscellaneous Chores

* Remove deprecated packages and update repository URLs ([0a3d423](https://github.com/anolilab/javascript-style-guide/commit/0a3d42307102047ac98d6a0c0ce46c7dfe5a6446))

## @anolilab/commitlint-config [6.0.7](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@6.0.6...@anolilab/commitlint-config@6.0.7) (2025-11-16)

### Bug Fixes

* **deps:** update node engine compatibility and upgrade dependencies ([1a0d0e1](https://github.com/anolilab/javascript-style-guide/commit/1a0d0e16d48dd2fb67017cdf3f21988d6adf1cdc))

### Miscellaneous Chores

* **deps:** update dependency @commitlint/CLI to v20 ([#942](https://github.com/anolilab/javascript-style-guide/pull/942)) ([cfa0bbf](https://github.com/anolilab/javascript-style-guide/commit/cfa0bbfe45e6f0052c4b2ce8c6b5cd4ec3c1d4b4))

## @anolilab/commitlint-config [6.0.6](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@6.0.5...@anolilab/commitlint-config@6.0.6) (2025-10-14)

### Bug Fixes

* Update package versions and configurations ([55338c4](https://github.com/anolilab/javascript-style-guide/commit/55338c45d98042ea4616c4aa9b4fc6989889b1ac))

## @anolilab/commitlint-config [6.0.5](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@6.0.4...@anolilab/commitlint-config@6.0.5) (2025-10-02)

### Bug Fixes

* Update commitlint-config to use pnpm preset and add sideEffects flag ([b07ec8d](https://github.com/anolilab/javascript-style-guide/commit/b07ec8db738fde1e12944a9b0cc4e2363f1b4139))

## @anolilab/commitlint-config [6.0.4](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@6.0.3...@anolilab/commitlint-config@6.0.4) (2025-10-02)

### Bug Fixes

* Add Prettier configuration and ignore files for commitlint-config ([3ee035c](https://github.com/anolilab/javascript-style-guide/commit/3ee035c7ab0ab4900430634f303be475476486e5))

### Miscellaneous Chores

* **deps:** update package dependencies to latest versions ([028b723](https://github.com/anolilab/javascript-style-guide/commit/028b7237222bfddb4f4ce43a1247f5a3ed9f2c68))
* Update @visulima/packem to version 2.0.0-alpha.19 and add eslint-plugin-erasable-syntax-only@0.3.1\n\n- Updated all instances of @visulima/packem to the latest alpha version.\n- Added new dependency eslint-plugin-erasable-syntax-only for enhanced linting capabilities.\n- Updated devDependencies in various package.json files to ensure consistency across configurations. ([0d62091](https://github.com/anolilab/javascript-style-guide/commit/0d620916bbabb0d64266136978c0b038844e3bc7))

## @anolilab/commitlint-config [6.0.3](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@6.0.2...@anolilab/commitlint-config@6.0.3) (2025-09-05)

### Bug Fixes

* Update commitlint-config package.json and packem.config.ts ([f755ccc](https://github.com/anolilab/javascript-style-guide/commit/f755ccc6d397d2499dbbb28163702429639409c2))

### Miscellaneous Chores

* Update dependencies across packages ([db14c14](https://github.com/anolilab/javascript-style-guide/commit/db14c14d94b2e21e8c23791b9dc83c391b1a9a87))
* Update dependencies and versions across packages ([edf84af](https://github.com/anolilab/javascript-style-guide/commit/edf84af6f9ff9a290c4e3705f3466068777e9992))
* Update dependencies and versions across packages ([48812ea](https://github.com/anolilab/javascript-style-guide/commit/48812ea5c4de5833636b2ed3b7302a35120aba3a))

## @anolilab/commitlint-config [6.0.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@6.0.1...@anolilab/commitlint-config@6.0.2) (2025-07-11)

### Bug Fixes

* Update package versions in commitlint-config ([ffbf2c7](https://github.com/anolilab/javascript-style-guide/commit/ffbf2c7c56161bab28de69c499887c486d34c177))

### Miscellaneous Chores

* **deps:** enhance package.json exports and add validation rules ([abd7693](https://github.com/anolilab/javascript-style-guide/commit/abd76936ff0c22be7936c5cecfaa13658c435b6d))
* Updated dev deps ([e564609](https://github.com/anolilab/javascript-style-guide/commit/e564609d20d40f7db705f32fcb4060359aec9a08))

## @anolilab/commitlint-config [6.0.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@6.0.0...@anolilab/commitlint-config@6.0.1) (2025-05-31)

### Bug Fixes

* **deps:** update minor updates (minor) ([#896](https://github.com/anolilab/javascript-style-guide/pull/896)) ([d5132c8](https://github.com/anolilab/javascript-style-guide/commit/d5132c8e59df185331772917e8216c78a97e47be))

### Miscellaneous Chores

* Add new linting scripts and update dependencies ([655a866](https://github.com/anolilab/javascript-style-guide/commit/655a86641903f157e4d8a4dc69d0f44448fa7cc9))

## @anolilab/commitlint-config [6.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@5.0.3...@anolilab/commitlint-config@6.0.0) (2025-05-26)

### ⚠ BREAKING CHANGES

* **commitlint-config:** changed post-install script to a bin command call
Signed-off-by: prisis <d.bannert@anolilab.de>

### Features

* **commitlint-config:** removed post-install script, updated dependencies, allowed node 23 ([35f4f31](https://github.com/anolilab/javascript-style-guide/commit/35f4f318cab3df9d76dd91e96f175dc9764b3b02))

### Bug Fixes

* **commitlint-config:** removed @anolilab/package-json-utils ([c4df0ab](https://github.com/anolilab/javascript-style-guide/commit/c4df0ab17cd3682dbd5f02b494e50744fd7d7d06))
* **commitlint-config:** updated commitlint dependencies and dev dependencies ([7549010](https://github.com/anolilab/javascript-style-guide/commit/75490101685b03cf63bfdf6deac1bd7acf0b9405))

### Miscellaneous Chores

* **deps:** update commitlint monorepo to ^18.4.4 (patch) ([#812](https://github.com/anolilab/javascript-style-guide/pull/812)) ([c3a8140](https://github.com/anolilab/javascript-style-guide/commit/c3a8140da4a8b5b21453172c8a07bedc9c1f0b1f))
* Remove deprecated ESLint and Prettier configurations, update project structure and dependencies ([7b269ed](https://github.com/anolilab/javascript-style-guide/commit/7b269eda93e7dbede5fbdb536dec518dab2bc54b))
* Update commitlint-config dependencies to latest versions ([3ea318f](https://github.com/anolilab/javascript-style-guide/commit/3ea318ffa52ee17147213caba02944e9158fa3bd))
* Update node engine compatibility across multiple packages ([8755783](https://github.com/anolilab/javascript-style-guide/commit/8755783d4be3199bd602ede7d83628f83be3f358))
* Updated dev dependencies ([89cb5c7](https://github.com/anolilab/javascript-style-guide/commit/89cb5c72b14fc27041783804f1098c2ecfc3cc33))

### Continuous Integration

* Fixed build workflow ([622591f](https://github.com/anolilab/javascript-style-guide/commit/622591f129fea0d30129d45346e49795169accd2))

## @anolilab/commitlint-config [5.0.3](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@5.0.2...@anolilab/commitlint-config@5.0.3) (2023-12-22)


### Bug Fixes

* Dep update ([5f6245c](https://github.com/anolilab/javascript-style-guide/commit/5f6245c1dd9a66b487887bb801ef823b07f0f8f3))



### Dependencies

* **@anolilab/semantic-release-preset:** upgraded to 8.0.3

## @anolilab/commitlint-config [5.0.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@5.0.1...@anolilab/commitlint-config@5.0.2) (2023-11-02)


### Bug Fixes

* Allow node 21 ([e95c9f7](https://github.com/anolilab/javascript-style-guide/commit/e95c9f70fb7d1ffa7c27e3d07067606b9b91bf54))



### Dependencies

* **@anolilab/package-json-utils:** upgraded to 3.0.9
* **@anolilab/semantic-release-preset:** upgraded to 8.0.2

## @anolilab/commitlint-config [5.0.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@5.0.0...@anolilab/commitlint-config@5.0.1) (2023-10-31)


### Bug Fixes

* Update package deps ([8d87ed0](https://github.com/anolilab/javascript-style-guide/commit/8d87ed044dd78658045c99b61f91d0594da21009))


### Miscellaneous Chores

* **deps:** update devdependencies ([#777](https://github.com/anolilab/javascript-style-guide/issues/777)) ([ad38256](https://github.com/anolilab/javascript-style-guide/commit/ad3825605a878c3058d56291c70c2e989f30d628))
* **deps:** update peerdependencies (major) ([#788](https://github.com/anolilab/javascript-style-guide/issues/788)) ([127dbb3](https://github.com/anolilab/javascript-style-guide/commit/127dbb3cd9b99c62450edc0542150d954f98678d))



### Dependencies

* **@anolilab/package-json-utils:** upgraded to 3.0.8
* **@anolilab/semantic-release-preset:** upgraded to 8.0.1

## @anolilab/commitlint-config [5.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@4.0.4...@anolilab/commitlint-config@5.0.0) (2023-09-29)


### ⚠ BREAKING CHANGES

* Updated semantic-release to v22 and conventional-changelog-conventionalcommits to v7
Signed-off-by: prisis <d.bannert@anolilab.de>

### Features

* Updated semantic-release to v22 and conventional-changelog-conventionalcommits to v7 ([16bf1fc](https://github.com/anolilab/javascript-style-guide/commit/16bf1fc072e2f0646d41e389d6e8082a53e74596))



### Dependencies

* **@anolilab/semantic-release-preset:** upgraded to 8.0.0

## @anolilab/commitlint-config [4.0.4](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@4.0.3...@anolilab/commitlint-config@4.0.4) (2023-09-29)


### Bug Fixes

* Update dependencies to latest versions ([6cdc09b](https://github.com/anolilab/javascript-style-guide/commit/6cdc09b5b9319ee7cc327b025c235972aa6be04f))



### Dependencies

* **@anolilab/package-json-utils:** upgraded to 3.0.7
* **@anolilab/semantic-release-preset:** upgraded to 7.0.5

## @anolilab/commitlint-config [4.0.3](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@4.0.2...@anolilab/commitlint-config@4.0.3) (2023-09-27)


### Miscellaneous Chores

* **deps:** update devdependencies ([#766](https://github.com/anolilab/javascript-style-guide/issues/766)) ([ef64bea](https://github.com/anolilab/javascript-style-guide/commit/ef64bea2701995c85b9d1a0ad07ec4da6f7e4b25))



### Dependencies

* **@anolilab/semantic-release-preset:** upgraded to 7.0.4

## @anolilab/commitlint-config [4.0.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@4.0.1...@anolilab/commitlint-config@4.0.2) (2023-09-26)


### Bug Fixes

* Various project dependencies have been updated to their respective newer versions. This covers multiple packages such as ’@babel/CLI’, ’@babel/core’, ’@nrwl/js’, and ’eslint' among others within the package.json file. This upgrade is necessary to ensure the utilization of the most recent features, optimization, and security improvements of the updated packages, and it also helps to maintain overall project consistency. ([38535ab](https://github.com/anolilab/javascript-style-guide/commit/38535abf2557680e3f22e1ff74372764ca11c2f1))


### Styles

* Cs fixes ([e053d90](https://github.com/anolilab/javascript-style-guide/commit/e053d90a4ab7a6466699c17d5afec1a7adc2459d))



### Dependencies

* **@anolilab/package-json-utils:** upgraded to 3.0.6
* **@anolilab/semantic-release-preset:** upgraded to 7.0.3

## @anolilab/commitlint-config [4.0.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@4.0.0...@anolilab/commitlint-config@4.0.1) (2023-09-22)



### Dependencies

* **@anolilab/semantic-release-preset:** upgraded to 7.0.2

## @anolilab/commitlint-config [4.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@3.0.6...@anolilab/commitlint-config@4.0.0) (2023-09-21)


### ⚠ BREAKING CHANGES

* Update conventional-changelog-conventionalcommits to v7 (was reverted)
Signed-off-by: prisis <d.bannert@anolilab.de>

### Features

* Updated conventional-changelog-conventionalcommits to v7 ([3fd9b04](https://github.com/anolilab/javascript-style-guide/commit/3fd9b04d933ee8a017d1f309a64c42e1c3dc58eb))


### Miscellaneous Chores

* Update package versions and Node.js versions in actions ([ba1bd5f](https://github.com/anolilab/javascript-style-guide/commit/ba1bd5fbdb5a053b7b2929c189486399012d58bc))


### Continuous Integration

* Downgrade semantic-release to v21 and conventional-changelog-conventionalcommits to v6.1 ([30d8cd7](https://github.com/anolilab/javascript-style-guide/commit/30d8cd78dae211ed4566c7d23f5b85b696cbae13))



### Dependencies

* **@anolilab/semantic-release-preset:** upgraded to 7.0.0

## @anolilab/commitlint-config [3.0.6](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@3.0.5...@anolilab/commitlint-config@3.0.6) (2023-09-14)


### Bug Fixes

* Update dependencies ([72eabc7](https://github.com/anolilab/javascript-style-guide/commit/72eabc78c68be9778ac3e06ec4c2abb982da0636))


### Styles

* Cs fixes based on new rules ([b99c020](https://github.com/anolilab/javascript-style-guide/commit/b99c020b9f61f2517acd65b4d1a9f3d1f15812b1))


### Miscellaneous Chores

* **deps:** update dependency vitest to ^0.34.4 ([#755](https://github.com/anolilab/javascript-style-guide/issues/755)) ([3246b55](https://github.com/anolilab/javascript-style-guide/commit/3246b55702eae25cf8d95ac95bd5f9b1323b51ff))



### Dependencies

* **@anolilab/semantic-release-preset:** upgraded to 6.0.6

## @anolilab/commitlint-config [3.0.5](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@3.0.4...@anolilab/commitlint-config@3.0.5) (2023-08-30)


### Bug Fixes

* **deps:** update dependency conventional-changelog-conventionalcommits to v7 ([#749](https://github.com/anolilab/javascript-style-guide/issues/749)) ([ca57778](https://github.com/anolilab/javascript-style-guide/commit/ca5777809d0c1087dabb1ae191c7466c086b09e9)) (reverted)
* Fix for https://github.com/semantic-release/semantic-release/issues/2929 ([05c0392](https://github.com/anolilab/javascript-style-guide/commit/05c0392c4a564cbf556f6d5dfab46919002cad48))
* Updated dependencies to latest versions ([509bb76](https://github.com/anolilab/javascript-style-guide/commit/509bb763780a2fa85a275d8e91cc0525cc57e29f))


### Miscellaneous Chores

* **deps:** update dependency vitest to ^0.34.3 ([#739](https://github.com/anolilab/javascript-style-guide/issues/739)) ([67dd404](https://github.com/anolilab/javascript-style-guide/commit/67dd404766bceb0103f637208fc646ed40aefb16))



### Dependencies

* **@anolilab/package-json-utils:** upgraded to 3.0.5
* **@anolilab/semantic-release-preset:** upgraded to 6.0.5

## @anolilab/commitlint-config [3.0.4](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@3.0.3...@anolilab/commitlint-config@3.0.4) (2023-08-10)


### Bug Fixes

* Upgrade project dependencies to latest versions ([340ff87](https://github.com/anolilab/javascript-style-guide/commit/340ff87dfe01ca4c7a21536c26c6dd703afc62f7))



### Dependencies

* **@anolilab/package-json-utils:** upgraded to 3.0.4
* **@anolilab/semantic-release-preset:** upgraded to 6.0.4

## @anolilab/commitlint-config [3.0.3](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@3.0.2...@anolilab/commitlint-config@3.0.3) (2023-08-04)


### Bug Fixes

* Update package dependencies ([a8786f2](https://github.com/anolilab/javascript-style-guide/commit/a8786f219badb9ebd4af825d28be85d3d2eea89c))



### Dependencies

* **@anolilab/package-json-utils:** upgraded to 3.0.3
* **@anolilab/semantic-release-preset:** upgraded to 6.0.3

## @anolilab/commitlint-config [3.0.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@3.0.1...@anolilab/commitlint-config@3.0.2) (2023-07-26)


### Bug Fixes

* Included ’skip.js’ in package.json for several packages ([1c84b33](https://github.com/anolilab/javascript-style-guide/commit/1c84b33435abc75666214632eba4566f36c78e1a))



### Dependencies

* **@anolilab/package-json-utils:** upgraded to 3.0.2
* **@anolilab/semantic-release-preset:** upgraded to 6.0.2

## @anolilab/commitlint-config [3.0.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@3.0.0...@anolilab/commitlint-config@3.0.1) (2023-07-25)


### Bug Fixes

* Update commitlint dependencies to latest version ([f9874a5](https://github.com/anolilab/javascript-style-guide/commit/f9874a59b7bfc2a7f21235ef37fbf61bd5d862b3))


### Miscellaneous Chores

* **deps:** update devdependencies ([a1724b8](https://github.com/anolilab/javascript-style-guide/commit/a1724b836e1720de713d1d5771db5aca750f7f5f))

## @anolilab/commitlint-config [3.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@2.0.1...@anolilab/commitlint-config@3.0.0) (2023-07-18)


### ⚠ BREAKING CHANGES

* Fixing broken releases that semantic-release did create
Signed-off-by: prisis <d.bannert@anolilab.de>

### Bug Fixes

* Fixed broken releases ([d46de22](https://github.com/anolilab/javascript-style-guide/commit/d46de22a999cc09cc46f9a4d4e7682441705a861))
* Update node version ([9a22309](https://github.com/anolilab/javascript-style-guide/commit/9a22309775cd2219320eed903ac3e22f66ffbe94))


### Miscellaneous Chores

* "Update package versions in pnpm-lock.yaml" ([9c24c65](https://github.com/anolilab/javascript-style-guide/commit/9c24c6549de3f3df60fc4ca3cef3e8759da40a8e))



### Dependencies

* **@anolilab/package-json-utils:** upgraded to 3.0.1
* **@anolilab/semantic-release-preset:** upgraded to 6.0.1

## @anolilab/commitlint-config [2.0.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@2.0.0...@anolilab/commitlint-config@2.0.1) (2023-07-05)


### Bug Fixes

* Refactor async functions to use async/await and update tsconfig.json ([2a59d6e](https://github.com/anolilab/javascript-style-guide/commit/2a59d6e0d06a5a37c92b222961acbe9f17578f26))


### Dependencies

* **@anolilab/package-json-utils:** upgraded to 2.0.1
* **@anolilab/semantic-release-preset:** upgraded to 5.0.1

## @anolilab/commitlint-config [2.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@1.0.5...@anolilab/commitlint-config@2.0.0) (2023-07-03)


### ⚠ BREAKING CHANGES

* Because of broken release version this needs a version bump
Signed-off-by: prisis <d.bannert@anolilab.de>

### Features

* Bumping the version up, because of a broken release with semantic-releases ([a646624](https://github.com/anolilab/javascript-style-guide/commit/a646624aa3e831809aa6bacb961c6e2c777d15b1))
* Update dependencies version in pnpm-lock.yaml ([1f75f7b](https://github.com/anolilab/javascript-style-guide/commit/1f75f7bec8190da5ae6f2ba7e6ac249d802fabb4))



### Dependencies

* **@anolilab/package-json-utils:** upgraded to 2.0.0
* **@anolilab/semantic-release-preset:** upgraded to 5.0.0

## @anolilab/commitlint-config [1.0.4](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@1.0.3...@anolilab/commitlint-config@1.0.4) (2023-06-29)



### Dependencies

* **@anolilab/package-json-utils:** upgraded to 1.5.2

## @anolilab/commitlint-config [1.0.3](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@1.0.2...@anolilab/commitlint-config@1.0.3) (2023-06-28)


### Bug Fixes

* Updated lock, updated @anolilab/package-json-utils and removed baseUrl in the tsconfig that was in the wrong place ([cb08fb5](https://github.com/anolilab/javascript-style-guide/commit/cb08fb5f9fa15f0134327f89f1908199fddaa327))

## @anolilab/commitlint-config [1.0.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@1.0.1...@anolilab/commitlint-config@1.0.2) (2023-06-28)


### Bug Fixes

* Update package dependencies versions ([7aec41d](https://github.com/anolilab/javascript-style-guide/commit/7aec41d753081b2cca2f1bb1f7daf1615c6568cb))



### Dependencies

* **@anolilab/package-json-utils:** upgraded to 1.5.1

## @anolilab/commitlint-config [1.0.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/commitlint-config@1.0.0...@anolilab/commitlint-config@1.0.1) (2023-06-23)


### Bug Fixes

* Fixed wrong package inside postinstall, added info how to use cz ([b74d369](https://github.com/anolilab/javascript-style-guide/commit/b74d36993dd26f59caec74c6e17e6ce96e5f45b7))

## @anolilab/commitlint-config 1.0.0 (2023-06-23)


### Features

* Create commitlint-config package ([ef83403](https://github.com/anolilab/javascript-style-guide/commit/ef83403ccd4123f5a8fd6967b0c59261377e079c))
* Removed eslint-plugin-optimize-regex, using the unicorn rule for it ([3fea9de](https://github.com/anolilab/javascript-style-guide/commit/3fea9de9fc88713d40dffa66daa8b835210ae3ba))



### Dependencies

* **@anolilab/package-json-utils:** upgraded to 1.5.0
