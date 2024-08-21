# 概要

CI/CDパイプラインの構築・管理・運用を行う

# 利用方法
## ワークフロー作成

新規の場合、以下画面が表示

テンプレートから選択

特になければ「Simple workflow」を選択
<img width="1500" alt="action_workflow_create_github" src="https://github.com/user-attachments/assets/d6352b96-4346-4337-b569-49d49958dca7">

1. ルートリポジトリに「.github/workflows」フォルダを作成
1. 「blank.yml」が作成される - ファイル名変更可
1. 「Commit changes」で直接コミット可

<img width="1500" alt="action_workflow_create_simple_github" src="https://github.com/user-attachments/assets/9d6d3b82-1c45-4806-901f-f1b0afc63f15">

直接「.github/workflows」のフォルダを作成して、その直下に「.yml」を配置することで手動で作成することも可能

- ワークフロー作成ルール
  - 「.github/workflows」のフォルダ作成は必須

  直下に置く「.yml」ファイルのファイル名は特にルールはなし

  実行については「.yml」ファイルに記載されている条件に一致するものが実行される

  複数ファイルを配置しても問題なし - ただし実行順は担保されない, 複数ファイル作成する場合1ファイルで完結する構成とすべき

## 実行ログ

実行されたジョブが表示される
<img width="1500" alt="action_job_list_github" src="https://github.com/user-attachments/assets/261a91be-e622-4ab1-bef6-12cef67c02fb">

ジョブをクリックするとジョブの実行ログが表示
<img width="1500" alt="action_job_log_github" src="https://github.com/user-attachments/assets/8df4ef0b-e786-448f-bb59-a0257548edf6">

ログはファイルや画面に表示することが可能
- Download log archive - 実行ログをローカルPCにDL
- View raw logs - 実行ログを別ウィンドウで表示
<img width="1500" alt="action_job_log_output_github" src="https://github.com/user-attachments/assets/f23a3f99-eba6-4885-9047-f7bf44627707">

## アーティファクト

Actions処理時にファイルのアップロードが可能(明示的に処理を書く必要有)

.yml
- uses: actions/upload-artifact - アップロード
- retention-days: 1 - 生存期間（未指定・デフォルト：90日）
```
  - name: Upload installation log
    uses: actions/upload-artifact@v4
    with:
      name: installation-log
      path: installation.log
      retention-days: 1
```

アップロードした場合、ジョブの下に表示される
<img width="1500" alt="action_artifacts_github" src="https://github.com/user-attachments/assets/b414c9a4-e308-4075-92db-f4d261bd3104">
