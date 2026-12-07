---
uchi: v1
create: 2026-12-07
---

# ollama

- [ollama](https://github.com/ollama/ollama)

## note

- WSL でも使いたくなったので
- 1回目はDLに失敗してエラーになったけど再実行でインストールされた
- systemd が動いてないのは御愛嬌

```sh
$ curl -fsSL https://ollama.com/install.sh | sh
>>> Installing ollama to /usr/local
>>> Downloading ollama-linux-amd64.tar.zst
#########################################################################################################################################################################################                                                              75.6%curl: (92) HTTP/2 stream 1 reset by server (error 0x1 PROTOCOL_ERROR)

/*stdin*\ : Read error (39) : premature end
tar: アーカイブ中に予期せぬ EOF があります
tar: アーカイブ中に予期せぬ EOF があります
tar: Error is not recoverable: exiting now
$
$ curl -fsSL https://ollama.com/install.sh | sh
>>> Cleaning up old version at /usr/local/lib/ollama
>>> Installing ollama to /usr/local
>>> Downloading ollama-linux-amd64.tar.zst
##################################################################################################################################################################################################################################################### 100.0%
>>> Creating ollama user...
>>> Adding ollama user to render group...
>>> Adding ollama user to video group...
>>> Adding current user to ollama group...
>>> Creating ollama systemd service...
WARNING: systemd is not running
WARNING: see https://learn.microsoft.com/en-us/windows/wsl/systemd#how-to-enable-systemd to enable it
>>> The Ollama API is now available at 127.0.0.1:11434.
>>> Install complete. Run "ollama" from the command line.
>>> The Ollama API is now available at 127.0.0.1:11434.
>>> Install complete. Run "ollama" from the command line.

# qwen2.5-coder:3b がイマイチだったので上げ
$ ol pull qwen2.5-coder:7b
pulling manifest
pulling 60e05f210007: 100% ▕█████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████ ▏ 4.7 GB/4.7 GB  4.4 MB/s      0s
pulling 66b9ea09bd5b: 100% ▕██████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████▏   68 B
pulling 1e65450c3067: 100% ▕██████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████▏ 1.6 KB
pulling d9bb33f27869: 100% ▕██████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████▏  487 B
verifying sha256 digest
writing manifest
success

```

## alias

```sh {schema=alias}
alias aliasol="alias | grep ollama"
alias ol="ollama"
alias olc="git_commit_by_ollama"
```

## environment

- environment variables を定義します
- 将来的に自動的に `Set-Environment` に変換するか、別の schema を定義する予定です

```sh {schema=env}
```

## profile

- ログインシェルの場合に設定したいものを記載します
- 一般的には環境変数を設定します

```sh {schema=profile}
```

## Run Command

- インタラクティブなシェルの場合に設定したいものを記載します
- たとえば `eval()` を使用した completion などです
- ただ、profile から読み込まれるように設定されているケースが多いので特別な違いはあまりありません

```sh {schema=rc}
```

## function

- コミットを作成する関数を用意

```sh {schema=function}
git_commit_by_ollama() {
  diff=$(git diff --cached -- ':(exclude)*lock*' ':(exclude)*.min.*')

  if [ -z "$diff" ]; then
    echo "ステージングされた変更がありません (git add してください)"
    return 1
  fi

  recent_logs=$(git log -n 3 --oneline 2>/dev/null)
  changed_files=$(git diff --cached --name-status)

  files_content=""
  file_list=$(git diff --cached --name-only --diff-filter=ACMR -- ':(exclude)*lock*' ':(exclude)*.min.*')

  OLD_IFS="$IFS"
  IFS='
'
  for file in $file_list; do
    [ -z "$file" ] && continue
    if git show ":$file" 2>/dev/null | grep -qI .; then
      content=$(git show ":$file" 2>/dev/null | head -n 300)
      files_content="${files_content}--- File: ${file} ---
${content}

"
    fi
  done
  IFS="$OLD_IFS"

  files_content=$(printf "%s" "$files_content" | cut -c 1-12000)
  diff=$(printf "%s" "$diff" | cut -c 1-5000)

  user_context=""
  if [ -n "$*" ]; then
    user_context="【作業者からの背景メモ】
$*

"
  fi

  prompt="あなたは優秀なソフトウェアエンジニアです。
以下の「git diff」をもとに Contextual Commits の考え方に従って「変更の意図・背景（Why）」を重視した日本語のGitコミットメッセージを作成してください。

# 出力フォーマット（この形式のみを出力し、前置きや \`\`\` などの装飾は一切含めないこと）
{type}({scope}): {変更の要点をできる限り簡潔に表すタイトル（50文字以内）自明である内容は省略すること}

{背景・目的として、ファイル全体の役割と変更箇所を踏まえ、なぜこの変更が必要だったのか、どんな課題や意図があるのかを丁寧かつ簡潔に1〜3文で記述}

- {主な変更点とその意図を簡潔に箇条書き。体言止め}

# ルール
- {type} は feat, fix, refactor, docs, style, test, chore のいずれかを選ぶこと。
- 変更対象のファイル名や機能から適切な {scope} を推測すること（特定できなければ省略可）。
- 単なるコードの書き換え内容の説明ではなく、ファイル全体の文脈から「なぜそうしたのか」という目的・意図が伝わる表現にすること。
- 内容はできるだけ簡潔に体言止めで記述すること。
- ですますしました等の説明をしないこと（体言止め）。
- 変更量が少ない場合に説明を捏造したり増やさないこと。
- 必要に応じて「変更ファイルの全体コード」「直近のコミット履歴」を参考にすること

【git diff（具体的な変更箇所）】
${diff}

${user_context}【直近のコミット履歴】
${recent_logs}

【変更ファイル一覧】
${changed_files}

【変更ファイルの全体コード（ステージング状態）】
${files_content}
"

  echo "生成中..."
  msg=$(printf "%s" "$prompt" | ollama run qwen2.5-coder:7b --hidethinking 2>/dev/null \
    | sed 's/^```.*//g; s/```$//g' \
    | sed '/./,$!d')

  if [ -z "$msg" ]; then
    echo "生成に失敗しました。ollama がインストールされているか確認してください。"
    return 1
  fi

  echo "================ 提案メッセージ ================"
  echo "$msg"
  echo "================================================"
  printf "この内容でコミットしますか？ [y:確定 / e:エディタで微調整 / N:中止]: "
  read -r confirm
  case "$confirm" in
    [yY])
      git commit -v -m "$msg"
      ;;
    [eE])
      git commit -v -e -m "$msg"
      ;;
    *)
      echo "キャンセルしました。"
      ;;
  esac
}
```
