# dept: 197

依存ライブラリが最新版からどれだけ遅れているか。最新版までに出たリリースを major / minor / patch に分けて数え、重みを掛けて足したもの([スコアの定義](https://github.com/shiroinock/dept#スコアの定義))。

- 合計 **197** = major 2 × 30 + minor 13 × 3 + patch 98 × 1
- 11 / 13 パッケージが遅れている、7.6 libyears
- ロックファイル:`./pnpm-lock.yaml`

| SCORE | PACKAGE | CURRENT | LATEST | MAJ | MIN | PAT | LIBYEAR | KIND |
| ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- |
| 41 | `vitest` | 4.1.11 | 5.1.2 | 1 | 1 | 8 | 0.3 | dev |
| 38 | `@biomejs/biome` | 2.4.9 | 2.6.10 | 0 | 2 | 32 | 0.7 | dev |
| 30 | `@testing-library/jest-dom` | 7.0.1 | 8.0.0 | 1 | 0 | 0 | 0.3 | dev |
| 23 | `vite` | 8.1.6 | 8.4.1 | 0 | 3 | 14 | 0.2 | dev |
| 17 | `@vitejs/plugin-react` | 6.0.1 | 6.3.1 | 0 | 3 | 8 | 0.7 | dev |
| 12 | `@testing-library/user-event` | 14.6.1 | 14.6.14 | 0 | 0 | 12 | 1.9 | dev |
| 10 | `@types/react` | 19.2.14 | 19.3.3 | 0 | 1 | 7 | 0.8 | dev |
| 9 | `react` | 19.2.4 | 19.3.1 | 0 | 1 | 6 | 0.7 | prod |
| 9 | `react-dom` | 19.2.4 | 19.3.1 | 0 | 1 | 6 | 0.7 | prod |
| 7 | `@types/react-dom` | 19.2.3 | 19.3.0 | 0 | 1 | 4 | 0.8 | dev |
| 1 | `@testing-library/react` | 16.3.2 | 16.3.3 | 0 | 0 | 1 | 0.6 | dev |

<details>
<summary>最新の依存(2 件)</summary>

| PACKAGE | VERSION | KIND |
| --- | --- | --- |
| `jsdom` | 31.0.1 | dev |
| `typescript` | 7.0.2 | dev |

</details>

---

[dept](https://github.com/shiroinock/dept) で作成
