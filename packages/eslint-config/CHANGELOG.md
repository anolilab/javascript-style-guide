## @anolilab/eslint-config [32.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@31.0.3...@anolilab/eslint-config@32.0.0) (2026-12-23)

### ⚠ BREAKING CHANGES

* **eslint-config:** eslint-plugin-unicorn 81 requires ESLint >=10.4.0 and adds rules that report new
problems in existing code.

Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com>

### Features

* **eslint-config:** update plugins and require ESLint 10.4 ([6590c13](https://github.com/anolilab/javascript-style-guide/commit/6590c13dbfcccb2991e1d280b9a5bc4c796798c1))

### Bug Fixes

* **eslint-config:** exclude Node.js 26.0 to 26.3 from the engine range ([bf26127](https://github.com/anolilab/javascript-style-guide/commit/bf26127917ef2f9200cd8c1b2b5e18c832df7ace))


### Dependencies

* **@anolilab/prettier-config:** upgraded to 11.0.1
* **@eslint-react/eslint-plugin:** 5.28.8 → 5.30.9
* **@eslint/markdown:** 8.0.3 → 9.1.0
* **@html-eslint/eslint-plugin:** 0.67.0 → 0.70.0
* **@html-eslint/parser:** 0.67.0 → 0.70.0
* **@stylistic/eslint-plugin:** 5.10.0 → 6.1.0
* **@tanstack/eslint-plugin-query:** 5.104.5 → 5.108.9
* **@tanstack/eslint-plugin-router:** 1.162.0 → 1.163.0
* **@unocss/eslint-plugin:** 66.11.0 → 66.14.0
* **eslint-config-prettier:** 10.1.8 → 10.2.0
* **eslint-import-resolver-typescript:** ^4.4.5 → ^4.4.6
* **eslint-plugin-antfu:** 3.2.3 → 3.3.2
* **eslint-plugin-astro:** 3.2.1 → 3.2.3
* **eslint-plugin-erasable-syntax-only:** 0.7.2 → 0.7.3
* **eslint-plugin-import-x:** 4.17.1 → 4.20.4
* **eslint-plugin-jsdoc:** 65.3.16 → 65.9.1
* **eslint-plugin-n:** 18.5.0 → 18.6.0
* **eslint-plugin-oxlint:** 1.89.0 → 1.98.0
* **eslint-plugin-perfectionist:** 5.13.0 → 5.14.0
* **eslint-plugin-react-perf:** ^3.3.3 → ^3.4.0
* **eslint-plugin-react-refresh:** 0.5.7 → 0.5.8
* **eslint-plugin-react-you-might-not-need-an-effect:** 1.0.2 → 1.4.0
* **eslint-plugin-regexp:** 3.3.1 → 3.3.3
* **eslint-plugin-security:** 4.2.0 → 4.2.1
* **eslint-plugin-sonarjs:** 4.2.2 → 4.2.3
* **eslint-plugin-storybook:** 10.6.3 → 11.0.7
* **eslint-plugin-testing-library:** 7.16.2 → 7.16.3
* **eslint-plugin-toml:** 1.5.0 → 1.5.1
* **eslint-plugin-unicorn:** 72.0.0 → 81.0.2
* **eslint-plugin-yml:** 3.9.0 → 3.10.1
* **eslint-plugin-zod:** 5.2.0 → 5.6.2
* **jsonc-eslint-parser:** 3.3.0 → 3.3.2
* **typescript-eslint:** 8.72.0 → 8.76.0
* **globals:** 17.13.0 → 17.15.0
* **@visulima/fs:** 7.0.0 → 7.0.3
* **@visulima/package:** ^6.0.0 → ^6.0.3
* **tailwind-csstree:** 0.4.2 → 0.4.4
* **@visulima/tsconfig:** ^3.2.38 → ^4.0.2
* **@typescript-eslint/parser:** 8.72.0 → 8.76.0
* **@typescript-eslint/types:** 8.72.0 → 8.76.0
* **semver:** 7.8.5 → 7.8.6

## @anolilab/eslint-config [31.0.3](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@31.0.2...@anolilab/eslint-config@31.0.3) (2026-11-04)


### Dependencies

* **@eslint-react/eslint-plugin:** 5.28.2 → 5.28.8
* **@vitest/eslint-plugin:** 1.6.27 → 1.6.28
* **tailwind-csstree:** 0.4.1 → 0.4.2

## @anolilab/eslint-config [31.0.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@31.0.1...@anolilab/eslint-config@31.0.2) (2026-11-03)

### Bug Fixes

* **eslint-config:** turn off jsdoc/text-escaping and jsdoc/check-indentation ([#1256](https://github.com/anolilab/javascript-style-guide/issues/1256)) ([0c6c1e5](https://github.com/anolilab/javascript-style-guide/commit/0c6c1e56c31e4f16e7a05044f0f96a7d5d24a63b))

## @anolilab/eslint-config [31.0.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@31.0.0...@anolilab/eslint-config@31.0.1) (2026-11-03)

### Bug Fixes

* **oxlint-config:** align the preset with eslint-config rules ([#1250](https://github.com/anolilab/javascript-style-guide/issues/1250)) ([e4cdb57](https://github.com/anolilab/javascript-style-guide/commit/e4cdb57d0cd09f9c616faed956fd5d8cc629b811))


### Dependencies

* **eslint-plugin-jsdoc:** 65.3.15 → 65.3.16
* **eslint-plugin-storybook:** 10.6.2 → 10.6.3

## @anolilab/eslint-config [31.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@30.0.7...@anolilab/eslint-config@31.0.0) (2026-10-21)

### ⚠ BREAKING CHANGES

* **oxlint-config:** run the JS-plugin and native rules eslint-config enables (#1245)

### Features

* **oxlint-config:** run the JS-plugin and native rules eslint-config enables ([#1245](https://github.com/anolilab/javascript-style-guide/issues/1245)) ([ca63d08](https://github.com/anolilab/javascript-style-guide/commit/ca63d084e0b1d8a569a045dd79ec48eb13ea6ee7))


### Dependencies

* **@anolilab/prettier-config:** upgraded to 11.0.0
* **@eslint-react/eslint-plugin:** 5.26.5 → 5.28.2
* **@eslint/css:** 2.0.0 → 2.0.1
* **@html-eslint/eslint-plugin:** 0.66.1 → 0.67.0
* **@html-eslint/parser:** 0.66.1 → 0.67.0
* **@tanstack/eslint-plugin-query:** 5.104.2 → 5.104.5
* **eslint-config-flat-gitignore:** 2.3.0 → 2.4.0
* **eslint-plugin-astro:** 3.1.0 → 3.2.1
* **eslint-plugin-erasable-syntax-only:** 0.4.2 → 0.7.2
* **eslint-plugin-es-x:** 10.0.1 → 10.1.0
* **eslint-plugin-html:** 8.1.4 → 8.2.1
* **eslint-plugin-jsdoc:** 63.3.3 → 65.3.15
* **eslint-plugin-n:** 18.2.2 → 18.5.0
* **eslint-plugin-oxlint:** 1.77.0 → 1.89.0
* **eslint-plugin-perfectionist:** 5.10.1 → 5.13.0
* **eslint-plugin-pnpm:** 1.7.0 → 1.9.1
* **eslint-plugin-regexp:** 3.1.1 → 3.3.1
* **eslint-plugin-security:** 4.0.1 → 4.2.0
* **eslint-plugin-storybook:** 10.5.10 → 10.6.2
* **eslint-plugin-tailwindcss:** 4.2.0 → 4.4.0
* **eslint-plugin-yml:** 3.8.1 → 3.9.0
* **eslint-plugin-zod:** 4.9.1 → 5.2.0
* **typescript-eslint:** 8.71.2 → 8.72.0
* **@visulima/fs:** 5.0.11 → 7.0.0
* **@visulima/package:** ^5.0.42 → ^6.0.0
* **@visulima/tsconfig:** ^3.2.36 → ^3.2.38
* **@typescript-eslint/parser:** 8.66.0 → 8.72.0
* **@typescript-eslint/types:** 8.66.0 → 8.72.0

## @anolilab/eslint-config [30.0.7](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@30.0.6...@anolilab/eslint-config@30.0.7) (2026-10-16)


### Dependencies

* **@eslint-react/eslint-plugin:** 5.24.10 → 5.26.5
* **@tanstack/eslint-plugin-query:** 5.104.1 → 5.104.2
* **@unocss/eslint-plugin:** 66.10.0 → 66.11.0
* **typescript-eslint:** 8.71.1 → 8.71.2

## @anolilab/eslint-config [30.0.6](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@30.0.5...@anolilab/eslint-config@30.0.6) (2026-10-13)


### Dependencies

* **typescript-eslint:** 8.71.0 → 8.71.1

## @anolilab/eslint-config [30.0.5](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@30.0.4...@anolilab/eslint-config@30.0.5) (2026-10-12)

### Bug Fixes

* **deps:** update eslint ([d76127d](https://github.com/anolilab/javascript-style-guide/commit/d76127d59404dc7efec302b4182a5273248e88fd))

### Miscellaneous Chores

* **deps:** combine open Renovate updates into renovate/combined ([1e81558](https://github.com/anolilab/javascript-style-guide/commit/1e81558011d11c15132f47dd159991b6373ac56b))


### Dependencies

* **@eslint-react/eslint-plugin:** 5.23.5 → 5.24.10
* **eslint-plugin-es-x:** 10.0.0 → 10.0.1
* **eslint-plugin-jsonc:** 3.4.1 → 3.4.2
* **eslint-plugin-perfectionist:** 5.10.0 → 5.10.1
* **eslint-plugin-react-refresh:** 0.5.3 → 0.5.7
* **eslint-plugin-react-you-might-not-need-an-effect:** 1.0.1 → 1.0.2
* **eslint-plugin-sonarjs:** 4.2.0 → 4.2.2
* **eslint-plugin-storybook:** 10.5.3 → 10.5.10
* **eslint-plugin-tsdoc:** 0.5.2 → 0.5.4
* **eslint-plugin-zod:** 4.9.0 → 4.9.1
* **@visulima/fs:** 5.0.5 → 5.0.11
* **@visulima/package:** ^5.0.5 → ^5.0.42
* **@visulima/tsconfig:** ^3.2.0 → ^3.2.36

## @anolilab/eslint-config [30.0.4](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@30.0.3...@anolilab/eslint-config@30.0.4) (2026-10-06)

## @anolilab/eslint-config [30.0.3](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@30.0.2...@anolilab/eslint-config@30.0.3) (2026-10-06)

### Miscellaneous Chores

* **deps:** consolidate pending dependency updates ([#1169](https://github.com/anolilab/javascript-style-guide/issues/1169)) ([ef0ef8e](https://github.com/anolilab/javascript-style-guide/commit/ef0ef8e11717f6ac480d5d587ca0821e980a85fa))

## @anolilab/eslint-config [30.0.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@30.0.1...@anolilab/eslint-config@30.0.2) (2026-09-07)

## @anolilab/eslint-config [30.0.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@30.0.0...@anolilab/eslint-config@30.0.1) (2026-08-19)

## @anolilab/eslint-config [30.0.0](https://github.com/anolilab/javascript-style-guide/compare/%40anolilab%2Feslint-config%4029.0.1...%40anolilab%2Feslint-config%4030.0.0) (2026-08-17)

## @anolilab/eslint-config [29.0.1](https://github.com/anolilab/javascript-style-guide/compare/%40anolilab%2Feslint-config%4029.0.0...%40anolilab%2Feslint-config%4029.0.1) (2026-08-17)

## @anolilab/eslint-config [29.0.0](https://github.com/anolilab/javascript-style-guide/compare/%40anolilab%2Feslint-config%4028.1.5...%40anolilab%2Feslint-config%4029.0.0) (2026-08-17)

## @anolilab/eslint-config [28.1.5](https://github.com/anolilab/javascript-style-guide/compare/%40anolilab%2Feslint-config%4028.1.4...%40anolilab%2Feslint-config%4028.1.5) (2026-08-11)

## @anolilab/eslint-config [28.1.4](https://github.com/anolilab/javascript-style-guide/compare/%40anolilab%2Feslint-config%4028.1.3...%40anolilab%2Feslint-config%4028.1.4) (2026-08-11)

## @anolilab/eslint-config [28.1.3](https://github.com/anolilab/javascript-style-guide/compare/%40anolilab%2Feslint-config%4028.1.2...%40anolilab%2Feslint-config%4028.1.3) (2026-08-10)


### Dependencies

* **@anolilab/prettier-config:** upgraded to 10.0.3

## @anolilab/eslint-config [28.1.2](https://github.com/anolilab/javascript-style-guide/compare/%40anolilab%2Feslint-config%4028.1.1...%40anolilab%2Feslint-config%4028.1.2) (2026-07-23)

## @anolilab/eslint-config [28.1.1](https://github.com/anolilab/javascript-style-guide/compare/%40anolilab%2Feslint-config%4028.1.0...%40anolilab%2Feslint-config%4028.1.1) (2026-07-23)

## @anolilab/eslint-config [28.1.0](https://github.com/anolilab/javascript-style-guide/compare/%40anolilab%2Feslint-config%4028.0.2...%40anolilab%2Feslint-config%4028.1.0) (2026-07-21)

## @anolilab/eslint-config [28.0.2](https://github.com/anolilab/javascript-style-guide/compare/%40anolilab%2Feslint-config%4028.0.1...%40anolilab%2Feslint-config%4028.0.2) (2026-07-20)


### Dependencies

* **@anolilab/prettier-config:** upgraded to 10.0.2

## @anolilab/eslint-config [28.0.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@28.0.0...@anolilab/eslint-config@28.0.1) (2026-07-03)

## @anolilab/eslint-config [28.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@27.0.10...@anolilab/eslint-config@28.0.0) (2026-06-20)

### ⚠ BREAKING CHANGES

* **deps:** updated dependencies to major versions

### Bug Fixes

* **deps:** update eslint ([9a62669](https://github.com/anolilab/javascript-style-guide/commit/9a62669619b41c96b9adac7f9418ca95fa17d865))
* **deps:** update eslint ([0500a32](https://github.com/anolilab/javascript-style-guide/commit/0500a32e98b5c5eb591d4b7320ff3a558f83dc69))

### Styles

* **deps:** update eslint to v1 ([4a0f84a](https://github.com/anolilab/javascript-style-guide/commit/4a0f84a126aeb7f0e4e96512edeec93e8bd20ff3))

## @anolilab/eslint-config [27.0.10](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@27.0.9...@anolilab/eslint-config@27.0.10) (2026-06-11)

## @anolilab/eslint-config [27.0.9](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@27.0.8...@anolilab/eslint-config@27.0.9) (2026-06-11)

## @anolilab/eslint-config [27.0.8](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@27.0.7...@anolilab/eslint-config@27.0.8) (2026-06-11)

## @anolilab/eslint-config [27.0.7](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@27.0.6...@anolilab/eslint-config@27.0.7) (2026-06-11)

## @anolilab/eslint-config [27.0.6](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@27.0.5...@anolilab/eslint-config@27.0.6) (2026-06-11)

## @anolilab/eslint-config [27.0.5](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@27.0.4...@anolilab/eslint-config@27.0.5) (2026-06-11)

## @anolilab/eslint-config [27.0.4](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@27.0.3...@anolilab/eslint-config@27.0.4) (2026-06-11)

## @anolilab/eslint-config [27.0.3](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@27.0.2...@anolilab/eslint-config@27.0.3) (2026-06-11)

### Miscellaneous Chores

* **security:** apply audit overrides ([c0fe05e](https://github.com/anolilab/javascript-style-guide/commit/c0fe05eb09877de49c3b05a367f7e1846eb01632))

## @anolilab/eslint-config [27.0.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@27.0.1...@anolilab/eslint-config@27.0.2) (2026-05-04)

### Bug Fixes

* **eslint-config:** align react-x rules with [@eslint-react](https://github.com/eslint-react) v5 ([9fa44d4](https://github.com/anolilab/javascript-style-guide/commit/9fa44d41b4f3a7260b90bf8e4fa69f66b80a5600))
* **eslint-config:** disable JSX stylistic rules in eslint-plugin-react ([cd71eba](https://github.com/anolilab/javascript-style-guide/commit/cd71eba5930eabf55af46a0e8294caf68a518206))


### Dependencies

* **@anolilab/prettier-config:** upgraded to 10.0.1

## @anolilab/eslint-config [27.0.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@27.0.0...@anolilab/eslint-config@27.0.1) (2026-04-08)

### Bug Fixes

* **eslint-config:** disable opinionated e18e rules by default ([0149aff](https://github.com/anolilab/javascript-style-guide/commit/0149affc0442c6bb803ed2f92bbc89c823dd3844))

## @anolilab/eslint-config [27.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@26.0.0...@anolilab/eslint-config@27.0.0) (2026-04-07)

### ⚠ BREAKING CHANGES

* Minimum Node.js version raised from 20.18 to 22.12.0
(current active LTS). Node 20 lacks Object.groupBy which is required by
eslint-flat-config-utils and lint-staged-config. Updated engines in all
packages and .nvmrc.

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>

### Features

* require Node.js >=22.12.0 ([7c491c6](https://github.com/anolilab/javascript-style-guide/commit/7c491c660ea3ec96262dd4d9a17cc3e280b91579))

### Bug Fixes

* **eslint-config:** migrate to @eslint-react/eslint-plugin v4 and add v5 compat ([a5f3b42](https://github.com/anolilab/javascript-style-guide/commit/a5f3b427f6d1aaad7fd71dad1466d72c2ce48eb3))
* **eslint-config:** resolve type-aware parsing and conflicting for-loop rules ([86f0dfd](https://github.com/anolilab/javascript-style-guide/commit/86f0dfd8a98831483f3641e92edfe143f716a1fa))


### Dependencies

* **@anolilab/prettier-config:** upgraded to 10.0.0

## @anolilab/eslint-config [26.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@25.0.0...@anolilab/eslint-config@26.0.0) (2026-04-01)

## @anolilab/eslint-config [25.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@24.0.0...@anolilab/eslint-config@25.0.0) (2026-03-28)

## @anolilab/eslint-config [24.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@23.0.0...@anolilab/eslint-config@24.0.0) (2026-03-28)

## @anolilab/eslint-config [23.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@22.0.2...@anolilab/eslint-config@23.0.0) (2026-03-27)

### Bug Fixes

* **deps:** update dependencies, fix breaking changes, add oxlint in… ([#1011](https://github.com/anolilab/javascript-style-guide/issues/1011)) ([1967d7d](https://github.com/anolilab/javascript-style-guide/commit/1967d7d7dcea2349edfcbc1760ef7d5046d84848))

### Styles

* cs fixes on md files ([1262ea8](https://github.com/anolilab/javascript-style-guide/commit/1262ea848750c22d227f3591787356f048f02741))

## @anolilab/eslint-config [22.0.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@22.0.1...@anolilab/eslint-config@22.0.2) (2026-02-28)

### Bug Fixes

* **eslint-config:** disable css/no-invalid-at-rules for Tailwind CSS … ([#1000](https://github.com/anolilab/javascript-style-guide/issues/1000)) ([aa8b26b](https://github.com/anolilab/javascript-style-guide/commit/aa8b26b4cb711ad956a8d6360e2cc9f45d50565e))
* **eslint-config:** disable react-refresh/only-export-components for TanStack and unicorn/no-null for JSX/TSX ([2d719a1](https://github.com/anolilab/javascript-style-guide/commit/2d719a15e760dd2033c71784d84df23808471fdd))

## @anolilab/eslint-config [22.0.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@22.0.0...@anolilab/eslint-config@22.0.1) (2026-02-25)

### Bug Fixes

* fixed wrong files path ([3883288](https://github.com/anolilab/javascript-style-guide/commit/3883288b1cc556fe9ec768d8d42da7bcb5ceefb6))

## @anolilab/eslint-config [22.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@21.0.0...@anolilab/eslint-config@22.0.0) (2026-02-21)

### Features

* **eslint-config:** extend markdown config and fix react/no-implicit-key rule placement ([a0261f6](https://github.com/anolilab/javascript-style-guide/commit/a0261f63674523f8475cba1d15925a772e0e1064))

### Bug Fixes

* **eslint-config:** require quoted scalars in yaml files ([af0f247](https://github.com/anolilab/javascript-style-guide/commit/af0f247438d003963c9dca1126df21781f252546))
* resolve pre-commit hook failures and lint errors across packages ([a4707c3](https://github.com/anolilab/javascript-style-guide/commit/a4707c38941c7adb55a7a606f9689caa9c8f7962))

### Miscellaneous Chores

* **eslint-config:** add ESLint config, migrate to ESM prettier, update fixtures ([b57d64a](https://github.com/anolilab/javascript-style-guide/commit/b57d64a5080356878ff6bb524d0bc0648d74858c))
* **eslint-config:** simplify .prettierignore and update fixture outputs ([7f376ae](https://github.com/anolilab/javascript-style-guide/commit/7f376aef4137ea2511e9033826491495b5e80b2c))
* fix storybook security vulnerability by pinning to 9.1.19 ([ba99baa](https://github.com/anolilab/javascript-style-guide/commit/ba99baa5c193e617243ccf29f9643f116eff5a29))
* update dependencies, pnpm version, and CI workflow ([0515997](https://github.com/anolilab/javascript-style-guide/commit/05159977a4c56860b2500b8a54b2fe9b6bb4b0d6))


### Dependencies

* **@anolilab/prettier-config:** upgraded to 9.1.1

## @anolilab/eslint-config [21.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@20.0.0...@anolilab/eslint-config@21.0.0) (2026-01-29)

### Features

* **eslint-config:** add support for react-unhookify plugin and update configurations ([d8b3b1a](https://github.com/anolilab/javascript-style-guide/commit/d8b3b1ac400a6927756a78b75dc50f03e88e828e))

### Bug Fixes

* **eslint-config:** fix react naming convention rule and typescript plugin files restriction ([0956f3d](https://github.com/anolilab/javascript-style-guide/commit/0956f3d4e57687972c69a7176809cd3767e2dae8))

### Code Refactoring

* improve code formatting and consistency in JavaScript and JSX files ([8b47d89](https://github.com/anolilab/javascript-style-guide/commit/8b47d8985070ef71677174615d9694c39e952c13))

## @anolilab/eslint-config [20.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@19.0.0...@anolilab/eslint-config@20.0.0) (2026-01-11)

### Bug Fixes

* update eslint-config to use ES module and add e18e specific rules ([e0b1a3d](https://github.com/anolilab/javascript-style-guide/commit/e0b1a3d630fb6d78149f6363654c0517edcbcb8f))

### Miscellaneous Chores

* update eslint-config to include e18e plugin and adjust dependencies ([180fa82](https://github.com/anolilab/javascript-style-guide/commit/180fa825b39c36503589bc77561b98b769f7addd))

## @anolilab/eslint-config [19.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@18.0.0...@anolilab/eslint-config@19.0.0) (2026-01-05)

### Bug Fixes

* update package versions and configurations ([6a83bb6](https://github.com/anolilab/javascript-style-guide/commit/6a83bb692298f0f037c4af6e5830865cb0a6d847))

## @anolilab/eslint-config [18.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@17.2.0...@anolilab/eslint-config@18.0.0) (2025-12-22)

### Bug Fixes

* **pnpm:** add ignore for @types/vscode in json-enforce-catalog ([4240bbd](https://github.com/anolilab/javascript-style-guide/commit/4240bbdb9ae14293948a4051e638b0fd7eeb22e7))
* update package versions and configurations ([ad6cb2c](https://github.com/anolilab/javascript-style-guide/commit/ad6cb2c90ed4049ea8f136c583c0db1e477b20e7))

### Styles

* update package configurations and dependencies ([98475c5](https://github.com/anolilab/javascript-style-guide/commit/98475c5e5e7bc5d832ef10d3d723f75340223347))

## @anolilab/eslint-config [17.2.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@17.1.0...@anolilab/eslint-config@17.2.0) (2025-12-15)

### Features

* enhance pnpm configuration options in ESLint setup ([bfb96bb](https://github.com/anolilab/javascript-style-guide/commit/bfb96bb88e61696c96b8f3376c89efcb0dcb2212))

### Code Refactoring

* simplify OptionsConfig interface for React support ([1b41b62](https://github.com/anolilab/javascript-style-guide/commit/1b41b62a364fb4dcb579dbf5ee7e2abf22527224))

## @anolilab/eslint-config [17.1.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@17.0.2...@anolilab/eslint-config@17.1.0) (2025-12-15)

### Features

* enhance React support in ESLint configuration ([2b02625](https://github.com/anolilab/javascript-style-guide/commit/2b0262556513822ac2c7ac0ad9fd10235df2a484))

### Bug Fixes

* update dependencies in pnpm-lock and pnpm-workspace files ([e6bba9a](https://github.com/anolilab/javascript-style-guide/commit/e6bba9ae9de9e4173470a95a875b1e0d89a36388))

## @anolilab/eslint-config [17.0.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@17.0.1...@anolilab/eslint-config@17.0.2) (2025-12-11)

### Bug Fixes

* enhance pnpm support in ESLint configuration ([fba4049](https://github.com/anolilab/javascript-style-guide/commit/fba404919a8516e3abfb79c86d3d118ac039eedf))

## @anolilab/eslint-config [17.0.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@17.0.0...@anolilab/eslint-config@17.0.1) (2025-12-11)

### Bug Fixes

* update sonarjs rules in ESLint configuration ([54f0b7a](https://github.com/anolilab/javascript-style-guide/commit/54f0b7ac7b11b3e5b3dc094e0e7cf56bbb19c785))

### Miscellaneous Chores

* update configuration and scripts ([5d6a44f](https://github.com/anolilab/javascript-style-guide/commit/5d6a44f99568b5f67939dfc52047fa742fd2bf58))

## @anolilab/eslint-config [17.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.4.4...@anolilab/eslint-config@17.0.0) (2025-12-10)

### Features

* update dependencies and enhance eslint-config ([3f4d002](https://github.com/anolilab/javascript-style-guide/commit/3f4d002474a2100ee3bb81201e1906a897a43805))

### Bug Fixes

* add @visulima/fs dependency and enhance eslint-config ([d151179](https://github.com/anolilab/javascript-style-guide/commit/d1511795cf1a966f487242fdf681b3f9175fb458))

### Miscellaneous Chores

* remove deprecated packages and update repository URLs ([0a3d423](https://github.com/anolilab/javascript-style-guide/commit/0a3d42307102047ac98d6a0c0ce46c7dfe5a6446))

## @anolilab/eslint-config [16.4.4](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.4.3...@anolilab/eslint-config@16.4.4) (2025-11-19)

### Bug Fixes

* **eslint:** integrate unused-imports plugin and disable no-unused-vars rules ([1969831](https://github.com/anolilab/javascript-style-guide/commit/196983121a0dce1950bd016b879c556c0d0b6bb8))

## @anolilab/eslint-config [16.4.3](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.4.2...@anolilab/eslint-config@16.4.3) (2025-11-16)

### Bug Fixes

* **deps:** update eslint (minor) ([#959](https://github.com/anolilab/javascript-style-guide/issues/959)) ([a3df8b5](https://github.com/anolilab/javascript-style-guide/commit/a3df8b5b0cad5d4b46fb2fe80157fa589685d108))
* **deps:** update node engine compatibility and upgrade dependencies ([1a0d0e1](https://github.com/anolilab/javascript-style-guide/commit/1a0d0e16d48dd2fb67017cdf3f21988d6adf1cdc))
* **deps:** update package versions and configurations ([c0a4bbf](https://github.com/anolilab/javascript-style-guide/commit/c0a4bbf2809fce97461ff663e351c56e8037dc20))
* **deps:** update package versions and configurations ([e5b9cb5](https://github.com/anolilab/javascript-style-guide/commit/e5b9cb5195c4a9a4a481e9eb967fc5a0f92e1add))
* **eslint:** disable unicorn/no-nested-ternary rule due to sonarjs conflict ([ebb5ed3](https://github.com/anolilab/javascript-style-guide/commit/ebb5ed3d42c551e7037d1175b9fcc739239dbd81))
* **eslint:** resolve globals path for Vitest by using the correct directory ([a30ce47](https://github.com/anolilab/javascript-style-guide/commit/a30ce476d3ccdddf098db1489e39a8eff836d039))

## @anolilab/eslint-config [16.4.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.4.1...@anolilab/eslint-config@16.4.2) (2025-10-15)

### Bug Fixes

* add unicorn/import-style rule to ESLint configuration ([da45755](https://github.com/anolilab/javascript-style-guide/commit/da457555e11573a7ba611ad09872e5eadbd8d2c4))

## @anolilab/eslint-config [16.4.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.4.0...@anolilab/eslint-config@16.4.1) (2025-10-15)

### Bug Fixes

* removed TERM_PROGRAM check for vscode ([1070d11](https://github.com/anolilab/javascript-style-guide/commit/1070d119c332b63c7536e027e24f96fea669e737))

## @anolilab/eslint-config [16.4.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.3.3...@anolilab/eslint-config@16.4.0) (2025-10-14)

### Features

* enhance ESLint configuration with new rules and ignores ([3e1cb7b](https://github.com/anolilab/javascript-style-guide/commit/3e1cb7be01cf3377243cdebf6241bc25acc86754))

### Miscellaneous Chores

* update ESLint configuration and dependencies ([52058a1](https://github.com/anolilab/javascript-style-guide/commit/52058a1f290734801dfd7d98743db2d351687541))

### Code Refactoring

* improve ESLint and Prettier configurations ([db30fca](https://github.com/anolilab/javascript-style-guide/commit/db30fcafac696fe1b103293dc6f4a6dd0d72f51a))

## @anolilab/eslint-config [16.3.3](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.3.2...@anolilab/eslint-config@16.3.3) (2025-10-02)

### Bug Fixes

* fixed pnpm catalog resolving, update dependencies and ESLint configuration ([12bc209](https://github.com/anolilab/javascript-style-guide/commit/12bc2099213538574c9f6c4f99aaf424d1b6d269))

## @anolilab/eslint-config [16.3.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.3.1...@anolilab/eslint-config@16.3.2) (2025-10-02)

### Bug Fixes

* update eslint-config to use pnpm preset ([60c7d0d](https://github.com/anolilab/javascript-style-guide/commit/60c7d0da251c548f35155465355582ea0a96d281))

## @anolilab/eslint-config [16.3.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.3.0...@anolilab/eslint-config@16.3.1) (2025-10-02)

### Bug Fixes

* enhance ESLint and Prettier configurations for improved code quality ([37848ce](https://github.com/anolilab/javascript-style-guide/commit/37848ceef972b9dc0cff0dc85e577c855eed3a75))
* update eslint-plugin-playwright version for compatibility ([ad4c15b](https://github.com/anolilab/javascript-style-guide/commit/ad4c15bc8784dba33b6f9f98936e31c5942c6023))

## @anolilab/eslint-config [16.3.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.2.26...@anolilab/eslint-config@16.3.0) (2025-09-11)

### Features

* enhance ESLint configuration with new plugins and updates ([a8cac9b](https://github.com/anolilab/javascript-style-guide/commit/a8cac9b2e210bd9137d769e34dc9c189dcb58cea))

### Bug Fixes

* simplify type definitions and improve ESLint configurations ([7d1705b](https://github.com/anolilab/javascript-style-guide/commit/7d1705b080589b33ce1a49a6e8aa55416e1bba9f))
* use ecmaVersion 'latest' per eslint's docs recommendation ([b2d345a](https://github.com/anolilab/javascript-style-guide/commit/b2d345a2a60ec5887d56f561860215a95d85ffb6))

## @anolilab/eslint-config [16.2.26](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.2.25...@anolilab/eslint-config@16.2.26) (2025-09-11)

### Bug Fixes

* **eslint:** update eslint-config dependencies and enhance Tailwind CSS support ([283579f](https://github.com/anolilab/javascript-style-guide/commit/283579fe8c92c66bb5fc16d166377f3c88de7bf3))

## @anolilab/eslint-config [16.2.25](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.2.24...@anolilab/eslint-config@16.2.25) (2025-09-05)

### Bug Fixes

* update eslint configuration and dependencies ([207d52e](https://github.com/anolilab/javascript-style-guide/commit/207d52e6f9c9b84ed4226e215b954c61c4b5db54))

## @anolilab/eslint-config [16.2.24](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.2.23...@anolilab/eslint-config@16.2.24) (2025-09-05)

### Bug Fixes

* update dependencies in eslint-config and refactor configuration files ([8ccef8d](https://github.com/anolilab/javascript-style-guide/commit/8ccef8dfd9142c83cfe077612f9b8c1446a78fa7))

## @anolilab/eslint-config [16.2.23](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.2.22...@anolilab/eslint-config@16.2.23) (2025-08-04)

### Bug Fixes

* update eslint and related dependencies ([82c3c20](https://github.com/anolilab/javascript-style-guide/commit/82c3c20e67644d5104d3a3005353afe76251156a))

## @anolilab/eslint-config [16.2.22](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.2.21...@anolilab/eslint-config@16.2.22) (2025-07-22)

### Bug Fixes

* refactored code in react and typescript plugin configurations for improved readability. ([1c2870d](https://github.com/anolilab/javascript-style-guide/commit/1c2870d11e376cf72aaa22e776a1281e282383a1))

## @anolilab/eslint-config [16.2.21](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.2.20...@anolilab/eslint-config@16.2.21) (2025-07-18)

### Bug Fixes

* Adjusted import/no-cycle rule to 'off' for performance reasons. ([8a053c7](https://github.com/anolilab/javascript-style-guide/commit/8a053c76f2c9c8e5cbcf0ff4169d49bcea16764a))

## @anolilab/eslint-config [16.2.20](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.2.19...@anolilab/eslint-config@16.2.20) (2025-07-17)

### Bug Fixes

* **deps:** update dependency @tanstack/eslint-plugin-router to ^1.125.0 ([#916](https://github.com/anolilab/javascript-style-guide/issues/916)) ([4a3616b](https://github.com/anolilab/javascript-style-guide/commit/4a3616b944d3f9b91cd3daf21d0accff89684557))

## @anolilab/eslint-config [16.2.19](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.2.18...@anolilab/eslint-config@16.2.19) (2025-07-11)

### Bug Fixes

* update eslint-config to support TypeScript features and improve configuration ([a9b9882](https://github.com/anolilab/javascript-style-guide/commit/a9b98828fe21f76e578f26b7566792867ef5669e))

## @anolilab/eslint-config [16.2.18](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.2.17...@anolilab/eslint-config@16.2.18) (2025-07-11)

### Bug Fixes

* **deps:** update dependency @unocss/eslint-plugin to ^66.3.3 ([#908](https://github.com/anolilab/javascript-style-guide/issues/908)) ([20063bf](https://github.com/anolilab/javascript-style-guide/commit/20063bf1835abd5c80d8f9dc10a8e0dfe7e5353e))
* **deps:** update minor updates (minor) ([#909](https://github.com/anolilab/javascript-style-guide/issues/909)) ([6065419](https://github.com/anolilab/javascript-style-guide/commit/6065419a8cbb81937669349634f22285cace77aa))

### Miscellaneous Chores

* update @eslint/css to version 0.10.0 and @anolilab/eslint-config to version 16.2.17 in pnpm-lock.yaml and package.json ([322f64b](https://github.com/anolilab/javascript-style-guide/commit/322f64b3c5eec1dfb0e3837927e3a21e749f7f00))

## @anolilab/eslint-config [16.2.17](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.2.16...@anolilab/eslint-config@16.2.17) (2025-07-11)

### Bug Fixes

* **react:** add support for JSX runtime in ESLint configuration ([445cd8b](https://github.com/anolilab/javascript-style-guide/commit/445cd8b700596aa237c94efdfc04274d22d97c09))

## @anolilab/eslint-config [16.2.16](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.2.15...@anolilab/eslint-config@16.2.16) (2025-07-11)

### Bug Fixes

* update package versions in eslint-config ([49b1479](https://github.com/anolilab/javascript-style-guide/commit/49b147995103f528c6a8cc7bf9b9b0b0115c6267))

### Miscellaneous Chores

* update package versions in pnpm-lock.yaml and eslint-config ([bb4992b](https://github.com/anolilab/javascript-style-guide/commit/bb4992bbdbf6c9705963c7627f600ef3e1931bc4))

## @anolilab/eslint-config [16.2.15](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.2.14...@anolilab/eslint-config@16.2.15) (2025-07-02)

### Bug Fixes

* **eslint-config:** rename func-call-spacing rule to function-call-spacing for consistency ([99bf680](https://github.com/anolilab/javascript-style-guide/commit/99bf680bb9830b869ad2498c80622694a2dda7ae))

## @anolilab/eslint-config [16.2.14](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.2.13...@anolilab/eslint-config@16.2.14) (2025-07-02)

### Bug Fixes

* **deps:** remove outdated @babel/core dependency from eslint-config ([bf6cefd](https://github.com/anolilab/javascript-style-guide/commit/bf6cefd36cca7f4c5e3a2cddb03c1f91fe06d3b7))
* **deps:** update dependencies and enhance ESLint configuration ([a17e0be](https://github.com/anolilab/javascript-style-guide/commit/a17e0be046fa99478bddb28328a915658eeb4f7c))
* **deps:** update dependency @tanstack/eslint-plugin-query to ^5.81.2 ([#900](https://github.com/anolilab/javascript-style-guide/issues/900)) ([a828f96](https://github.com/anolilab/javascript-style-guide/commit/a828f961fa068500d15fcb0762478aeb471ce8a9))
* **deps:** update dependency @tanstack/eslint-plugin-router to ^1.121.21 ([#902](https://github.com/anolilab/javascript-style-guide/issues/902)) ([7892ad4](https://github.com/anolilab/javascript-style-guide/commit/7892ad4845af133e45c4e87f0631a4b6832beafb))
* **deps:** update dependency @unocss/eslint-plugin to ^66.1.4 ([#903](https://github.com/anolilab/javascript-style-guide/issues/903)) ([ea2086f](https://github.com/anolilab/javascript-style-guide/commit/ea2086f963a973605ec5b49fe3f92af374ad5fd0))

## @anolilab/eslint-config [16.2.13](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.2.12...@anolilab/eslint-config@16.2.13) (2025-06-05)

### Bug Fixes

* **eslint-config:** rename Playwright ESLint plugin package ([2d8ad35](https://github.com/anolilab/javascript-style-guide/commit/2d8ad35ba3bd4e3ec0c4292b3e779a4dd7d5d29e))

## @anolilab/eslint-config [16.2.12](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.2.11...@anolilab/eslint-config@16.2.12) (2025-06-04)

### Bug Fixes

* **eslint-config:** update react compiler configuration and improve logging messages ([251b2f5](https://github.com/anolilab/javascript-style-guide/commit/251b2f5b79d01e9b81c0bca00c1fc2e3247b18b0))

## @anolilab/eslint-config [16.2.11](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.2.10...@anolilab/eslint-config@16.2.11) (2025-06-04)

### Bug Fixes

* **eslint-config:** fixed loading of react compiler rule ([a62617e](https://github.com/anolilab/javascript-style-guide/commit/a62617e78db84b6ca04f355d056b50a0516206a2))

## @anolilab/eslint-config [16.2.10](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.2.9...@anolilab/eslint-config@16.2.10) (2025-06-02)

### Bug Fixes

* **eslint-config:** added missing eslint-plugin-react-refresh package to install ([714a011](https://github.com/anolilab/javascript-style-guide/commit/714a011f6b4fd50ef236fa2dcab1172d76fe2ab5))

### Code Refactoring

* **eslint-config:** remove type imports and simplify config exports in README.md ([d50eab8](https://github.com/anolilab/javascript-style-guide/commit/d50eab887dbd9586254689e7dc43694247f6522e))

## @anolilab/eslint-config [16.2.9](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.2.8...@anolilab/eslint-config@16.2.9) (2025-06-01)

### Bug Fixes

* enhance packem configuration with isolated declaration transformer and cjsInterop ([fb759fc](https://github.com/anolilab/javascript-style-guide/commit/fb759fc1246adb01d2f5d7a1b254eb036a86ec13))
* **eslint-config:** update dependencies and improve ESLint configuration ([c6163fa](https://github.com/anolilab/javascript-style-guide/commit/c6163fac21255cb20eeaedce634e2ec21af6f963))

## @anolilab/eslint-config [16.2.8](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.2.7...@anolilab/eslint-config@16.2.8) (2025-06-01)

### Bug Fixes

* **eslint-config:** improve Tailwind CSS version detection in ESLint config ([112704e](https://github.com/anolilab/javascript-style-guide/commit/112704efe2af8f8995ffe1cf1335cd63819f74b5))
* **eslint-config:** remove unused CSS plugin configuration ([2582bb4](https://github.com/anolilab/javascript-style-guide/commit/2582bb458d4d53e7ae473972911801d0754ea8b7))

## @anolilab/eslint-config [16.2.7](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.2.6...@anolilab/eslint-config@16.2.7) (2025-06-01)

### Bug Fixes

* **eslint-config:** enhance CSS and Tailwind CSS support in ESLint config ([7d8205f](https://github.com/anolilab/javascript-style-guide/commit/7d8205f51a24f093a279ebf6441ec4ba80460bc4))

## @anolilab/eslint-config [16.2.6](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.2.5...@anolilab/eslint-config@16.2.6) (2025-05-31)

### Bug Fixes

* **deps:** update dependency @tanstack/eslint-plugin-query to ^5.0.5 ([#890](https://github.com/anolilab/javascript-style-guide/issues/890)) ([8c6ef6d](https://github.com/anolilab/javascript-style-guide/commit/8c6ef6daa24ba12a65346983c4747a93afee0f49))
* **deps:** update minor updates (minor) ([#896](https://github.com/anolilab/javascript-style-guide/issues/896)) ([d5132c8](https://github.com/anolilab/javascript-style-guide/commit/d5132c8e59df185331772917e8216c78a97e47be))

## @anolilab/eslint-config [16.2.5](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.2.4...@anolilab/eslint-config@16.2.5) (2025-05-30)

### Bug Fixes

* **eslint-config:** add support for Playwright ESLint plugin ([c3e3c77](https://github.com/anolilab/javascript-style-guide/commit/c3e3c77577f866168275abd9a5db74499c1d8772))

## @anolilab/eslint-config [16.2.4](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.2.3...@anolilab/eslint-config@16.2.4) (2025-05-28)

### Bug Fixes

* **eslint-config:** disable `@typescript-eslint/sort-type-constituents` rule to prevent conflicts with perfectionist sorting ([9670a3a](https://github.com/anolilab/javascript-style-guide/commit/9670a3a790ecd929d84a5ff1d013deeabf0516be))

## @anolilab/eslint-config [16.2.3](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.2.2...@anolilab/eslint-config@16.2.3) (2025-05-27)

### Bug Fixes

* **eslint-config:** disabled the buggy `vitest/valid-title` rule in the Vitest plugin configuration. ([eb38510](https://github.com/anolilab/javascript-style-guide/commit/eb38510aa4baa5dc6f89f7dcf7b1b8e272656fc9))

## @anolilab/eslint-config [16.2.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.2.1...@anolilab/eslint-config@16.2.2) (2025-05-27)

### Bug Fixes

* **eslint-config:** add missing optional ESLint plugins to peerDependenciesMeta ([d6a0714](https://github.com/anolilab/javascript-style-guide/commit/d6a0714006f4ed47cb1adf490b2034f92c4f529e))
* **eslint-config:** disable additional perfectionist sorting rules in ESLint configuration ([f290fc3](https://github.com/anolilab/javascript-style-guide/commit/f290fc3f638beae20802ea0e14d83e8d59a5f644))

## @anolilab/eslint-config [16.2.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.2.0...@anolilab/eslint-config@16.2.1) (2025-05-27)

### Bug Fixes

* **eslint-config:** Enhanced ESLint comments plugin configuration to report unused directives and inline configs as errors. ([27ef2c6](https://github.com/anolilab/javascript-style-guide/commit/27ef2c60836d4379c3fede8ce41ba49c146c7a61))

## @anolilab/eslint-config [16.2.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.1.3...@anolilab/eslint-config@16.2.0) (2025-05-27)

### Features

* **eslint-config:** add support for @eslint/css ([da3b47e](https://github.com/anolilab/javascript-style-guide/commit/da3b47e126e3e734a2fd85f8e427fe2dd698ca04))

## @anolilab/eslint-config [16.1.3](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.1.2...@anolilab/eslint-config@16.1.3) (2025-05-26)

### Bug Fixes

* **eslint-config:** update TypeScript declaration file type from "d.ts" to "types" ([3292434](https://github.com/anolilab/javascript-style-guide/commit/3292434f3f0600794844790b030b6d882696a123))

## @anolilab/eslint-config [16.1.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.1.1...@anolilab/eslint-config@16.1.2) (2025-05-26)

### Bug Fixes

* **eslint-config:** add 'link' tag to definedTags in jsdoc configuration ([8e5483e](https://github.com/anolilab/javascript-style-guide/commit/8e5483e7755ffa1cfc1e885c90b71251fd64acb7))

## @anolilab/eslint-config [16.1.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.1.0...@anolilab/eslint-config@16.1.1) (2025-05-26)

### Bug Fixes

* **eslint-config:** fixed esm type export ([cbcf70c](https://github.com/anolilab/javascript-style-guide/commit/cbcf70cf502b7031c0963f2b1f44b83adb9cf2a9))
* **eslint-config:** fixed style rules when prettier is not installed to use stylistic ([b744d87](https://github.com/anolilab/javascript-style-guide/commit/b744d87eae7278c8d76c1a27d8abca749062f6e7))
* **eslint-config:** update type export and add linting for types ([8e169f6](https://github.com/anolilab/javascript-style-guide/commit/8e169f690e509d6dcae96ae5c690c78579583943))

## @anolilab/eslint-config [16.1.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.0.1...@anolilab/eslint-config@16.1.0) (2025-05-26)

### Features

* **eslint-config:** enhance ESLint configuration with new plugins and utilities ([df11e7a](https://github.com/anolilab/javascript-style-guide/commit/df11e7a7d5aa943a275d020deedfee8a3723b2fd))

### Bug Fixes

* **eslint-config:** added missing eslint-plugin-react-you-might-not-need-an-effect ([5162c8f](https://github.com/anolilab/javascript-style-guide/commit/5162c8fc85f4535fd56f5f11e144adb4ac770ebf))

## @anolilab/eslint-config [16.0.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@16.0.0...@anolilab/eslint-config@16.0.1) (2025-05-26)

### Bug Fixes

* **eslint-config:** fixed peerDependencies versions ([c0da1d3](https://github.com/anolilab/javascript-style-guide/commit/c0da1d3c61e86704060754c4b9fd0d0af7de683e))

## @anolilab/eslint-config [16.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@15.0.3...@anolilab/eslint-config@16.0.0) (2025-05-26)

### ⚠ BREAKING CHANGES

* updated eslint from v8 to v9

### Features

* refactor eslint ([#884](https://github.com/anolilab/javascript-style-guide/issues/884)) ([4703162](https://github.com/anolilab/javascript-style-guide/commit/470316245f931998b61daef16a66b4880117c5fe))

### Miscellaneous Chores

* **eslint-config:** enhance eslint-config documentation and update typegen script ([191db2d](https://github.com/anolilab/javascript-style-guide/commit/191db2d48bc3a2b34ed827a8241b9962f23152c8))
* **eslint-config:** update dependencies to latest versions ([2126b90](https://github.com/anolilab/javascript-style-guide/commit/2126b90cb05820fa36f344f59d9032c16f86a549))
* update eslint-config dependencies for workspace compatibility ([84be11d](https://github.com/anolilab/javascript-style-guide/commit/84be11ddcc3aa0a5c243ab427076363ff778fc35))
* update eslint-config dependencies to latest versions ([c5d267f](https://github.com/anolilab/javascript-style-guide/commit/c5d267fce1eb6d917d59fc83e2e7a996b887ae23))

### Continuous Integration

* fixed build workflow ([622591f](https://github.com/anolilab/javascript-style-guide/commit/622591f129fea0d30129d45346e49795169accd2))


### Dependencies

* **@anolilab/prettier-config:** upgraded to 6.0.0

## @anolilab/eslint-config [15.0.3](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@15.0.2...@anolilab/eslint-config@15.0.3) (2023-12-22)


### Miscellaneous Chores

* update deps ([a7c1f3b](https://github.com/anolilab/javascript-style-guide/commit/a7c1f3b47c76188a592cc8388db96ff21d17b797))



### Dependencies

* **@anolilab/semantic-release-preset:** upgraded to 8.0.3

## @anolilab/eslint-config [15.0.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@15.0.1...@anolilab/eslint-config@15.0.2) (2023-11-02)


### Bug Fixes

* allow node 21 ([e95c9f7](https://github.com/anolilab/javascript-style-guide/commit/e95c9f70fb7d1ffa7c27e3d07067606b9b91bf54))



### Dependencies

* **@anolilab/package-json-utils:** upgraded to 3.0.9
* **@anolilab/semantic-release-preset:** upgraded to 8.0.2

## @anolilab/eslint-config [15.0.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@15.0.0...@anolilab/eslint-config@15.0.1) (2023-11-02)


### Bug Fixes

* **deps:** update eslint ([#786](https://github.com/anolilab/javascript-style-guide/issues/786)) ([eed1fb3](https://github.com/anolilab/javascript-style-guide/commit/eed1fb306f04d77fd88d88ee7c5d667428d742aa))

## @anolilab/eslint-config [15.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@14.0.24...@anolilab/eslint-config@15.0.0) (2023-10-31)


### ⚠ BREAKING CHANGES

* Disabled core and unicorn regex rules, in favor of regexp plugin
Signed-off-by: prisis <d.bannert@anolilab.de>

### Features

* change core and unicorn regex rules to regexp plugin, updated deps, added better type support ([53d55c4](https://github.com/anolilab/javascript-style-guide/commit/53d55c4567b5610f5777ceb7a425cbad8c56e537))


### Miscellaneous Chores

* **deps:** update dependency eslint-plugin-testing-library to ^6.1.0 ([#778](https://github.com/anolilab/javascript-style-guide/issues/778)) ([7494185](https://github.com/anolilab/javascript-style-guide/commit/74941854aa46d19213909cfb9dbadc9155a8a018))
* **deps:** update devdependencies ([#777](https://github.com/anolilab/javascript-style-guide/issues/777)) ([ad38256](https://github.com/anolilab/javascript-style-guide/commit/ad3825605a878c3058d56291c70c2e989f30d628))
* **deps:** update peerdependencies (major) ([#788](https://github.com/anolilab/javascript-style-guide/issues/788)) ([127dbb3](https://github.com/anolilab/javascript-style-guide/commit/127dbb3cd9b99c62450edc0542150d954f98678d))



### Dependencies

* **@anolilab/package-json-utils:** upgraded to 3.0.8
* **@anolilab/semantic-release-preset:** upgraded to 8.0.1

## @anolilab/eslint-config [14.0.24](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@14.0.23...@anolilab/eslint-config@14.0.24) (2023-10-10)


### Bug Fixes

* update readme with new settings ([0e9fdff](https://github.com/anolilab/javascript-style-guide/commit/0e9fdffd3638fffb8d06755b05cea1c0777df98d))

## @anolilab/eslint-config [14.0.23](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@14.0.22...@anolilab/eslint-config@14.0.23) (2023-10-10)


### Bug Fixes

* moved etc/no-deprecated into the etc config and extend the log messages ([4229224](https://github.com/anolilab/javascript-style-guide/commit/4229224079bf1a75eb554dd264f3c05b65b45cb7))

## @anolilab/eslint-config [14.0.22](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@14.0.21...@anolilab/eslint-config@14.0.22) (2023-10-10)


### Bug Fixes

* disabled etc/no-deprecated if deprecation is used ([65276fa](https://github.com/anolilab/javascript-style-guide/commit/65276fac2c68e6b3e7950ebfbb4d88ecd1fe6429))

## @anolilab/eslint-config [14.0.21](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@14.0.20...@anolilab/eslint-config@14.0.21) (2023-10-10)


### Bug Fixes

* disabled perfectionist/sort-classes on ts files ([0103983](https://github.com/anolilab/javascript-style-guide/commit/010398389b9f9863a2f10ef4e18d80af701dcd60))

## @anolilab/eslint-config [14.0.20](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@14.0.19...@anolilab/eslint-config@14.0.20) (2023-10-09)


### Bug Fixes

* disabled perfectionist/sort-named-exports because of simple-import-sort/exports ([3baac79](https://github.com/anolilab/javascript-style-guide/commit/3baac79be4235781e1fad9846905f433cc07e26c))


### Miscellaneous Chores

* **deps:** update dependency type-fest to ^4.4.0 ([#771](https://github.com/anolilab/javascript-style-guide/issues/771)) ([8046ba7](https://github.com/anolilab/javascript-style-guide/commit/8046ba7c65f96342fbf46e3ee08bcdfa20c08af1))
* **deps:** update eslint ([#774](https://github.com/anolilab/javascript-style-guide/issues/774)) ([bd623fc](https://github.com/anolilab/javascript-style-guide/commit/bd623fcf500f0d8cae31a4e7d2ae90b2e5149b5b))

## @anolilab/eslint-config [14.0.19](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@14.0.18...@anolilab/eslint-config@14.0.19) (2023-10-05)


### Bug Fixes

* update dependencies ([aeb10b6](https://github.com/anolilab/javascript-style-guide/commit/aeb10b68a025e325387bc9f3138ab5ab26d72480))

## @anolilab/eslint-config [14.0.18](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@14.0.17...@anolilab/eslint-config@14.0.18) (2023-10-04)


### Bug Fixes

* update core dependencies ([45e2304](https://github.com/anolilab/javascript-style-guide/commit/45e2304f9449ed896457bb142118ded98548503e))


### Miscellaneous Chores

* **deps:** update dependency eslint-plugin-jest to ^27.4.2 ([#764](https://github.com/anolilab/javascript-style-guide/issues/764)) ([d68604f](https://github.com/anolilab/javascript-style-guide/commit/d68604f016952e8de8f0a9245c3b2995b8f9717c))

## @anolilab/eslint-config [14.0.17](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@14.0.16...@anolilab/eslint-config@14.0.17) (2023-09-29)


### Bug Fixes

* fixed wrong version for eslint-plugin-validate-jsx-nesting ([c0de235](https://github.com/anolilab/javascript-style-guide/commit/c0de2354c5d57fb1a593a784f77bbececbcbc041))

## @anolilab/eslint-config [14.0.16](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@14.0.15...@anolilab/eslint-config@14.0.16) (2023-09-29)


### Bug Fixes

* disabled perfectionist/sort-named-imports because of simple-import-sort/imports ([be32888](https://github.com/anolilab/javascript-style-guide/commit/be32888124bdf8515fcf44ce7056063209757655))

## @anolilab/eslint-config [14.0.15](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@14.0.14...@anolilab/eslint-config@14.0.15) (2023-09-29)


### Bug Fixes

* added missing eslint-plugin-deprecation to the config list ([41fe9c5](https://github.com/anolilab/javascript-style-guide/commit/41fe9c564f1704b918099ebaabb214df3851305b))

## @anolilab/eslint-config [14.0.14](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@14.0.13...@anolilab/eslint-config@14.0.14) (2023-09-29)


### Bug Fixes

* added missing eslint-plugin-n to the deps ([0f1e67f](https://github.com/anolilab/javascript-style-guide/commit/0f1e67f42cb29f6d1f2bdd2d41bc19286d8b3632))

## @anolilab/eslint-config [14.0.13](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@14.0.12...@anolilab/eslint-config@14.0.13) (2023-09-29)


### Miscellaneous Chores

* updated dev deps ([d4bf8d9](https://github.com/anolilab/javascript-style-guide/commit/d4bf8d9b636e68bb214c527791dbb76ee47c6af5))



### Dependencies

* **@anolilab/semantic-release-preset:** upgraded to 8.0.0

## @anolilab/eslint-config [14.0.12](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@14.0.11...@anolilab/eslint-config@14.0.12) (2023-09-29)


### Bug Fixes

* Update dependencies to latest versions ([6cdc09b](https://github.com/anolilab/javascript-style-guide/commit/6cdc09b5b9319ee7cc327b025c235972aa6be04f))



### Dependencies

* **@anolilab/package-json-utils:** upgraded to 3.0.7
* **@anolilab/semantic-release-preset:** upgraded to 7.0.5

## @anolilab/eslint-config [14.0.11](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@14.0.10...@anolilab/eslint-config@14.0.11) (2023-09-27)


### Bug Fixes

* Update import/no-useless-path-segments rule and eslint dependency versions ([e265315](https://github.com/anolilab/javascript-style-guide/commit/e265315c4c864d9a23001aee6159017655586ace))


### Miscellaneous Chores

* **deps:** update devdependencies ([#766](https://github.com/anolilab/javascript-style-guide/issues/766)) ([ef64bea](https://github.com/anolilab/javascript-style-guide/commit/ef64bea2701995c85b9d1a0ad07ec4da6f7e4b25))



### Dependencies

* **@anolilab/semantic-release-preset:** upgraded to 7.0.4

## @anolilab/eslint-config [14.0.10](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@14.0.9...@anolilab/eslint-config@14.0.10) (2023-09-26)


### Bug Fixes

* moved @jsenv/eslint-import-resolver from dev to require dependency ([981eb4d](https://github.com/anolilab/javascript-style-guide/commit/981eb4d3e4c3b784f2567e7887a5f1d80b7cf0d2))
* Updated file patterns in eslint configs to apply to subdirectories ([13ec6fb](https://github.com/anolilab/javascript-style-guide/commit/13ec6fbdc22717204562aa945bf6bda483d2e642))

## @anolilab/eslint-config [14.0.9](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@14.0.8...@anolilab/eslint-config@14.0.9) (2023-09-26)


### Bug Fixes

* A new dependency "@jsenv/eslint-import-resolver" was added to tackle the issue of "import/no-useless-path-segments", "import/no-unused-modules" and some other import rules not working correctly. ([8b9b033](https://github.com/anolilab/javascript-style-guide/commit/8b9b03333363413b214b5f5d01b6c5ebd7dd08b3))

## @anolilab/eslint-config [14.0.8](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@14.0.7...@anolilab/eslint-config@14.0.8) (2023-09-26)


### Bug Fixes

* dont use a default value for anolilabEslintImportNoUnusedModulesConfig ([ab8a8a2](https://github.com/anolilab/javascript-style-guide/commit/ab8a8a23e4d1aef231455d35237a0eb3459ae8b3))

## @anolilab/eslint-config [14.0.7](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@14.0.6...@anolilab/eslint-config@14.0.7) (2023-09-26)


### Bug Fixes

* `anolilabEslintConfig` object, the configuration for "import_ignore_exports" is introduced ([65985e0](https://github.com/anolilab/javascript-style-guide/commit/65985e0bef128b3e20782df08354602db537da93))

## @anolilab/eslint-config [14.0.6](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@14.0.5...@anolilab/eslint-config@14.0.6) (2023-09-26)


### Bug Fixes

* Refine eslint import plugin rules to accommodate .jsx and .cjs ([2a6f441](https://github.com/anolilab/javascript-style-guide/commit/2a6f4415abe082372083b355c1e567d9fdb41361))

## @anolilab/eslint-config [14.0.5](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@14.0.4...@anolilab/eslint-config@14.0.5) (2023-09-26)


### Bug Fixes

* Update package dependencies and remove redundant config files ([24a5dfd](https://github.com/anolilab/javascript-style-guide/commit/24a5dfdcd52a2a75a5c4fb03c993791ce61604dc))

## @anolilab/eslint-config [14.0.4](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@14.0.3...@anolilab/eslint-config@14.0.4) (2023-09-26)


### Bug Fixes

* added missing define-config back ([f78fa05](https://github.com/anolilab/javascript-style-guide/commit/f78fa055634079b36c135ea192c8d792080298b1))
* Update eslint-config including tests ([97e624d](https://github.com/anolilab/javascript-style-guide/commit/97e624de948bacb4b229bdd1b7fd41f56ff1f6f6))



### Dependencies

* **@anolilab/package-json-utils:** upgraded to 3.0.6
* **@anolilab/semantic-release-preset:** upgraded to 7.0.3

## @anolilab/eslint-config [14.0.3](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@14.0.2...@anolilab/eslint-config@14.0.3) (2023-09-25)


### Bug Fixes

* Refactor ESLint configurations for improved readability and consistency ([85f6f1e](https://github.com/anolilab/javascript-style-guide/commit/85f6f1e5f2ef59f0b831a52dcf71b36fd5230b60))

## @anolilab/eslint-config [14.0.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@14.0.1...@anolilab/eslint-config@14.0.2) (2023-09-24)


### Bug Fixes

* removed tsup from the deps ([f8249f4](https://github.com/anolilab/javascript-style-guide/commit/f8249f41aa194125e425ed23654d4e090e673622))

## @anolilab/eslint-config [14.0.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@14.0.0...@anolilab/eslint-config@14.0.1) (2023-09-22)


### Bug Fixes

* Update eslint rule severity and modify todo comments ([5f9d6fe](https://github.com/anolilab/javascript-style-guide/commit/5f9d6fe2da99599d51a573c98fa1b47f0366e28d))
* Updated eslint configurations and upgraded module dependencies ([763d446](https://github.com/anolilab/javascript-style-guide/commit/763d44691bbeef33adde14b8c62f32a8e0be286b))

## @anolilab/eslint-config [14.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@13.0.2...@anolilab/eslint-config@14.0.0) (2023-09-22)


### ⚠ BREAKING CHANGES

* Added new rules for "no-loops", "validate-jsx-nesting", "ssr-friendly", "deprecation", and "no-only-tests"
Signed-off-by: prisis <d.bannert@anolilab.de>

### Features

* Update eslint config and dependencies, added new rules for "no-loops", "validate-jsx-nesting", "ssr-friendly", "deprecation", and "no-only-tests" ([883af9b](https://github.com/anolilab/javascript-style-guide/commit/883af9b331df5feedcee79cad19fe4127b9fd3fd))


### Bug Fixes

* changed optionalDependencies to peerDependencies with peerDependenciesMeta ([2a21b86](https://github.com/anolilab/javascript-style-guide/commit/2a21b861f1ff60483f9ee5762579e4369fca5467))


### Miscellaneous Chores

* updated lock and sorted package.json ([7f7ed5a](https://github.com/anolilab/javascript-style-guide/commit/7f7ed5a79df26e79c61bf2f84c37f86379edf836))



### Dependencies

* **@anolilab/semantic-release-preset:** upgraded to 7.0.2

## @anolilab/eslint-config [13.0.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@13.0.1...@anolilab/eslint-config@13.0.2) (2023-09-21)


### Bug Fixes

* update package dependencies and adjust eslint config rules, no-use-before-define is off in ts files ([52ebed8](https://github.com/anolilab/javascript-style-guide/commit/52ebed8db697d734a0a3cc36ce47fa46aad2ef06))


### Miscellaneous Chores

* update package versions and Node.js versions in actions ([ba1bd5f](https://github.com/anolilab/javascript-style-guide/commit/ba1bd5fbdb5a053b7b2929c189486399012d58bc))


### Continuous Integration

* downgrade semantic-release to v21 and conventional-changelog-conventionalcommits to v6.1 ([30d8cd7](https://github.com/anolilab/javascript-style-guide/commit/30d8cd78dae211ed4566c7d23f5b85b696cbae13))



### Dependencies

* **@anolilab/semantic-release-preset:** upgraded to 7.0.0

## @anolilab/eslint-config [13.0.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@13.0.0...@anolilab/eslint-config@13.0.1) (2023-09-15)


### Bug Fixes

* **deps:** update dependency @rushstack/eslint-plugin-security to ^0.7.0 ([#758](https://github.com/anolilab/javascript-style-guide/issues/758)) ([5fe11f1](https://github.com/anolilab/javascript-style-guide/commit/5fe11f12be7cbd8e514467107af7a3673a0e40bc))


### Miscellaneous Chores

* **deps:** update dependency eslint-plugin-jsdoc to ^46.8.0 ([#757](https://github.com/anolilab/javascript-style-guide/issues/757)) ([a9ab7c6](https://github.com/anolilab/javascript-style-guide/commit/a9ab7c60773c51ff5b690bb27b77601d3eb5ec99))

## @anolilab/eslint-config [13.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@12.0.0...@anolilab/eslint-config@13.0.0) (2023-09-14)


### ⚠ BREAKING CHANGES

* enabled simple-import-sort rules
Signed-off-by: prisis <d.bannert@anolilab.de>

### Features

* enabled simple-import-sort and update dependencies ([9a2a9e0](https://github.com/anolilab/javascript-style-guide/commit/9a2a9e02b7343078abe25426af8276d889b533a0))


### Styles

* cs fixes based on new rules ([b99c020](https://github.com/anolilab/javascript-style-guide/commit/b99c020b9f61f2517acd65b4d1a9f3d1f15812b1))


### Miscellaneous Chores

* **deps:** update dependency vitest to ^0.34.4 ([#755](https://github.com/anolilab/javascript-style-guide/issues/755)) ([3246b55](https://github.com/anolilab/javascript-style-guide/commit/3246b55702eae25cf8d95ac95bd5f9b1323b51ff))
* **deps:** update devdependencies ([#751](https://github.com/anolilab/javascript-style-guide/issues/751)) ([01d4824](https://github.com/anolilab/javascript-style-guide/commit/01d482420a1ef6bbf01ff4b24336dac60d27637c))



### Dependencies

* **@anolilab/semantic-release-preset:** upgraded to 6.0.6

## @anolilab/eslint-config [12.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@11.3.5...@anolilab/eslint-config@12.0.0) (2023-09-08)


### ⚠ BREAKING CHANGES

* removed lodash rules, extended why no to use lodash
Signed-off-by: prisis <d.bannert@anolilab.de>

### Features

* removed support for lodash and lodash-fp ([3b6eb4b](https://github.com/anolilab/javascript-style-guide/commit/3b6eb4b4604d8f87bcfc01a94fa4fa27294a1a88))


### Miscellaneous Chores

* **deps:** update dependency eslint-plugin-vitest to v0.3.1 ([#752](https://github.com/anolilab/javascript-style-guide/issues/752)) ([94043ae](https://github.com/anolilab/javascript-style-guide/commit/94043ae08a0f327823b7e8d13ec0ca229ccc39c8))

## @anolilab/eslint-config [11.3.5](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@11.3.4...@anolilab/eslint-config@11.3.5) (2023-08-30)


### Bug Fixes

* updated dependencies to latest versions ([509bb76](https://github.com/anolilab/javascript-style-guide/commit/509bb763780a2fa85a275d8e91cc0525cc57e29f))
* updated URLs for ESLint rules ([e6edc33](https://github.com/anolilab/javascript-style-guide/commit/e6edc337e3a6c4f8d326a5a889cd008c6a4739af))
* updated URLs for ESLint rules and removed storybook jsx rules ([f8fbd16](https://github.com/anolilab/javascript-style-guide/commit/f8fbd16d2752e84fa490d350c4de80ff613833f5))


### Miscellaneous Chores

* **deps:** update dependency typescript to v5.2.2 ([#745](https://github.com/anolilab/javascript-style-guide/issues/745)) ([90c1703](https://github.com/anolilab/javascript-style-guide/commit/90c1703dfc87ac2e16e181f3a42c099e47af609f))
* **deps:** update dependency vitest to ^0.34.3 ([#739](https://github.com/anolilab/javascript-style-guide/issues/739)) ([67dd404](https://github.com/anolilab/javascript-style-guide/commit/67dd404766bceb0103f637208fc646ed40aefb16))
* **deps:** update devdependencies ([#744](https://github.com/anolilab/javascript-style-guide/issues/744)) ([782b4fb](https://github.com/anolilab/javascript-style-guide/commit/782b4fbb8dc934f9db171c52878af44615bf0c29))



### Dependencies

* **@anolilab/package-json-utils:** upgraded to 3.0.5
* **@anolilab/semantic-release-preset:** upgraded to 6.0.5

## @anolilab/eslint-config [11.3.4](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@11.3.3...@anolilab/eslint-config@11.3.4) (2023-08-29)


### Bug Fixes

* modifying markdown plugin to disable the 'no-cond-assign' ([8f2750f](https://github.com/anolilab/javascript-style-guide/commit/8f2750f1348fdb6a7be81edff06fd1907c5a1ad0))


### Miscellaneous Chores

* **deps:** update all non-major dependencies ([#747](https://github.com/anolilab/javascript-style-guide/issues/747)) ([746f4c6](https://github.com/anolilab/javascript-style-guide/commit/746f4c6f59ddf6f3c5f7646be80599998011c43e))
* **deps:** update eslint ([#746](https://github.com/anolilab/javascript-style-guide/issues/746)) ([6b37144](https://github.com/anolilab/javascript-style-guide/commit/6b37144a8cb47fe3993bd9eccd075c695da8dde0))

## @anolilab/eslint-config [11.3.3](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@11.3.2...@anolilab/eslint-config@11.3.3) (2023-08-25)


### Bug Fixes

* **deps:** update eslint ([#743](https://github.com/anolilab/javascript-style-guide/issues/743)) ([fec6225](https://github.com/anolilab/javascript-style-guide/commit/fec622587427ff75ffda0b224249a0ae50971397))


### Miscellaneous Chores

* **deps:** update dependency semantic-release to ^21.1.1 ([#738](https://github.com/anolilab/javascript-style-guide/issues/738)) ([ee6e926](https://github.com/anolilab/javascript-style-guide/commit/ee6e926d19848a6d7aaca6b3b0f92befaed59e08))
* **deps:** update devdependencies ([#740](https://github.com/anolilab/javascript-style-guide/issues/740)) ([8fdacef](https://github.com/anolilab/javascript-style-guide/commit/8fdacef017f429bb3ae556c7c55754ee145144b9))

## @anolilab/eslint-config [11.3.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@11.3.1...@anolilab/eslint-config@11.3.2) (2023-08-14)


### Bug Fixes

* Add second "vitest" configuration in eslint-config with eslint-plugin-vitest-globals check ([78105cf](https://github.com/anolilab/javascript-style-guide/commit/78105cf64b049245aa292b3c82e859661ce23c0d))


### Miscellaneous Chores

* **deps:** update dependency eslint-plugin-testing-library to v6 ([#731](https://github.com/anolilab/javascript-style-guide/issues/731)) ([5643435](https://github.com/anolilab/javascript-style-guide/commit/56434350afc2f092569e74c9c5bac36e9ecec700))

## @anolilab/eslint-config [11.3.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@11.3.0...@anolilab/eslint-config@11.3.1) (2023-08-14)


### Bug Fixes

* update usage of createConfig utility in jsx-a11y config ([9f14734](https://github.com/anolilab/javascript-style-guide/commit/9f147346ad43691c48a83860280e88ee54b8850c))


### Miscellaneous Chores

* **deps:** update dependency eslint to ^8.47.0 ([#730](https://github.com/anolilab/javascript-style-guide/issues/730)) ([afa200d](https://github.com/anolilab/javascript-style-guide/commit/afa200d232ebee4d60e816b8b616d690845e401b))

## @anolilab/eslint-config [11.3.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@11.2.3...@anolilab/eslint-config@11.3.0) (2023-08-10)


### Features

* updated eslint-config to include eslint-plugin-vitest-globals ([5752b1f](https://github.com/anolilab/javascript-style-guide/commit/5752b1f2addbc7e8d91798212e4d501c74f6e791))

## @anolilab/eslint-config [11.2.3](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@11.2.2...@anolilab/eslint-config@11.2.3) (2023-08-10)


### Bug Fixes

* upgrade project dependencies to latest versions ([340ff87](https://github.com/anolilab/javascript-style-guide/commit/340ff87dfe01ca4c7a21536c26c6dd703afc62f7))


### Miscellaneous Chores

* **deps:** update dependency eslint-plugin-cypress to ^2.14.0 ([#727](https://github.com/anolilab/javascript-style-guide/issues/727)) ([75296ea](https://github.com/anolilab/javascript-style-guide/commit/75296eaeb1a271597a7d309c5ae7ba52cb3b7889))



### Dependencies

* **@anolilab/package-json-utils:** upgraded to 3.0.4
* **@anolilab/semantic-release-preset:** upgraded to 6.0.4

## @anolilab/eslint-config [11.2.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@11.2.1...@anolilab/eslint-config@11.2.2) (2023-08-08)


### Bug Fixes

* update dependencies and improve installation instructions ([b4830c0](https://github.com/anolilab/javascript-style-guide/commit/b4830c00f0d222a3bf895476ac82d7e617c46e14))

## @anolilab/eslint-config [11.2.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@11.2.0...@anolilab/eslint-config@11.2.1) (2023-08-04)


### Bug Fixes

* Update package dependencies ([a8786f2](https://github.com/anolilab/javascript-style-guide/commit/a8786f219badb9ebd4af825d28be85d3d2eea89c))



### Dependencies

* **@anolilab/package-json-utils:** upgraded to 3.0.3
* **@anolilab/semantic-release-preset:** upgraded to 6.0.3

## @anolilab/eslint-config [11.2.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@11.1.0...@anolilab/eslint-config@11.2.0) (2023-08-03)


### Features

* Add eslint-define-config and bin command for auto-generation of config ([f9c84ab](https://github.com/anolilab/javascript-style-guide/commit/f9c84ab23a2000552a9eeac771078555163aefe9))


### Styles

* fixed bin file ([5b25641](https://github.com/anolilab/javascript-style-guide/commit/5b25641e1038f76c6831a477318e3d1b46f0d4b0))

## @anolilab/eslint-config [11.1.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@11.0.3...@anolilab/eslint-config@11.1.0) (2023-08-02)


### Features

* add eslint-plugin-editorconfig to enforce code style consistency ([7503e7b](https://github.com/anolilab/javascript-style-guide/commit/7503e7be8fd398154d127bc49d1ca6b69dbf3181))


### Miscellaneous Chores

* **deps:** update devdependencies ([#724](https://github.com/anolilab/javascript-style-guide/issues/724)) ([4dc5902](https://github.com/anolilab/javascript-style-guide/commit/4dc5902b7a2fb5892923bf8eaedbe6f60cf0fce6))

## @anolilab/eslint-config [11.0.3](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@11.0.2...@anolilab/eslint-config@11.0.3) (2023-08-01)


### Bug Fixes

* **deps:** update eslint ([#723](https://github.com/anolilab/javascript-style-guide/issues/723)) ([014a1df](https://github.com/anolilab/javascript-style-guide/commit/014a1dffbeef83f855fb95aaa19c6de10b4dc854))


### Miscellaneous Chores

* **deps:** update all non-major dependencies ([#722](https://github.com/anolilab/javascript-style-guide/issues/722)) ([76b3c10](https://github.com/anolilab/javascript-style-guide/commit/76b3c10387d333541c84b39300db503d00f4f78f))
* **deps:** update eslint ([5d2daef](https://github.com/anolilab/javascript-style-guide/commit/5d2daefe7d777a23b3c83535d3f3a51915942f20))

## @anolilab/eslint-config [11.0.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@11.0.1...@anolilab/eslint-config@11.0.2) (2023-07-28)


### Bug Fixes

* Remove 'n/file-extension-in-import' rule from overrides ([3541b6d](https://github.com/anolilab/javascript-style-guide/commit/3541b6d0bf490cc049263159dfce6e1a341cd797))

## @anolilab/eslint-config [11.0.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@11.0.0...@anolilab/eslint-config@11.0.1) (2023-07-27)


### Bug Fixes

* Change ESLint errors config type to "all" ([3411686](https://github.com/anolilab/javascript-style-guide/commit/3411686a7ef3489c412d66dd4fd7b35a5866ea0a))

## @anolilab/eslint-config [11.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@10.0.6...@anolilab/eslint-config@11.0.0) (2023-07-27)


### ⚠ BREAKING CHANGES

* Updated the rule 'react/require-default-props' in react.ts to enforce a 'defaultProps' definition for every property that is not marked as required. This change aims to use types from typescript.
Signed-off-by: prisis <d.bannert@anolilab.de>

### Features

* Enforce defaultProp definitions for js and defaultArguments for ts files on non-required props ([c1fa64d](https://github.com/anolilab/javascript-style-guide/commit/c1fa64d46265c8d33864cefed31f57a671e87a63))

## @anolilab/eslint-config [10.0.6](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@10.0.5...@anolilab/eslint-config@10.0.6) (2023-07-26)


### Bug Fixes

* Update postcss config file extensions ([1c2bb1d](https://github.com/anolilab/javascript-style-guide/commit/1c2bb1d03a6505d8cf73d77eb40332eea140db62))

## @anolilab/eslint-config [10.0.5](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@10.0.4...@anolilab/eslint-config@10.0.5) (2023-07-26)


### Bug Fixes

* Add support for PostCSS in ESLint config ([c67d0f9](https://github.com/anolilab/javascript-style-guide/commit/c67d0f9931655343b0548006c4611ba5985e7033))

## @anolilab/eslint-config [10.0.4](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@10.0.3...@anolilab/eslint-config@10.0.4) (2023-07-26)


### Bug Fixes

* included 'skip.js' in package.json for several packages ([1c84b33](https://github.com/anolilab/javascript-style-guide/commit/1c84b33435abc75666214632eba4566f36c78e1a))


### Miscellaneous Chores

* **deps:** update dependency @types/eslint to ^8.44.1 ([5899a67](https://github.com/anolilab/javascript-style-guide/commit/5899a6770af5dd92aecbe0479e713c995d6b1980))



### Dependencies

* **@anolilab/package-json-utils:** upgraded to 3.0.2
* **@anolilab/semantic-release-preset:** upgraded to 6.0.2

## @anolilab/eslint-config [10.0.3](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@10.0.2...@anolilab/eslint-config@10.0.3) (2023-07-25)


### Bug Fixes

* Split 'testing-library' into 'testing-library-dom' and 'testing-library-react' ([e4bfa5e](https://github.com/anolilab/javascript-style-guide/commit/e4bfa5ed3da1847058df81745ca673b194d9e11a))

## @anolilab/eslint-config [10.0.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@10.0.1...@anolilab/eslint-config@10.0.2) (2023-07-25)


### Bug Fixes

* Update eslint configuration and plugin versions ([721e059](https://github.com/anolilab/javascript-style-guide/commit/721e0598f7a6e276e9ccec45f042c8ededffe7c2))

## @anolilab/eslint-config [10.0.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@10.0.0...@anolilab/eslint-config@10.0.1) (2023-07-19)


### Bug Fixes

* Add json to eslint-config and update vitest rules ([4c55941](https://github.com/anolilab/javascript-style-guide/commit/4c55941137d90c047a5411317c89f75e620a628e))

## @anolilab/eslint-config [10.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@9.0.4...@anolilab/eslint-config@10.0.0) (2023-07-18)


### ⚠ BREAKING CHANGES

* fixing broken releases that semantic-release did create
Signed-off-by: prisis <d.bannert@anolilab.de>
* Updated TypeScript rules in typescript-type-checking.ts by enabling some previously commented out rules. This was done as the previous todo comment noted that these should be enabled once typescript-eslint 6.0.0 is released. Following this, multiple dependencies across several files were updated to newer versions. This is part of regular maintenance to keep the dependencies up-to-date and secure. Some minor code changes and refactoring was also included where necessary.
Signed-off-by: prisis <d.bannert@anolilab.de>

### Features

* Update TypeScript rules and bump dependencies ([b0a8c46](https://github.com/anolilab/javascript-style-guide/commit/b0a8c46200bd375307502cd02be55e4df684195b))


### Bug Fixes

* fixed broken releases ([d46de22](https://github.com/anolilab/javascript-style-guide/commit/d46de22a999cc09cc46f9a4d4e7682441705a861))
* update node version ([9a22309](https://github.com/anolilab/javascript-style-guide/commit/9a22309775cd2219320eed903ac3e22f66ffbe94))



### Dependencies

* **@anolilab/package-json-utils:** upgraded to 3.0.1
* **@anolilab/semantic-release-preset:** upgraded to 6.0.1

## @anolilab/eslint-config [9.0.4](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@9.0.3...@anolilab/eslint-config@9.0.4) (2023-07-08)


### Bug Fixes

* Disable 'member-ordering' and simplify 'simple-import-sort' ([1d9b551](https://github.com/anolilab/javascript-style-guide/commit/1d9b551f78022136c45bdf4bb25fb953060c092d))

## @anolilab/eslint-config [9.0.3](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@9.0.2...@anolilab/eslint-config@9.0.3) (2023-07-06)


### Bug Fixes

* Updated eslint configuration ([29ce642](https://github.com/anolilab/javascript-style-guide/commit/29ce6420957d6b1405fa50d9d244c9ead48ed859))

## @anolilab/eslint-config [9.0.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@9.0.1...@anolilab/eslint-config@9.0.2) (2023-07-05)


### Bug Fixes

* Split react-redux config for eslint-plugin ([6601721](https://github.com/anolilab/javascript-style-guide/commit/660172135f699ba1a9c001b5e74c3c156e3c1d01))

## @anolilab/eslint-config [9.0.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@9.0.0...@anolilab/eslint-config@9.0.1) (2023-07-05)


### Bug Fixes

* Improve clarity of code and fix potential null exceptions ([8c468f4](https://github.com/anolilab/javascript-style-guide/commit/8c468f428bf3feb9425b90861264b873a590ba45))


### Dependencies

* **@anolilab/package-json-utils:** upgraded to 2.0.1
* **@anolilab/semantic-release-preset:** upgraded to 5.0.1

## @anolilab/eslint-config [9.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@8.0.0...@anolilab/eslint-config@9.0.0) (2023-07-04)


### ⚠ BREAKING CHANGES

* Remove 'sort-keys-fix' and 'typescript-sort-keys' plugins, add 'perfectionist' plugin and update dependencies
Signed-off-by: prisis <d.bannert@anolilab.de>

### Features

* Add support for MDX files in ESLint configs ([cd2f551](https://github.com/anolilab/javascript-style-guide/commit/cd2f551236daade344dbdf4289a6783ec2c76e87))
* Remove 'sort-keys-fix' and 'typescript-sort-keys' plugins, add 'perfectionist' plugin and update dependencies, added new globals export with es2015-2021 ([ee27ee4](https://github.com/anolilab/javascript-style-guide/commit/ee27ee45e9ebd18e55869c76e695dd40bf6ec2d3))

## @anolilab/eslint-config [8.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@7.3.5...@anolilab/eslint-config@8.0.0) (2023-07-03)


### ⚠ BREAKING CHANGES

* Because of broken release version this needs a version bump
Signed-off-by: prisis <d.bannert@anolilab.de>

### Features

* Add eslint-plugin-security rules and enhance ESLint configuration, fixed bug with prettier overwrite rules ([f26cc20](https://github.com/anolilab/javascript-style-guide/commit/f26cc20789aa1305ff3ed9331bda90252713c622))
* Bumping the version up, because of a broken release with semantic-releases ([a646624](https://github.com/anolilab/javascript-style-guide/commit/a646624aa3e831809aa6bacb961c6e2c777d15b1))
* Update dependencies version in pnpm-lock.yaml ([1f75f7b](https://github.com/anolilab/javascript-style-guide/commit/1f75f7bec8190da5ae6f2ba7e6ac249d802fabb4))


### Miscellaneous Chores

* **deps:** update eslint ([c83ef20](https://github.com/anolilab/javascript-style-guide/commit/c83ef20aa4dd8ecaa917089b2ef532730efd8038))
* **release:** @anolilab/eslint-config@7.4.0 [skip ci]\n\n## @anolilab/eslint-config [7.4.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@7.3.5...@anolilab/eslint-config@7.4.0) (2023-07-03) ([3327b82](https://github.com/anolilab/javascript-style-guide/commit/3327b828b81c48899fb0d1dc920ca701de4e6636))
* removed "semantic-release-npm-deprecate" not working like expected ([a988c89](https://github.com/anolilab/javascript-style-guide/commit/a988c898ebe4941cc6534ee3f8e1ec7e7a85d929))



### Dependencies

* **@anolilab/package-json-utils:** upgraded to 2.0.0
* **@anolilab/semantic-release-preset:** upgraded to 5.0.0

## @anolilab/eslint-config [7.4.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@7.3.5...@anolilab/eslint-config@7.4.0) (2023-07-03)


### Features

* Add eslint-plugin-security rules and enhance ESLint configuration, fixed bug with prettier overwrite rules ([f26cc20](https://github.com/anolilab/javascript-style-guide/commit/f26cc20789aa1305ff3ed9331bda90252713c622))


### Miscellaneous Chores

* removed "semantic-release-npm-deprecate" not working like expected ([a988c89](https://github.com/anolilab/javascript-style-guide/commit/a988c898ebe4941cc6534ee3f8e1ec7e7a85d929))



### Dependencies

* **@anolilab/package-json-utils:** upgraded to 1.6.0
* **@anolilab/semantic-release-preset:** upgraded to 4.1.0

## @anolilab/eslint-config [7.3.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@7.3.1...@anolilab/eslint-config@7.3.2) (2023-06-29)


### Bug Fixes

* remove mjs support from eslint-config, because it breaks the package.json type module with eslint ([7171565](https://github.com/anolilab/javascript-style-guide/commit/71715650c0949191be1d72582b1c63c7c879f6af))

## @anolilab/eslint-config [7.3.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@7.3.0...@anolilab/eslint-config@7.3.1) (2023-06-29)


### Bug Fixes

* Add eslint-plugin-etc as dependency in config.ts ([10538cc](https://github.com/anolilab/javascript-style-guide/commit/10538cc8c443aa5b68bc27984223afe6ab51ec4c))

## @anolilab/eslint-config [7.3.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@7.2.7...@anolilab/eslint-config@7.3.0) (2023-06-29)


### Features

* add new deprecated package rules to eslint config ([19564d0](https://github.com/anolilab/javascript-style-guide/commit/19564d0c2ab05bea2f4a1b368cd049f0b60ac9f9))

## @anolilab/eslint-config [7.2.7](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@7.2.6...@anolilab/eslint-config@7.2.7) (2023-06-29)


### Bug Fixes

* optimized regex ([e5cd913](https://github.com/anolilab/javascript-style-guide/commit/e5cd913b3de094f19258d1110f6927ddfbfe14d3))
* remove overrides for unicorn/filename-case to use the ignore option of the rule ([68e791c](https://github.com/anolilab/javascript-style-guide/commit/68e791c5a0ef536ed4dcbe3bc45bea199f3b280b))


### Miscellaneous Chores

* updated license date ([7c2549e](https://github.com/anolilab/javascript-style-guide/commit/7c2549e8605948aef563193b28b772240d9c2c8b))

## @anolilab/eslint-config [7.2.6](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@7.2.5...@anolilab/eslint-config@7.2.6) (2023-06-28)



### Dependencies

* **@anolilab/semantic-release-preset:** upgraded to 4.0.3

## @anolilab/eslint-config [7.2.5](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@7.2.4...@anolilab/eslint-config@7.2.5) (2023-06-28)


### Bug Fixes

* Update package dependencies versions ([7aec41d](https://github.com/anolilab/javascript-style-guide/commit/7aec41d753081b2cca2f1bb1f7daf1615c6568cb))



### Dependencies

* **@anolilab/package-json-utils:** upgraded to 1.5.1
* **@anolilab/semantic-release-preset:** upgraded to 4.0.2

## @anolilab/eslint-config [7.2.4](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@7.2.3...@anolilab/eslint-config@7.2.4) (2023-06-28)


### Bug Fixes

* Update eslint dependencies and rules ([4d3c015](https://github.com/anolilab/javascript-style-guide/commit/4d3c015ef900a1bf284fbc947795fbf86accbc9c))

## @anolilab/eslint-config [7.2.3](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@7.2.2...@anolilab/eslint-config@7.2.3) (2023-06-27)


### Bug Fixes

* added mjs to the postinstall script ([cc098ed](https://github.com/anolilab/javascript-style-guide/commit/cc098ed5c63efa45562f35e6ebf6f13a68531228))


### Miscellaneous Chores

* **deps:** update eslint ([1209404](https://github.com/anolilab/javascript-style-guide/commit/120940410a500066aa6f4e646a279cc6b801c0f3))
* update readme ([8350799](https://github.com/anolilab/javascript-style-guide/commit/8350799ea6e310d6f6d9af53d333b40e85180984))

## @anolilab/eslint-config [7.2.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@7.2.1...@anolilab/eslint-config@7.2.2) (2023-06-25)


### Bug Fixes

* extended postinstall script file checking ([5f867d7](https://github.com/anolilab/javascript-style-guide/commit/5f867d7b4d3acc9f2af4651b23f8e1a0d206e923))

## @anolilab/eslint-config [7.2.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@7.2.0...@anolilab/eslint-config@7.2.1) (2023-06-25)


### Bug Fixes

* changed eslint-plugin-es to eslint-plugin-es-x ([168c42e](https://github.com/anolilab/javascript-style-guide/commit/168c42ed9b66be6cc0bef3cbceeda1fa7c712424))

## @anolilab/eslint-config [7.2.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@7.1.0...@anolilab/eslint-config@7.2.0) (2023-06-25)


### Features

* added support for etc and @tanstack/eslint-plugin-query ([0b686cc](https://github.com/anolilab/javascript-style-guide/commit/0b686ccb7a2123287fa9b9a0f989f7d35b3b86a3))


### Miscellaneous Chores

* optimized seo of packages ([7331a1d](https://github.com/anolilab/javascript-style-guide/commit/7331a1da817ef2e31d4ec224aff096585a87dd04))

## @anolilab/eslint-config [7.1.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@7.0.1...@anolilab/eslint-config@7.1.0) (2023-06-24)


### Features

* added rules for playwright and storybook ([810f9d9](https://github.com/anolilab/javascript-style-guide/commit/810f9d9c2f2078bad54d6f9fd28acab14d33aac7))


### Bug Fixes

* added missing files to compiler list ([97ac625](https://github.com/anolilab/javascript-style-guide/commit/97ac6253cee8f230f084dcbd6a2680819f9715fa))

## @anolilab/eslint-config [7.0.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@7.0.0...@anolilab/eslint-config@7.0.1) (2023-06-23)



### Dependencies

* **@anolilab/semantic-release-preset:** upgraded to 4.0.1

## @anolilab/eslint-config [7.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@6.1.8...@anolilab/eslint-config@7.0.0) (2023-06-23)


### ⚠ BREAKING CHANGES

* removed commitlint from semantic-releases and added all rules to the new commitlint-config package

Signed-off-by: prisis <d.bannert@anolilab.de>

### Features

* added regexp, optimized linting with added files regex to some rules, fixed the testing-library rules, to work correct ([485ae0c](https://github.com/anolilab/javascript-style-guide/commit/485ae0cdb445b9297c3287ae08910f693b6ac09b))
* removed commitlint from semantic-releases ([ee2cda1](https://github.com/anolilab/javascript-style-guide/commit/ee2cda12d7d8c9f12c3dc2a3a1070babb4b81f5c))
* removed eslint-plugin-optimize-regex, using the unicorn rule for it ([3fea9de](https://github.com/anolilab/javascript-style-guide/commit/3fea9de9fc88713d40dffa66daa8b835210ae3ba))



### Dependencies

* **@anolilab/package-json-utils:** upgraded to 1.5.0
* **@anolilab/semantic-release-preset:** upgraded to 4.0.0

## @anolilab/eslint-config [6.1.8](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@6.1.7...@anolilab/eslint-config@6.1.8) (2023-06-22)


### Bug Fixes

* fixed wrong import, added better plugin login for testing-library ([857d734](https://github.com/anolilab/javascript-style-guide/commit/857d734cead4f1551bc466888d854a9ab6ab0a4a))

## @anolilab/eslint-config [6.1.7](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@6.1.6...@anolilab/eslint-config@6.1.7) (2023-06-22)


### Bug Fixes

* added better log message to the testing-library ([fbcca4d](https://github.com/anolilab/javascript-style-guide/commit/fbcca4de62d5cbffc098de380efd9d7637e9beb0))

## @anolilab/eslint-config [6.1.6](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@6.1.5...@anolilab/eslint-config@6.1.6) (2023-06-22)


### Bug Fixes

* fixed react version finding, added 2 new logger settings ([175c64b](https://github.com/anolilab/javascript-style-guide/commit/175c64bd56e4c1d40d3d3df5d90a45ff14649ec5))



### Dependencies

* **@anolilab/package-json-utils:** upgraded to 1.4.1
* **@anolilab/semantic-release-preset:** upgraded to 3.1.3

## @anolilab/eslint-config [6.1.5](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@6.1.4...@anolilab/eslint-config@6.1.5) (2023-06-22)



### Dependencies

* **@anolilab/package-json-utils:** upgraded to 1.4.0
* **@anolilab/semantic-release-preset:** upgraded to 3.1.2

## @anolilab/eslint-config [6.1.4](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@6.1.3...@anolilab/eslint-config@6.1.4) (2023-06-22)


### Bug Fixes

* fixed loading of you-dont-need-momentjs, split the check to check for moment and moment-timezone separately ([05ebbb7](https://github.com/anolilab/javascript-style-guide/commit/05ebbb70b9e4b498f005b36da7690dc3b68233ec))

## @anolilab/eslint-config [6.1.3](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@6.1.2...@anolilab/eslint-config@6.1.3) (2023-06-22)


### Bug Fixes

* removed extra "}" from react version, fixed plugin loading check, now the dev-dep and dep checking is correct ([3c5daa0](https://github.com/anolilab/javascript-style-guide/commit/3c5daa07c8f4fc793e366ead31c148b9ea760c6c))

## @anolilab/eslint-config [6.1.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@6.1.1...@anolilab/eslint-config@6.1.2) (2023-06-21)


### Bug Fixes

* added info_on_disabling_prettier_conflict_rule to disable the info about found prettier ([88f3748](https://github.com/anolilab/javascript-style-guide/commit/88f37486c3ac66d2571f822685d068be34486692))
* fixed logging of "to disable this message..." ([7b6a225](https://github.com/anolilab/javascript-style-guide/commit/7b6a225a173540bba3a7cd1fca35c764c6626aab))

## @anolilab/eslint-config [6.1.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@6.1.0...@anolilab/eslint-config@6.1.1) (2023-06-21)


### Bug Fixes

* added option to disable the found react jsx-runtime info ([a398383](https://github.com/anolilab/javascript-style-guide/commit/a398383d9b1360bd9021649d706a74023d10eae1))

## @anolilab/eslint-config [6.1.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@6.0.3...@anolilab/eslint-config@6.1.0) (2023-06-18)


### Features

* **eslint-config:** added @html-eslint/eslint-plugin to the html plugin, improved the prettier console log output ([836ab76](https://github.com/anolilab/javascript-style-guide/commit/836ab76c88038713d267e8c3fa8b6182274428fd))

## @anolilab/eslint-config [6.0.3](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@6.0.2...@anolilab/eslint-config@6.0.3) (2023-06-18)


### Bug Fixes

* **eslint-config:** disabling all rules that are crashing with the prettier config, updated the readme with the info ([ab2a954](https://github.com/anolilab/javascript-style-guide/commit/ab2a954f1482dbe36fd941e305e83619bc831569))

## @anolilab/eslint-config [6.0.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@6.0.1...@anolilab/eslint-config@6.0.2) (2023-06-16)


### Bug Fixes

* **eslint-config:** changed func-names to ["error", "as-needed"] to work better with "func-style": ["error", "expression"] ([1d0f5b5](https://github.com/anolilab/javascript-style-guide/commit/1d0f5b560c8d5830f155657a204299f4206dde11))
* **eslint-config:** fixed the behavior of warn_on_unsupported_typescript_version ([635ebec](https://github.com/anolilab/javascript-style-guide/commit/635ebecc6fbfa3a4cbcf45b5e1af168bbc4295be))

## @anolilab/eslint-config [6.0.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@6.0.0...@anolilab/eslint-config@6.0.1) (2023-06-16)


### Bug Fixes

* added missing eslint-import-resolver-typescript ([0dc836b](https://github.com/anolilab/javascript-style-guide/commit/0dc836b6895af6608e95e59978df4ce5a11d40f5))
* **esling-config:** fixed rules for vitest ([34536ed](https://github.com/anolilab/javascript-style-guide/commit/34536ed3bb7906f97cc40d2fdf8a44a6334b5c1e))

## @anolilab/eslint-config [6.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@5.0.10...@anolilab/eslint-config@6.0.0) (2023-06-16)


### ⚠ BREAKING CHANGES

* Changed package to support cjs and mjs, updated depracated and disabled rules

Signed-off-by: prisis <d.bannert@anolilab.de>

* Performance Improvements
* changed eslint-config to a comprehensive eslint code style
* added new rules for ava, antfu ,zod, vitest
* updated depracated and disabled rules
* Added a better readme and adjusted logger output to container more infos
* Added engine rules, rules will be added based on the engine version or tscofnig target
* Moved eslint typescript linting to a new file `typescript-type-checking` to improve eslint speed
* Updated postinstall script to be more adaptive to the environment
* Added @rushstack/eslint-patch

## @anolilab/eslint-config [5.1.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@5.0.10...@anolilab/eslint-config@5.1.0) (2023-06-16)


### Features

* added ava updated readme ([151b373](https://github.com/anolilab/javascript-style-guide/commit/151b37348076fc14f5e33d7654fc7fe95085987d))
* added some antfu rules ([53e7483](https://github.com/anolilab/javascript-style-guide/commit/53e748338de7fd3f28ffab788dbce5a3f180455e))
* changed files to ts ([ec9b148](https://github.com/anolilab/javascript-style-guide/commit/ec9b148fec7d149208826f38cb9136f347d4497a))
* optimized some rules ([31356f8](https://github.com/anolilab/javascript-style-guide/commit/31356f8e461039e234627a55fe609508e20b7f70))
* transformed all files to ts, added new config loader, added better logger info ([00a7a91](https://github.com/anolilab/javascript-style-guide/commit/00a7a912c3dbe3f03690163e4ef6ee3ca42d6028))
* update README.md ([1981a0f](https://github.com/anolilab/javascript-style-guide/commit/1981a0f42ca5ea00cbe8c75c3875c7b46db931f0))

## @anolilab/eslint-config [5.0.10](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@5.0.9...@anolilab/eslint-config@5.0.10) (2023-06-16)


### Bug Fixes

* added missing n in vitest.cofig.* ([16fe216](https://github.com/anolilab/javascript-style-guide/commit/16fe21611b08c6ed61c39ed93277a49ff8967b73))

## @anolilab/eslint-config [5.0.9](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@5.0.8...@anolilab/eslint-config@5.0.9) (2023-06-15)



### Dependencies

* **@anolilab/semantic-release-preset:** upgraded to 3.1.1

## @anolilab/eslint-config [5.0.8](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@5.0.7...@anolilab/eslint-config@5.0.8) (2023-06-11)



### Dependencies

* **@anolilab/semantic-release-preset:** upgraded to 3.1.0

## @anolilab/eslint-config [5.0.7](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@5.0.6...@anolilab/eslint-config@5.0.7) (2023-06-10)



### Dependencies

* **@anolilab/semantic-release-preset:** upgraded to 3.0.0

## @anolilab/eslint-config [5.0.6](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@5.0.5...@anolilab/eslint-config@5.0.6) (2023-06-09)


### Bug Fixes

* found issues ([f810c74](https://github.com/anolilab/javascript-style-guide/commit/f810c740441d4d806bbc175a15f19bb38043c274))

## @anolilab/eslint-config [5.0.5](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@5.0.4...@anolilab/eslint-config@5.0.5) (2023-05-25)



### Dependencies

* **@anolilab/semantic-release-preset:** upgraded to 2.2.1

## @anolilab/eslint-config [5.0.4](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@5.0.3...@anolilab/eslint-config@5.0.4) (2023-05-25)


### Bug Fixes

* changed deprecated eslint-plugin-radar to eslint-plugin-sonarjs ([6452014](https://github.com/anolilab/javascript-style-guide/commit/6452014bd4cdc62a4bfabc91940e5dc29a66d907))

## @anolilab/eslint-config [5.0.3](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@5.0.2...@anolilab/eslint-config@5.0.3) (2023-05-07)


### Bug Fixes

* updated package deps ([34e24a0](https://github.com/anolilab/javascript-style-guide/commit/34e24a097c282f0b032a283225a1d91439b3f08e))

## @anolilab/eslint-config [5.0.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@5.0.1...@anolilab/eslint-config@5.0.2) (2023-01-21)


### Bug Fixes

* **eslint-config:** disabled non-nullable-type-assertion-style and enabled the no-non-null-assertion ([380d16a](https://github.com/anolilab/javascript-style-guide/commit/380d16a02a37b5e9c38f8820e038e6e16e6e7028))

## @anolilab/eslint-config [5.0.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@5.0.0...@anolilab/eslint-config@5.0.1) (2023-01-21)


### Bug Fixes

* **eslint-config:** disabled the @typescript-eslint/no-non-null-assertion ([c0337f3](https://github.com/anolilab/javascript-style-guide/commit/c0337f3d90db9649c1bc92d20296cf4e078a88bd))

## @anolilab/eslint-config [5.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@4.1.1...@anolilab/eslint-config@5.0.0) (2023-01-14)


### ⚠ BREAKING CHANGES

* **eslint-config:** Added new strict rules for typescript, for better code

### Features

* **eslint-config:** added strict rules ([d9bb441](https://github.com/anolilab/javascript-style-guide/commit/d9bb44105e150900d6d8d5099a20d0fa8f217e0d))

## @anolilab/eslint-config [4.1.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@4.1.0...@anolilab/eslint-config@4.1.1) (2022-10-25)


### Bug Fixes

* removed "sort-keys-fix/sort-keys-fix" from yaml config ([1375112](https://github.com/anolilab/javascript-style-guide/commit/137511233a916a3855408f4abeab545b49e846bf))

## @anolilab/eslint-config [4.1.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@4.0.9...@anolilab/eslint-config@4.1.0) (2022-10-24)


### Features

* updated deps and start using node postfix for node libs added new rules for toml, jsonc, yml ([2ff3a71](https://github.com/anolilab/javascript-style-guide/commit/2ff3a7144aedcf8bbd11280fd444deb53c723698))

## @anolilab/eslint-config [4.0.9](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@4.0.8...@anolilab/eslint-config@4.0.9) (2022-07-16)


### Bug Fixes

* upgraded deps ([6e4b5bc](https://github.com/anolilab/javascript-style-guide/commit/6e4b5bce0599c987a93b9a65c0bf6cc7c90a3ed3))

## @anolilab/eslint-config [4.0.8](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@4.0.7...@anolilab/eslint-config@4.0.8) (2022-06-04)


### Bug Fixes

* added more files to import/no-extraneous-dependencies ([77ca58e](https://github.com/anolilab/javascript-style-guide/commit/77ca58eec80e58e384ae7780278b96dcf164fb4c))

### @anolilab/eslint-config [4.0.7](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@4.0.6...@anolilab/eslint-config@4.0.7) (2022-05-25)


### Bug Fixes

* fixed wrong list of loading plugins, the React resolving and loading console log twice ([775e811](https://github.com/anolilab/javascript-style-guide/commit/775e81157ae141fe46f8b6ae11b1bdb298d24231))
* fixed wrong list of loading plugins, the React resolving and loading console log twice ([8e40a98](https://github.com/anolilab/javascript-style-guide/commit/8e40a98e686182620f73e1bd3d6f0e52d40298fd))

### @anolilab/eslint-config [4.0.6](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@4.0.5...@anolilab/eslint-config@4.0.6) (2022-05-18)


### Bug Fixes

* updated eslintrc content in postinstall script ([2512937](https://github.com/anolilab/javascript-style-guide/commit/251293744e7404635f57057e4fec101b279072f9))

### @anolilab/eslint-config [4.0.5](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@4.0.4...@anolilab/eslint-config@4.0.5) (2022-05-17)


### Bug Fixes

* don't call the testing-library.cjs logger twice ([89d8f1a](https://github.com/anolilab/javascript-style-guide/commit/89d8f1a992e3ad140b242bff6b28c04ea55007d6))

### @anolilab/eslint-config [4.0.4](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@4.0.3...@anolilab/eslint-config@4.0.4) (2022-05-17)


### Bug Fixes

* fixed more found issues with the config loading ([f8042c9](https://github.com/anolilab/javascript-style-guide/commit/f8042c91c6b8bfc3b009e014fb34e978c6c64b32))

### @anolilab/eslint-config [4.0.3](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@4.0.2...@anolilab/eslint-config@4.0.3) (2022-05-16)


### Bug Fixes

* fixed wrong name of plugin file ([aa97e40](https://github.com/anolilab/javascript-style-guide/commit/aa97e40d310434f22f112e314ca8e50aba24409c))

### @anolilab/eslint-config [4.0.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@4.0.1...@anolilab/eslint-config@4.0.2) (2022-05-13)


### Bug Fixes

* fixed wrong dep name of a11y ([4031a25](https://github.com/anolilab/javascript-style-guide/commit/4031a25528293f072a8c6bce7177dc784b34d911))

### @anolilab/eslint-config [4.0.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@4.0.0...@anolilab/eslint-config@4.0.1) (2022-05-11)


### Bug Fixes

* fixed wrong peerDependencies on eslint ([a9e7813](https://github.com/anolilab/javascript-style-guide/commit/a9e7813756af431e2144ef945011ed5d70d63681))

## @anolilab/eslint-config [4.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@3.0.2...@anolilab/eslint-config@4.0.0) (2022-05-11)


### ⚠ BREAKING CHANGES

* upgraded package to use eslint v8

Signed-off-by: prisis <d.bannert@anolilab.de>

### Performance Improvements

* upgraded deps and eslint to v8.15 ([94b5859](https://github.com/anolilab/javascript-style-guide/commit/94b585943f729715ddef0b1c2dffe9116c11d626))

### @anolilab/eslint-config [3.0.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@3.0.1...@anolilab/eslint-config@3.0.2) (2022-05-06)


### Bug Fixes

* **deps:** update dependency @rushstack/eslint-plugin-security to ^0.3.0 ([64f535a](https://github.com/anolilab/javascript-style-guide/commit/64f535abf3aff65debe308ce0d7e88cef163b3d5))
* **deps:** update dependency eslint-plugin-compat to v4 ([1ae1931](https://github.com/anolilab/javascript-style-guide/commit/1ae193194cb7d9f7bf9f8fdbf626d40056eb1ad2))
* **deps:** update dependency eslint-plugin-promise to v6 ([913a0bb](https://github.com/anolilab/javascript-style-guide/commit/913a0bb6328a601c5e3243b0ef88f77c050d53c7))
* **deps:** upgraded deps in all packages ([091353c](https://github.com/anolilab/javascript-style-guide/commit/091353cdd01a0bb3d0e48da9266a6a2978283e2b))
* fixed eslint config loading of react plugins ([56bc9ce](https://github.com/anolilab/javascript-style-guide/commit/56bc9ce9de8e7fd16d81e7710cdeddc7218b03da))

### @anolilab/eslint-config [3.0.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@3.0.0...@anolilab/eslint-config@3.0.1) (2022-02-15)


### Bug Fixes

* **deps:** updated all dependencies (non-major) ([6a4e889](https://github.com/anolilab/javascript-style-guide/commit/6a4e889bcdab9d11755b61850e7d24f9f4a0733f))

## @anolilab/eslint-config [3.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@2.2.0...@anolilab/eslint-config@3.0.0) (2022-02-15)


### ⚠ BREAKING CHANGES

* remove old node version from our supported versions

Signed-off-by: prisis <d.bannert@anolilab.de>

### Bug Fixes

* fixed wrong version on peer dependencies ([fc28d8b](https://github.com/anolilab/javascript-style-guide/commit/fc28d8b990bea3004283dfb37a249d0ffe3e476f))
* markdown lint ([24059d4](https://github.com/anolilab/javascript-style-guide/commit/24059d41ca682ca21b39ad7f6dff594be734329d))


### Performance Improvements

* support for v12, v14 was removed from our supported versions of node ([83d6a80](https://github.com/anolilab/javascript-style-guide/commit/83d6a8058ed7791135aff03d4cd734327bb1b694))

## @anolilab/eslint-config [2.2.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@2.1.8...@anolilab/eslint-config@2.2.0) (2021-10-26)


### Features

* updated ([642c2d5](https://github.com/anolilab/javascript-style-guide/commit/642c2d57a0f667bb9dbfd792210b97b8122a6595))

### @anolilab/eslint-config [2.1.8](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@2.1.7...@anolilab/eslint-config@2.1.8) (2021-09-13)


### Bug Fixes

* **deps:** update dependency eslint-plugin-unicorn to v36 ([caa30c3](https://github.com/anolilab/javascript-style-guide/commit/caa30c336ab9e2e7f78cf2fc5b74321fe0399e33))

### @anolilab/eslint-config [2.1.7](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@2.1.6...@anolilab/eslint-config@2.1.7) (2021-09-03)


### Bug Fixes

* fixed wrong name in eslint-config redux is now react-redux ([609fd83](https://github.com/anolilab/javascript-style-guide/commit/609fd83fa2155ee1ad5e01cf71f76d750d414fa8))

### @anolilab/eslint-config [2.1.6](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@2.1.5...@anolilab/eslint-config@2.1.6) (2021-09-02)


### Bug Fixes

* added funding to the package ([f90d18f](https://github.com/anolilab/javascript-style-guide/commit/f90d18f8347a4bdc395b1740c85ac74a4072297c))

### @anolilab/eslint-config [2.1.5](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@2.1.4...@anolilab/eslint-config@2.1.5) (2021-09-02)


### Bug Fixes

* fixed release flow in all packages ([8c5ec13](https://github.com/anolilab/javascript-style-guide/commit/8c5ec1341e11ccf48d8d3e8f8808fb162d062d97))

### @anolilab/eslint-config [2.1.4](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@2.1.3...@anolilab/eslint-config@2.1.4) (2021-08-17)


### Bug Fixes

* upgraded deps ([cfe8307](https://github.com/anolilab/javascript-style-guide/commit/cfe830784d046a3c95809805df98a0d52fed148a))

### @anolilab/eslint-config [2.1.3](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@2.1.2...@anolilab/eslint-config@2.1.3) (2021-07-30)


### Bug Fixes

* added check based node version for unicorn/prefer-node-protocol ([72bafb2](https://github.com/anolilab/javascript-style-guide/commit/72bafb2a6f1fea9a0e5e7db9fd6a0b1426f7575a))

### @anolilab/eslint-config [2.1.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@2.1.1...@anolilab/eslint-config@2.1.2) (2021-07-21)


### Bug Fixes

* **deps:** upgraded dependencies ([fa697d0](https://github.com/anolilab/javascript-style-guide/commit/fa697d09930c04b9c2ef2612b8940dba36a452c5))

### @anolilab/eslint-config [2.1.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@2.1.0...@anolilab/eslint-config@2.1.1) (2021-06-09)


### Bug Fixes

* fixed wrong value for react/no-unused-prop-types ([d65f8bf](https://github.com/anolilab/javascript-style-guide/commit/d65f8bfc19789253f51c75fb79f3071d537cbe76))

## @anolilab/eslint-config [2.1.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@2.0.10...@anolilab/eslint-config@2.1.0) (2021-06-09)


### Features

* upgraded yarn to v2.4.2 ([b3336fc](https://github.com/anolilab/javascript-style-guide/commit/b3336fc9b6ee37744bd177a96eb0f147a6b7d4d7))


### Bug Fixes

* **deps:** update dependency eslint-plugin-unicorn to v32 ([be9342b](https://github.com/anolilab/javascript-style-guide/commit/be9342bc45d10907dbe8bd09a4c34d0ef4feff5e))

### @anolilab/eslint-config [2.0.10](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@2.0.9...@anolilab/eslint-config@2.0.10) (2021-05-07)


### Bug Fixes

* changed quotes from single to double ([57f592d](https://github.com/anolilab/javascript-style-guide/commit/57f592d4a88640a3a8e7645d12bb00f659c3a97d))

### @anolilab/eslint-config [2.0.9](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@2.0.8...@anolilab/eslint-config@2.0.9) (2021-05-07)


### Bug Fixes

* changed max-len to 120, same as prettier ([f808a2f](https://github.com/anolilab/javascript-style-guide/commit/f808a2fc7433e837643f0c6dad77430ad33a5b8d))

### @anolilab/eslint-config [2.0.8](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@2.0.7...@anolilab/eslint-config@2.0.8) (2021-05-07)


### Bug Fixes

* fixed missing compat, moved jsdoc to dev ([4bb37a6](https://github.com/anolilab/javascript-style-guide/commit/4bb37a600b34aa8e0877267ca7eacf2745a01b46))
* removed eslint-plugin-typescript from dev devDependencies ([b8b035b](https://github.com/anolilab/javascript-style-guide/commit/b8b035b167a4bddd42bc839301eebb9c7bdea7c5))

### @anolilab/eslint-config [2.0.7](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@2.0.6...@anolilab/eslint-config@2.0.7) (2021-05-07)


### Bug Fixes

* fixed has dep check on react for typescript ([76506a7](https://github.com/anolilab/javascript-style-guide/commit/76506a776382e257057a498e94a88ecea125db24))

### @anolilab/eslint-config [2.0.6](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@2.0.5...@anolilab/eslint-config@2.0.6) (2021-05-07)


### Bug Fixes

* fixed missing plugin imports ([00f8208](https://github.com/anolilab/javascript-style-guide/commit/00f8208aaef62d2a5e59c2145c0bb039dd2f5457))

### @anolilab/eslint-config [2.0.5](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@2.0.4...@anolilab/eslint-config@2.0.5) (2021-05-04)


### Bug Fixes

* fixed files resolution part 2 ([afe045a](https://github.com/anolilab/javascript-style-guide/commit/afe045a74e90bf8bded8051e98ad30bb34e00bfa))

### @anolilab/eslint-config [2.0.4](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@2.0.3...@anolilab/eslint-config@2.0.4) (2021-05-04)


### Bug Fixes

* fixed files resolution ([9f90225](https://github.com/anolilab/javascript-style-guide/commit/9f90225f4311fee59886e48a76305f8f83972dd9))

### @anolilab/eslint-config [2.0.3](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@2.0.2...@anolilab/eslint-config@2.0.3) (2021-05-04)


### Bug Fixes

* moved es-lint config back to common modules ([136370f](https://github.com/anolilab/javascript-style-guide/commit/136370ff41a02aebb8869792326959da28f70145))

### @anolilab/eslint-config [2.0.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@2.0.1...@anolilab/eslint-config@2.0.2) (2021-05-04)


### Bug Fixes

* **deps:** update dependency eslint-plugin-unicorn to v31 ([a583d48](https://github.com/anolilab/javascript-style-guide/commit/a583d4874e05e0de0271f18c348bc499b6790257))

### @anolilab/eslint-config [2.0.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@2.0.0...@anolilab/eslint-config@2.0.1) (2021-04-20)


### Bug Fixes

* added missing exit code to process.exit ([a94e9ed](https://github.com/anolilab/javascript-style-guide/commit/a94e9edfae21dbf9219c1c709d5aba95f9910d68))

## @anolilab/eslint-config [2.0.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@1.1.6...@anolilab/eslint-config@2.0.0) (2021-04-19)


### ⚠ BREAKING CHANGES

* upgraded node version to v12 and es modules

### Features

* added more tests ([0535ce4](https://github.com/anolilab/javascript-style-guide/commit/0535ce477766e80286e7f6aecf10bae33b5be594))

### @anolilab/eslint-config [1.1.6](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@1.1.5...@anolilab/eslint-config@1.1.6) (2021-04-17)


### Bug Fixes

* fixed missing plugin call of unicorn ([ae7bab6](https://github.com/anolilab/javascript-style-guide/commit/ae7bab624fd0ff53c6e9b222b512da94e00aa293))

### @anolilab/eslint-config [1.1.5](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@1.1.4...@anolilab/eslint-config@1.1.5) (2021-04-14)


### Bug Fixes

* added missing root key to the eslint config ([024a8c2](https://github.com/anolilab/javascript-style-guide/commit/024a8c2ad3a3025f561b3bbc7ca291bc99536625))

### @anolilab/eslint-config [1.1.4](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@1.1.3...@anolilab/eslint-config@1.1.4) (2021-04-13)


### Bug Fixes

* **deps:** update dependency eslint-plugin-promise to v5 ([4b0a156](https://github.com/anolilab/javascript-style-guide/commit/4b0a156b1730c7b581b5900df1cb3e12de2dea90))

### @anolilab/eslint-config [1.1.3](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@1.1.2...@anolilab/eslint-config@1.1.3) (2021-02-22)


### Bug Fixes

* removed putout ([e238e09](https://github.com/anolilab/javascript-style-guide/commit/e238e090a23a2d47995b264450dd224267d77978))

### @anolilab/eslint-config [1.1.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@1.1.1...@anolilab/eslint-config@1.1.2) (2021-02-19)


### Bug Fixes

* disable ignoreExports in import.cjs ([dc680fb](https://github.com/anolilab/javascript-style-guide/commit/dc680fb433b7e04c66343a20740a60b07efa29ef))

### @anolilab/eslint-config [1.1.1](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@1.1.0...@anolilab/eslint-config@1.1.1) (2021-02-19)


### Bug Fixes

* fixed wrong import use in typescript.cjs ([a45fd58](https://github.com/anolilab/javascript-style-guide/commit/a45fd58bdce315a551daf7ef4e9c98276669107f))

## @anolilab/eslint-config [1.1.0](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@1.0.2...@anolilab/eslint-config@1.1.0) (2021-02-17)


### Features

* added test workflow and a simple test for eslint ([cde32ed](https://github.com/anolilab/javascript-style-guide/commit/cde32edb18b3637d6c2562744e724028007b72c6))

### @anolilab/eslint-config [1.0.2](https://github.com/anolilab/javascript-style-guide/compare/@anolilab/eslint-config@1.0.1...@anolilab/eslint-config@1.0.2) (2021-02-15)


### Bug Fixes

* **deps:** update dependency eslint-plugin-markdown to v2 ([f7fcbba](https://github.com/anolilab/javascript-style-guide/commit/f7fcbba74064d8b3e0628f08a482822bd2da55c1))
