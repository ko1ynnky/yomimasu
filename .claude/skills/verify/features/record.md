# 録音と測定

読んだ声を AudioWorklet の PCM で受け、読み終えたら結果の画面（`/result/`）で測って秒数を見せる。録音は端末の外へ出さない。

## 確かめること

- 「読み始める」で録音が始まり、「読み終えた」で結果の画面へ移って秒数が出る。
- 間を長くした合成音では、結果の画面の間も長くなる。
- マイクを許可しないと、許可を促す。
- 録音の準備に失敗すると、マイクを閉じて理由を出す。
- 測れない録音では、値を作らず理由を出す。
- 「読み始める」を続けて押しても、マイクは1つだけ開く。
- 「やめる」で録音を捨てて最初へ戻り、マイクが閉じる。画面を隠したときと、ページを離れたときも閉じる。

## 利用者の経路

`/read/rec/` を開き、「読み始める」を押して読み、「読み終えた」を押す。秒数は移った先の `/result/` に出る。組は `?shimo=53&kami=86` のように URL で替えられ、指定がなければ 81番と45番である。

## Playwright での動かし方

`e2e/record.spec.ts` のように、次の引数で Chromium を起動する。

```text
--use-fake-ui-for-media-stream
--use-fake-device-for-media-stream
--use-file-for-fake-audio-capture=<合成音の WAV>%noloop
```

ボタンは `getByRole('button', { name: '読み始める' })` のように役割と名前で取る。結果の秒数は `e2e/result.spec.ts` の `rowsOf` のように `yomimasu-result .res > div` の行から読み、前回と比べる画面の秒数は `getByTestId('ma-mean')` などの `data-testid` で取る。文の言い回しに頼らない。測れなかったときの文は `getByRole('status')`、失敗は `getByRole('alert')` で取る。マイクが閉じたかは、`e2e/record.spec.ts` の `openedMicrophones` で見る。

## 注意

- 偽のマイクは起動時に音を決めるので、音ごとにブラウザーを起動する。
- 録音は実時間で進むので、待ち時間を短くするには合成音を短くする。
- `127.0.0.1` か `localhost` で開く。ほかの http のアドレスでは録音を始められなかった。
- 合成音はリポジトリに置かず、OS の一時フォルダーへ書く。
