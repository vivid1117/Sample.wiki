# 概要

CI/CDパイプラインの作成・管理運用を行う

# 利用方法
## ワークフロー作成

テンプレートから選択

特になければ「Sinple workflow」を選択
<img width="1500" alt="action_workflow_create_github" src="https://github.com/user-attachments/assets/d6352b96-4346-4337-b569-49d49958dca7">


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
```
  - name: Upload installation log
    uses: actions/upload-artifact@v4
    with:
      name: installation-log
      path: installation.log
      retention-days: 1
```
- uses: actions/upload-artifact - アップロード
- retention-days: 1 - 生存期間（未指定・デフォルト：90日）

アップロードした場合、ジョブの下に表示される
<img width="1500" alt="action_artifacts_github" src="https://github.com/user-attachments/assets/b414c9a4-e308-4075-92db-f4d261bd3104">
