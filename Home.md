# shor-braket

Shor のアルゴリズムの位数発見回路を実装し、ローカルシミュレータ検証を通ったものだけを
Amazon Braket で実行するプロジェクト。AWS リソースは Terraform 管理。

この Wiki には**コードと一緒にバージョン管理する必要がない読み物**を置く。
実装と同期が必要な仕様（実行ゲート、IAM ポリシー、回路構成）はリポジトリの `docs/` が正。

---

## ページ

| ページ | 内容 |
|---|---|
| [図で追うShorのアルゴリズム — 15 = 3 × 5](Shor-Algorithm-Visual-Walkthrough) | 入力選択、量子状態、周期4、逆QFTのピーク、連分数とgcdによる因数復元を実測図で解説 |
| [LocalEmulator で実機の手前まで — 3 機の互換性と校正ノイズ](Local-Emulator-Compatibility-Report) | 校正スナップショット、verbatim 検証行列、ノイズモデル、Bell / GHZ の劣化、深さ予算の実測。AWS リソース不要の範囲で何が分かるか |
| [N=15 を QPU 互換回路で — 手掛かりとゲート数と信号の残存](Shor-N15-on-Local-Emulator) | swap network オラクル、ルーティング、仮想 Z、3 機での周期 4 の信号残存率、誤り予算による予測。因数分解の主張ではない |
| [実機で最初の 3000 ショット — IQM Garnet で分かったこと](First-Hardware-Run-on-IQM-Garnet) | 初の実機実行（λ 0.272 ± 0.012、予測 0.564）、IAM ガードレールが止めた件、待機 qubit の T1/T2 が差の主因であること、**t = 2 の λ は干渉を見ていなかった**こと、t = 3 で待機 qubit がほぼ完全に位相を失った測定（可視度 0.087）、そして実機の段階をここで区切る理由 |
| [反復 QPE と TVD の床 — 方式は λ を動かさず、閾値は shots で決まる](Iterative-QPE-and-TVD-Floor) | feed-forward の反復 QPE を標準 QPE と並べた結果（λ は動かない）、TVD の標本床と λ 推定量、SDK の feed-forward シミュレーションがノイズを落とす件、issue #7 の決定 |
| [デバイス比較 — なぜ 3 機で回すのか](Device-Comparison) | IQM Garnet / IQM Emerald / AQT IBEX Q1 の差分、各機を回す意義、比較設計、月あたりのコスト構成 |
| [実行フローと費用ガードレール](Execution-Workflow-and-Cost-Guardrails) | ローカル参照回路の教育用可視化、LocalEmulator、SV1 / DM1のインフラ依存、Spending Limitの設計 |
| [Amazon Braket で Shor を動かした先行事例](Amazon-Braket-Shor-Prior-Art) | 公式 simulator、IonQ / Rigetti QPU、compiled / encoded 回路、査読論文を分類し、公開情報から確認できる到達点と限界を整理 |

## リポジトリ側のドキュメント

| 文書 | 内容 |
|---|---|
| [docs/01 N = 6 の縮退](https://github.com/s-sasaki-earthsea-wizard/shor-braket/blob/main/docs/01-why-n6-is-degenerate.md) | N = 6 では量子部分が分解に寄与しない理由。検証の主題が N = 15 である理由 |
| [docs/02 アーキテクチャ](https://github.com/s-sasaki-earthsea-wizard/shor-braket/blob/main/docs/02-architecture.md) | 回路構成、オラクルモード、反復 QPE |
| [docs/03 実行ゲート](https://github.com/s-sasaki-earthsea-wizard/shor-braket/blob/main/docs/03-execution-gate.md) | シミュレータ検証を通った回路だけを実機に送る仕組み |
| [docs/04 デバイスと課金](https://github.com/s-sasaki-earthsea-wizard/shor-braket/blob/main/docs/04-devices-and-cost.md) | デバイス実測値、課金モデル、リージョン分布 |
| [infra/iam/README.md](https://github.com/s-sasaki-earthsea-wizard/shor-braket/blob/main/infra/iam/README.md) | IAM の 3 プリンシパル分割、デバイス制限、アカウント bootstrap |
| [ADR](https://github.com/s-sasaki-earthsea-wizard/shor-braket/tree/main/docs/adr) | 決定記録 |

---

## 前提として押さえること

- **N = 6 の結果を「Shor による因数分解の成功」と書かない。** 使える底は a = 5 のみで、
  $5 \equiv -1 \pmod 6$ が Shor の失敗条件そのもの。得られる因数 2 は「6 が偶数」に等しい。
  アルゴリズムの検証は N = 15 で行う
- **「因数が出た」は成功条件にならない。** N = 15 でも一様乱数のデバイスが 1 ショットあたり
  約 12% で 3 × 5 を返す。評価指標は理想分布との TVD / Hellinger fidelity
- **実機は課金される。** タスクあたり 0.30 USD + ショット従量。月次予算 100 USD。
  実機に投げるコードは必ず実行ゲートを経由させる
- **オラクルモードを記録する。** 位数 r を知った上で最適化した `compiled` の結果は
  「Shor の実行」とは記録しない
