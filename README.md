# 消費税法 理論マインドマップ（AI共通 更新・GitHub公開手順）

Gemini（Antigravity）・Claude Code・ChatGPT（Codex）のどのAIでも、「GitHubに理論のマインドマップをアップして」「〇〇のマインドマップを作ってアップして」と依頼されたら、この手順どおりに更新・プッシュする。

- **GitHubリポジトリ**：`https://github.com/Oharu-AI/shohizei-theory-mindmap`（ブランチ：`main`）
- **公開URL（GitHub Pages）**：`https://oharu-ai.github.io/shohizei-theory-mindmap/`
- **ローカル正本フォルダ**：`/Users/oharu/haru-ai-workspace/projects/消費税法勉強/output/mindmap/`

---

## 更新の4ステップ

### 1. マインドマップに含める内容を確認する
- 冒頭のストーリー3点：
  1. `what`：どういう話か
  2. `whoWhenHow`：誰が・どんな状態のとき・どう扱うか
  3. `why`：何のためにあるのか（目的・趣旨）
- 各項目の具体例・ポイント
- **必須ルール**：その会話で本人から出た質問・疑問点と回答を、該当する項目の子ノードとして必ず入れる（`tone: "qa"`、`label` は `★質問：...` で始める）。

### 2. 個別Markdownを作成・更新する
- ファイル名：`output/mindmap/<論点番号>_<タイトル>.md`（例：`1-3_非課税.md`）
- 構成：`1-3_非課税.md` に合わせて「全体像」「Mermaid図（`flowchart LR`）」「質問で深掘りしたポイント（Q&Aメモ）」を記載する。

### 3. `output/mindmap/index.html` の `MINDMAPS` に追加・更新する
`index.html` 内の `const MINDMAPS = { ... };` に、論点番号（例：`"1-1"`）をキーとして追加する。追加すると表紙（全51題一覧）で自動的に**青字リンク**になり、右上の「作成済 ○ / 51」が自動で増える。

```js
"1-1": {
  title: "1-1 課税の対象",
  updated: "YYYY-MM-DD",
  story: {
    what: "どういう話か",
    whoWhenHow: "誰が・どんな状態のとき・どう扱うか",
    why: "何のためにあるのか（目的）"
  },
  tree: {
    label: "1-1 課税の対象",
    sub: "一言まとめ",
    tone: "root",
    children: [
      {
        label: "大項目",
        sub: "補足",
        tone: "a", // 任意: "a"(緑) / "b"(紫) / "imp"(橙) / "qa"(黄・質問メモ)
        children: [
          {
            label: "小項目",
            sub: "具体例など",
            children: [
              {
                label: "★質問：本人から出た疑問",
                sub: "回答の要点",
                tone: "qa"
              }
            ]
          }
        ]
      }
    ]
  }
}
```

※本人から「〇〇を覚えた」と報告があり、初期状態に反映したい場合は、`index.html` 内の `DEFAULT_MEMORIZED` 配列にも論点番号を追加してよい。

### 4. GitHubへコミット＆プッシュする
`output/mindmap/` は独立したGitリポジトリになっている。以下を実行すれば GitHub Pages（`https://oharu-ai.github.io/shohizei-theory-mindmap/`）へ自動反映される。

```bash
git -C /Users/oharu/haru-ai-workspace/projects/消費税法勉強/output/mindmap add .
git -C /Users/oharu/haru-ai-workspace/projects/消費税法勉強/output/mindmap commit -m "Add/Update <論点番号> <タイトル> mindmap"
git -C /Users/oharu/haru-ai-workspace/projects/消費税法勉強/output/mindmap push origin main
```

完了後、公開URL（`https://oharu-ai.github.io/shohizei-theory-mindmap/`）と追加・更新した論点を本人へ報告する。
