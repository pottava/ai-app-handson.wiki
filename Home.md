# [Vertex AI Search](https://cloud.google.com/enterprise-search?hl=ja) ハンズオン

Vertex AI Search を管理者視点で作り、ユーザー視点で実際に使ってみるまでの流れを体験してみましょう！

# 1. Vertex AI Search のセットアップ

まずは管理者として、ユーザーに提供する Vertex AI Search アプリケーションを準備していきます。

## 1.1. サービスの有効化

[Google Cloud のコンソール](https://console.cloud.google.com/)にログインしたら  
必要に応じて[日本語に変更](https://console.cloud.google.com/user-preferences/languages)し、画面上部の検索窓をクリックしてください。

![1.1.1](https://github.com/pottava/ai-app-handson/wiki/images/1-1-1.png)

"AI Applications" と入力すると `**AI Applications** プロダクト · 検索..` というメニューが表示されます。  
これをクリックしてください。

![1.1.2](https://github.com/pottava/ai-app-handson/wiki/images/1-1-2.png)

サービスを有効化します。利用規約を読みつつ `Continue and activate the API` をクリックします。

![1.1.3](https://github.com/pottava/ai-app-handson/wiki/images/1-1-3.png)


## 1.2. アプリの作成

作成するアプリの種類から `カスタム検索` の `作成` をクリックします。

![1.1.4](https://github.com/pottava/ai-app-handson/wiki/images/1-1-4.png)

`アプリ名` と `会社名` は任意です。例えば sample などと入力し `続行` をクリックしてください。

![1.2.1](https://github.com/pottava/ai-app-handson/wiki/images/1-2-1.png)

RAG の検索対象となる **データストア** を作ります。`データストアを作成` をクリックします。

![1.2.2](https://github.com/pottava/ai-app-handson/wiki/images/1-2-2.png)

今回は [Alphabet 投資家サイト](https://abc.xyz/)の収益レポート PDF を扱ってみます。
すでに PDF を格納してあるオブジェクト ストレージをデータストアとして設定します。Cloud Storage の `select` をクリックしてください。

![1.2.3](https://github.com/pottava/ai-app-handson/wiki/images/1-2-3.png)

gs:// フィールドに次の値を入力し、`続行` をクリックしてください。

```text
cloud-samples-data/gen-app-builder/search/alphabet-investor-pdfs
```

![1.2.4](https://github.com/pottava/ai-app-handson/wiki/images/1-2-4.png)

任意の名前ではありますが `データストア名` に以下の値を入力し

```text
alphabet-investor-pdfs
```

`作成` をクリックしましょう。

![1.2.5](https://github.com/pottava/ai-app-handson/wiki/images/1-2-5.png)

この時点で、裏でデータストアの作成が始まっています。  
アプリケーションの設定ができたので、改めて `作成` をクリックしてください。

![1.2.6](https://github.com/pottava/ai-app-handson/wiki/images/1-2-6.png)


## 1.3. アプリの完成を待つ

データストアの準備が整うのを待ちましょう。左のメニューから `データ` をクリックします。

![1.3.1](https://github.com/pottava/ai-app-handson/wiki/images/1-3-1.png)

以下の画面で `前回のドキュメントのインポート` が緑色（正常に完了）になるまで待ちましょう。

![1.3.2](https://github.com/pottava/ai-app-handson/wiki/images/1-3-2.png)


# 2. Vertex AI Search を利用する

## 2.1. プレビューを試す

データストアの準備ができたら、左のメニューの `プレビュー` をクリックしましょう！

![2.1.1](https://github.com/pottava/ai-app-handson/wiki/images/2-1-1.png)

入力欄に決算に関係ありそうなことを問い合わせてみてください。

![2.1.2](https://github.com/pottava/ai-app-handson/wiki/images/2-1-2.png)

関係のないことには応答できないことも確認できます。

![2.1.3](https://github.com/pottava/ai-app-handson/wiki/images/2-1-3.png)


## 2.2. 設定を変更する

アプリケーションの挙動はある程度設定で変更ができます。左のメニューの `構成` をクリックしましょう！

![2.2.1](https://github.com/pottava/ai-app-handson/wiki/images/2-2-1.png)

ぜひどんな設定項目があるか眺めてみてください。  
もし設定を変更した場合は、画面一番下の `保存して公開` してください。

![2.2.2](https://github.com/pottava/ai-app-handson/wiki/images/2-2-2.png)


# Congratulations!

以上です。お疲れさまでした 🎉
