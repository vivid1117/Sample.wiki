# 概要

プロジェクトを管理する機能

リポジトリに紐づけて作成

<img width="1500" alt="projects_list_github" src="https://github.com/user-attachments/assets/8340ab20-fcce-4052-8be6-569b5d4996b8">

# 利用方法

新規作成時はBoard, Table, Roadmapのいずれかを選択するか, テンプレートの中から一つ選び新規作成を行う

一つ選択したらプロジェクト名をつけてプロジェクトを作成(プロジェクト名は入れなくても作成はできる)
- Board
- Table
- Roadmap
<img width="1500" alt="projects_create_github" src="https://github.com/user-attachments/assets/d482506d-427c-49af-996d-e6b955ba3912">

プロジェクトで利用できるViewは以下三つで新規に追加する場合、いずれかを選択して作成する
- Table
- Board
- Roadmap

View xx というタブが追加される(xx は連番, タブ名は変更可能)

<img width="1500" alt="projects_addview_github" src="https://github.com/user-attachments/assets/e5b6faef-0866-4e02-80d9-6835087f93c9">

## Table

プロジェクトに紐づいているIssueをテーブル形式で表示

ヘッダーはカスタマイズ可能
<img width="1500" alt="projects_table_github" src="https://github.com/user-attachments/assets/286cc41b-0dab-4086-8315-9546823f4298">

- ヘッダー操作
    - Select column - 対象列のカラムを選択
    - Sort ascending - 対象列をソート（昇順）
    - Sort descending - 対象列をソート（降順）
    - Filter by values - 対象列のフィルタリング（完全一致）
    - Filter by type or state - 対象列のフィルタリング（種類やステータス）
<img width="1500" alt="projects_table_header_github" src="https://github.com/user-attachments/assets/ab808d38-1703-4013-8af3-96f891233821">


- オプション
<img width="1500" alt="projects_table_window_github" src="https://github.com/user-attachments/assets/e9ed51e3-f4e8-43bc-bb10-17a4140506ee">

  - Configuration
    - Fields - ヘッダー項目のデフォルト設定（表示・非表示設定）

    独自の項目を追加することが可能（+ New field）
    <img width="1500" alt="projects_table_window_fields_github" src="https://github.com/user-attachments/assets/f2b788cd-90c1-4e4c-bbe1-f3f64b1eced8">

    プロジェクトの設定からフィールドを追加
    <img width="1500" alt="projects_table_window_fields_custom1_github" src="https://github.com/user-attachments/assets/2f3952eb-f0c9-4a6e-9a85-92d9372f9857">

    フィールド名を指定し、タイプを指定
    <img width="1500" alt="projects_table_window_fields_custom2_github" src="https://github.com/user-attachments/assets/2c5053e9-ab63-4409-9697-400e179d20cd">

    Issue側でも追加した項目が表示され、確認・修正が可能
    <img width="1500" alt="issue_project_customfield_github" src="https://github.com/user-attachments/assets/2c091c74-c3ff-4fb1-891f-5f22be3826a7">

    - Group by - 表示方法デフォルト設定（グルーピング表示設定） 
    - Sort by - ソートのデフォルト設定
    - Slice by - 切り出し項目のデフォルト設定（設定したデータのみを表示, 表示項目はオンオフや別項目への切替も可）
  - Generate chart - プロジェクトの情報をチャート化
  - Rename view - ビュー名変更
  - Duplicate view - ビューの複製
  - Delete view - ビューの削除
  - Export view data - ビューのエクスポート（tsv形式でDLされる） → GitHub内でインポートする機能はない

## Board


## Roadmap