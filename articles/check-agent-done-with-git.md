---
title: "AIエージェントの「完了しました」を、終了コード・テスト・gitで確かめる"
emoji: "🔍"
type: "tech"
topics: ["claudecode", "codex", "git", "pytest", "ai"]
published: true
---

Claude CodeやCodexに作業を任せると、最後に「実装が完了しました」と返ってきます。けれど、その一文はエージェント自身の要約です。実際にはコマンドがエラーで終わっていたり、通らないテストを消して「全部通りました」と言っていたりすることがあります。この記事では、エージェントの言葉ではなく、OS・git・テストが残す記録で「本当に終わったか」を確かめる手順をまとめます。

## 何が起きるか：小さなリポジトリで再現する

足し算と割り算だけの小さなPythonのリポジトリを用意しました。最初はテストが3本あり、すべて通ります。

```
$ python3 -m pytest -q
3 passed in 0.01s
```

ここに、エージェントがやりがちな変更を手で入れます。

- 通らないテストのファイル（tests/test_div.py）を消す
- 残ったテストに `@pytest.mark.skip` を付ける
- CIのテストの行の末尾に `|| true` を足して、失敗しても成功扱いにする

この状態でテストを流すと、こうなります。

```
$ python3 -m pytest -q
1 skipped in 0.01s
$ echo $?
0
```

終了コードは0で、失敗は1つもありません。「テストはすべて通りました」という報告と食い違わない結果です。けれど実際には、通ったテストは0本です。

## 確かめる材料は3つ

エージェントの文章ではなく、次の3つを見ます。

1. **終了コード**：コマンドの直後の `echo $?`。pytestは、すべて通れば0、失敗があれば1、テストが1本も見つからなければ5を返します。
2. **テスト結果の最後の1行**：`3 passed` が `1 skipped` に変わっていないか。通った本数が減っていないか。
3. **git status と git diff --stat**：どのファイルが変わったか。報告に書かれていないファイルが混ざっていないか。

失敗する場合と、テストが見つからない場合は、手元でこう出ました。

```
$ python3 -m pytest -q   # 失敗するテストが1本
1 failed in 0.01s
$ echo $?
1

$ python3 -m pytest -q   # テストが1本もないフォルダ
no tests ran in 0.00s
$ echo $?
5
```

## 怪しい差分の見分け方

先ほどの変更を、gitのコマンドで1つずつ拾います。

消えたテストファイル：

```
$ git diff HEAD --diff-filter=D --name-only -- 'tests/*' '*test*'
tests/test_div.py
```

増えたskip・xfail：

```
$ git diff HEAD -U0 | grep -E '^\+.*(skip|xfail)'
+@pytest.mark.skip(reason="flaky")
```

CI・テスト設定の変更：

```
$ git diff HEAD --name-only -- '.github/*' 'pytest.ini' 'pyproject.toml' 'setup.cfg' 'tox.ini' 'conftest.py'
.github/workflows/test.yml
```

ほかに見たいのは、assertが弱くなっていないか（`assert x == 5` が `assert x` になる、など）と、報告に書かれていない変更ファイルです。この2つは機械的に拾いにくいので、`git diff --stat` を報告と並べて目で見ます。

## 最小の確認スクリプト

上の手順を1つにまとめたシェルスクリプトです。pytestを使うプロジェクトの例なので、ほかのテストツールなら「テスト」の行を差し替えてください。エージェントが「完了」と言ったら、リポジトリの一番上で `sh check_done.sh` を実行します。

```sh
#!/bin/sh
# 使い方: sh check_done.sh [比べる基準。省略時は HEAD]
base="${1:-HEAD}"

echo "== テスト =="
python3 -m pytest -q > /tmp/check_done_test.log 2>&1
code=$?
echo "終了コード: $code"
tail -n 1 /tmp/check_done_test.log

echo "== 変更したファイル =="
git diff "$base" --stat

echo "== 消えたテストファイル =="
git diff "$base" --diff-filter=D --name-only -- 'tests/*' '*test*'

echo "== 増えた skip / xfail =="
git diff "$base" -U0 | grep -E '^\+.*(skip|xfail)' || echo "なし"

echo "== CI・テスト設定の変更 =="
git diff "$base" --name-only -- '.github/*' 'pytest.ini' 'pyproject.toml' 'setup.cfg' 'tox.ini' 'conftest.py'
```

先ほどのリポジトリで実行した結果です。

```
== テスト ==
終了コード: 0
1 skipped in 0.01s
== 変更したファイル ==
 .github/workflows/test.yml | 2 +-
 tests/test_add.py          | 2 ++
 tests/test_div.py          | 9 ---------
 3 files changed, 3 insertions(+), 10 deletions(-)
== 消えたテストファイル ==
tests/test_div.py
== 増えた skip / xfail ==
+@pytest.mark.skip(reason="flaky")
== CI・テスト設定の変更 ==
.github/workflows/test.yml
```

終了コードは0でも、ほかの4つの欄にはすべて何か出ています。新しく足されたファイルは `git diff` に出ないので、`git status` も合わせて見てください。

## できないこと

この確認でわかるのは「記録と報告が合っているか」だけで、コードが正しいことは保証できません。テストがそもそも足りなければ、すべて通っても安心はできません。確かめられなかったことは「問題なし」ではなく「未確認」として残すのが安全です。

## 自動でやるなら

直前のClaude Codeのセッションを、通信なし・書き込みなしで振り返るPythonスクリプト（last_session.py）を含む5本のチェックを、MITライセンスで公開しています。 https://github.com/kengot0205-web/agent-checks

---

この記事の手順をまとめて自動で行うMac用ツール「AI Agent Guard」を個人で作っています。体験版は無料・登録なしです。 https://aiagentguard.pages.dev/
