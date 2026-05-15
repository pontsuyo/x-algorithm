# X Algorithm Architecture

```mermaid
flowchart TD
    REQ([ユーザーリクエスト]) --> HM

    subgraph HM["🏠 Home Mixer（オーケストレーション）"]
        direction TB

        subgraph QH["① クエリハイドレーション"]
            QH1[エンゲージメント履歴]
            QH2[フォロー一覧・ユーザー特徴]
        end

        subgraph SRC["② 候補取得"]
            direction LR
            subgraph TH["⚡ Thunder（Rust）"]
                K[Kafka] -->|post create/delete| PS[インメモリ投稿ストア]
                PS --> IN[インネットワーク候補\nフォロー中ユーザーの投稿]
            end
            subgraph PH["🐦 Phoenix（Python）"]
                subgraph RET["検索モデル（Two-Tower）"]
                    UT[User Tower\nユーザー埋め込み]
                    CT[Candidate Tower\n投稿埋め込み]
                    UT & CT -->|dot product| SS[類似度検索]
                end
                SS --> OON[アウトオブネットワーク候補\nグローバルコーパスから発見]
            end
        end

        subgraph HYD["③ ハイドレーション"]
            H1[投稿メタデータ]
            H2[著者情報]
            H3[メディア・動画情報]
            H4[エンゲージメント数など]
        end

        subgraph FLT1["④ フィルタリング（スコアリング前）"]
            F1[重複除去]
            F2[古い投稿除去]
            F3[自分の投稿除去]
            F4[ブロック・ミュートアカウント除去]
            F5[ミュートキーワード除去]
            F6[既読・既配信投稿除去]
        end

        subgraph SCR["⑤ スコアリング"]
            direction TB
            subgraph RANK["ランキングモデル（Grok Transformer）"]
                UA[ユーザーコンテキスト\nエンゲージメント履歴]
                CA[候補投稿]
                UA & CA --> TR[Transformer\n候補隔離アテンション]
                TR --> PRED["確率予測\nP(like) P(reply) P(repost)\nP(click) P(share) P(dwell)\nP(block) P(mute) P(report) ..."]
            end
            PRED --> WS["加重スコア\nScore = Σ weight_i × P(action_i)"]
            WS --> DS[著者多様性スコア補正]
            DS --> OS[OONスコア補正]
        end

        subgraph SEL["⑥ 選択"]
            TOP[スコア降順ソート → 上位K件]
        end

        subgraph FLT2["⑦ フィルタリング（選択後）"]
            F7[削除・スパム・暴力コンテンツ除去]
            F8[会話スレッド重複除去]
        end

        QH --> SRC
        SRC --> HYD
        IN & OON --> HYD
        HYD --> FLT1
        FLT1 --> SCR
        SCR --> SEL
        SEL --> FLT2
    end

    subgraph GX["🧠 Grox（コンテンツ理解）"]
        G1[スパム検出]
        G2[カテゴリ分類]
        G3[PTOSポリシー適用]
    end

    FLT2 --> RES([ランク済みフィードを返却])
    GX -.->|コンテンツシグナル| HYD

    style HM fill:#1a1a2e,stroke:#4a90e2,color:#fff
    style TH fill:#16213e,stroke:#e94560,color:#fff
    style PH fill:#16213e,stroke:#0f3460,color:#fff
    style GX fill:#1a1a2e,stroke:#7b2d8b,color:#fff
    style QH fill:#0f3460,stroke:#4a90e2,color:#fff
    style SRC fill:#0f3460,stroke:#4a90e2,color:#fff
    style HYD fill:#0f3460,stroke:#4a90e2,color:#fff
    style FLT1 fill:#0f3460,stroke:#e94560,color:#fff
    style SCR fill:#0f3460,stroke:#4a90e2,color:#fff
    style SEL fill:#0f3460,stroke:#4a90e2,color:#fff
    style FLT2 fill:#0f3460,stroke:#e94560,color:#fff
    style RET fill:#1a1a2e,stroke:#0f3460,color:#fff
    style RANK fill:#1a1a2e,stroke:#0f3460,color:#fff
    style REQ fill:#e94560,stroke:#fff,color:#fff
    style RES fill:#4a90e2,stroke:#fff,color:#fff
```
