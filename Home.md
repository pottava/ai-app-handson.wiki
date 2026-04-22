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

もしくは以下のリンクを Ctrl ボタンを押しながらクリックし、直接移動してください。  
https://console.cloud.google.com/gen-app-builder

サービスを有効化します。利用規約を読みつつ `Continue and activate the API` をクリックします。

![1.1.3](https://github.com/pottava/ai-app-handson/wiki/images/1-1-3.png)


## 1.2. アプリの作成

作成するアプリの種類から `カスタム検索` の `作成` をクリックします。

![1.1.4](https://github.com/pottava/ai-app-handson/wiki/images/1-1-4.png)

`アプリ名` と `会社名` は任意です。例えば sample などと入力し `続行` をクリックしてください。

![1.2.1](https://github.com/pottava/ai-app-handson/wiki/images/1-2-1.png)

RAG の検索対象となる **データストア** を作ります。`データストアを作成` をクリックします。

![1.2.2](https://github.com/pottava/ai-app-handson/wiki/images/1-2-2.png)

ここで、エージェントに参照させたいデータ形式に応じてサービスを選択する必要があります。

- Web サイトの情報であれば「ウェブサイトのコンテンツ」
- PDF や Excel などファイル形式であれば「[Cloud Storage](https://cloud.google.com/storage?hl=ja)」
- データベースとして管理できるものは「[Cloud SQL](https://cloud.google.com/sql?hl=ja)」や「[Spanner](https://cloud.google.com/spanner?hl=ja)」
- データウェアハウスなら「[BigQuery](https://cloud.google.com/bigquery?hl=ja)」、指標や時系列データなら「[Bigtable](https://cloud.google.com/bigtable?hl=ja)」

このハンズオンでは PDF をサンプルに進めましょう。

本来はここで、みなさんが読み込ませたい資料を[アップロードする](https://docs.cloud.google.com/storage/docs/discover-object-storage-console?hl=ja)必要があるのですが  
今回予め [Alphabet 投資家サイト](https://abc.xyz/)の PDF が格納してあるストレージを設定してみます。  
Cloud Storage の `select` をクリックしてください。

![1.2.3](https://github.com/pottava/ai-app-handson/wiki/images/1-2-3.png)

gs:// フィールドに次の値を入力し、`続行` をクリックしてください。  
（この設定画面ではデータの形式や、定期的に指定のストレージからファイルを連携・同期する頻度なども選択できます）

```text
cloud-samples-data/gen-app-builder/search/alphabet-investor-pdfs
```

![1.2.4](https://github.com/pottava/ai-app-handson/wiki/images/1-2-4.png)

任意の名前ではありますが `データストア名` に今回は以下の値を入力し

```text
alphabet-investor-pdfs
```

`続行` をクリックしましょう。

![1.2.5](https://github.com/pottava/ai-app-handson/wiki/images/1-2-5.png)

料金については、選択肢はそのまま従量課金で OK です。`作成` をクリックしてください。

![1.2.6](https://github.com/pottava/ai-app-handson/wiki/images/1-2-6.png)

この時点で、裏でデータストアの作成が始まっています。  
アプリケーションの設定ができたので、`続行` をクリックしてください。

![1.2.7](https://github.com/pottava/ai-app-handson/wiki/images/1-2-7.png)

データストア同様、アプリも従量課金のまま進みましょう。`作成` をクリックしてください。

![1.2.8](https://github.com/pottava/ai-app-handson/wiki/images/1-2-8.png)


## 1.3. アプリの完成を待つ

データストアの準備が整うのを待ちましょう。左のメニューから `データ` をクリックします。

![1.3.1](https://github.com/pottava/ai-app-handson/wiki/images/1-3-1.png)

以下の画面で `前回のドキュメントのインポート` が緑丸にチェック（正常に完了）になるまで待ちましょう。

![1.3.2](https://github.com/pottava/ai-app-handson/wiki/images/1-3-2.png)


# 2. Vertex AI Search を利用する

## 2.1. プレビューを試す

データストアの準備ができたら、左のメニューの `プレビュー` をクリックしましょう！

![2.1.1](https://github.com/pottava/ai-app-handson/wiki/images/2-1-1.png)

入力欄に決算に関係ありそうなことを問い合わせてみてください。  
（取り込まれた決算レポートは 2004 ~ 2024 年度までのデータです）

```text
2024年度のハイライトを教えてください
```

![2.1.2](https://github.com/pottava/ai-app-handson/wiki/images/2-1-2.png)

関係のないことには応答できないことも確認できます。

![2.1.3](https://github.com/pottava/ai-app-handson/wiki/images/2-1-3.png)


## 2.2. 設定を変更する

アプリケーションの挙動はある程度設定で変更ができます。左のメニューの `構成` をクリックしましょう！

![2.2.1](https://github.com/pottava/ai-app-handson/wiki/images/2-2-1.png)

ぜひどんな設定項目があるか眺めてみてください。  
もし設定を変更した場合は、画面一番下の `保存して公開` してください。

![2.2.2](https://github.com/pottava/ai-app-handson/wiki/images/2-2-2.png)


## 2.3. ウィジェットや API で利用する

アプリケーションの挙動はある程度設定で変更ができます。左のメニューの `統合` をクリックしましょう！

![2.3.1](https://github.com/pottava/ai-app-handson/wiki/images/2-3-1.png)

ここまで作ってきた RAG サービスは、既存の Web サービスにウィジェットとして組み込むことができます。  
誰でもアクセスしてよいものであれば `公開アクセス` を選択しつつ  
「次のコードをコピーします」にあるスニペットをコピーしてご利用ください！

![2.3.2](https://github.com/pottava/ai-app-handson/wiki/images/2-3-2.png)

また、API として、プログラムから呼び出すこともできます。  
隣の `API` タブをクリックしてみてください。

![2.3.3](https://github.com/pottava/ai-app-handson/wiki/images/2-3-3.png)

Vertex AI Search には

- [検索結果だけを返す Search API](https://docs.cloud.google.com/generative-ai-app-builder/docs/preview-search-results?hl=ja) と
- [回答としてまとめも返す Answer API](https://docs.cloud.google.com/generative-ai-app-builder/docs/answer?hl=ja)

があり、それぞれ 2 と 3 として例示されています。


# Congratulations!

以上です。お疲れさまでした 🎉
