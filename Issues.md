# 概要

課題管理を行う

<img width="1500" alt="issue_list_github" src="https://github.com/user-attachments/assets/588a2398-4932-4d3d-9320-7a461d3b3d62">

# 利用方法
- Add a title（タイトル） - 必須
- Add a description（説明） - markdownで記載
- Assignees - 担当者を設定
- Labels - ラベルを設定
- Projects - プロジェクトを設定
  
  以下項目は新規作成時には指定できない - プロジェクトのTableで定義した項目が表示される

  プロジェクトで項目をカスタマイズできる

  例えば以下のような項目を作成して管理することも可能
  - Status - ステータス Boardで定義した項目に紐づく
  - Priority - 優先度 P0：最優先, P1：高優先度, P2：中優先度
  - Size - Issueの重みづけ XS, S, M, L XL
  - Estimate - 工数 時間もしくは日数等を入力(単位や利用方法についてはプロジェクト等で統一させるように)
  - Iteration - 期間の設定 アジャイルのようなスプリントで管理をする場合に利用
  - Start date - 開始日
  - End date - 終了日
  - Progress rate - 進捗率
- Milestone - マイルストーンを設定

<img width="1500" alt="issue_create_github" src="https://github.com/user-attachments/assets/01d4ce82-6e51-4a77-b670-b9251c106348">

Projects - 編集時に設定できる項目（画面右側）
<img width="1500" alt="issue_update_projects_github" src="https://github.com/user-attachments/assets/06b405c2-792a-4040-9210-8e2d550556a1">

# 機能連携
- プロジェクト

  Issue作成時にプロジェクトに紐づけると自動で以下の機能と連携される
  - テーブル
  - ボード
  - ロードマップ
- クローズ
  - PullRequest
    コメントに「close」, 「fix」, 「resolve」を含めてIssue番号を指定するとマージされたタイミングでIssueも自動でクローズされる

    例）close #123

# テンプレート

Issueはテンプレートを作成できる

テンプレートはリポジトリに紐づく

- 作成方法
![Issue_templates_create_frow1_github](https://github.com/user-attachments/assets/b9141048-9e6d-4f91-bc83-bbf8150475c9)

![Issue_templates_create_frow2_github](https://github.com/user-attachments/assets/2e487689-c3e0-4ab0-89fd-61a923a3ae29)

![Issue_templates_create_github](https://github.com/user-attachments/assets/9e3c47ac-c1ed-482d-8796-aac5398c0ee2)

- 利用方法

Issue作成時にテンプレートがある場合、テンプレートの選択画面が表示される
![Issue_use_template_GitHub](https://github.com/user-attachments/assets/dc1b8fff-4009-42fa-a1e0-dab48681a622)
