# 🩺 依存関係ヘルスレポート

> 🍌 **鏡音レン**: ちゃんと確認したから！後でレポート見てくれよな！🍌

**実行日時**: 2026/12/05 08:06:54 JST

---

## 📦 npm outdated

```
Package                          Current   Wanted   Latest  Location                                      Depended by
@babel/plugin-transform-runtime  7.29.17  7.29.17    8.1.5  node_modules/@babel/plugin-transform-runtime  Untitled
@babel/runtime                   7.29.17  7.29.17    8.1.5  node_modules/@babel/runtime                   Untitled
@eslint/compat                     1.4.1    1.4.1    2.1.1  node_modules/@eslint/compat                   Untitled
@eslint/js                        9.39.5   9.39.5   10.0.1  node_modules/@eslint/js                       Untitled
@rollup/plugin-babel               6.1.0    6.1.0    7.2.0  node_modules/@rollup/plugin-babel             Untitled
@rollup/plugin-typescript         11.1.6   11.1.6   12.3.1  node_modules/@rollup/plugin-typescript        Untitled
@storybook/addon-docs            10.6.10  10.6.10   11.0.2  node_modules/@storybook/addon-docs            Untitled
@storybook/addon-onboarding       10.2.8   10.2.8   11.0.2  node_modules/@storybook/addon-onboarding      Untitled
@storybook/react-vite            10.6.10  10.6.10   11.0.2  node_modules/@storybook/react-vite            Untitled
@testing-library/jest-dom          6.9.1    6.9.1    8.0.0  node_modules/@testing-library/jest-dom        Untitled
@types/node                      25.9.12  25.9.12  26.6.11  node_modules/@types/node                      Untitled
@vitest/coverage-v8               4.1.12   4.1.12    5.1.2  node_modules/@vitest/coverage-v8              Untitled
eslint                            9.39.5   9.39.5  10.16.0  node_modules/eslint                           Untitled
eslint-plugin-storybook          10.6.10  10.6.10   11.0.2  node_modules/eslint-plugin-storybook          Untitled
fast-check                        3.23.2   3.23.2   4.11.0  node_modules/fast-check                       Untitled
framer-motion                    12.43.0  12.43.0   15.0.1  node_modules/framer-motion                    Untitled
jsdom                             29.1.1   29.1.1   31.0.1  node_modules/jsdom                            Untitled
storybook                        10.6.10  10.6.10   11.0.2  node_modules/storybook                        Untitled
swiper                            12.2.0   12.2.0   14.5.0  node_modules/swiper                           Untitled
typescript                         6.0.3    6.0.3    7.0.2  node_modules/typescript                       Untitled
vite                               6.4.6    6.4.6    8.4.1  node_modules/vite                             Untitled
vitest                            4.1.12   4.1.12    5.1.2  node_modules/vitest                           Untitled
```

---

## 🔒 npm audit

```
合計 2 件の脆弱性が検出されました

critical : 0
high     : 0
moderate : 2
low      : 0
info     : 0

----------------------------------------

■ glob [MODERATE]
  影響バージョン: 9.0.0 - 14.0.5
  Glob : `ignore` patterns lack the braceExpandMax limit applied to `pattern`
  https://github.com/advisories/GHSA-qxr8-q827-836c
  修正: npm audit fix で対応可能

■ minimatch [MODERATE]
  影響バージョン: 7.0.0 - 11.0.7
  minimatch has potential denial of service via globparts amplification
  https://github.com/advisories/GHSA-g3hv-75wg-m249
  minimatch: minimatch.escape() output matches more or less than the literal input
  https://github.com/advisories/GHSA-c859-jr93-m5j4
  修正: npm audit fix で対応可能
```
