# プロジェクト構成

このリポジトリは機能領域ごとに整理されており、各ディレクトリはSQL Server管理と監視の特定の側面に焦点を当てています：

## コアシステムとサービス

1. **ブロッキングチェーン監視**
   - `Lock/BlockingChain.ps1`：SQL Serverインスタンス内のブロッキングチェーンを識別して報告するPowerShellスクリプト
   - システムビューに対する再帰的クエリを使用して、ブロッキング関係の視覚的な表現を構築
   - SQLテキストやリソース情報を含むブロッキングセッションの詳細をJSON形式で出力

2. **SQL Database管理インスタンスツール**
   - `SQL Database Managed Instance/Set-MIPortForward.ps1`：Azure SQL管理インスタンスへのポート転送を設定
   - Windows `netsh`コマンドを使用してポート転送ルールを作成
   - 正しいエンドポイント情報を決定するためにMIのシステムビューをクエリ

3. **DMVクエリコレクション**
   - `Query/`、`Lock/`、`Wait/`、`Index/`などのディレクトリに整理された様々な`.sql`ファイル
   - SQL Server操作の異なる側面についてシステムビューとDMVから情報を取得
   - 個々のSQLスクリプトの実行を通じたメインエントリポイント

4. **リアルタイムセッション監視**
   - `Tools/EZMonitor/SessionMonitor.ps1`：SQL Serverセッションをリアルタイムで監視
   - クエリ、リソース使用率、待機統計に関する情報を表示
   - セッションデータのインタラクティブな表示にPowerShellのOut-GridViewを使用

5. **パフォーマンスカウンターリファレンス**
   - `Performance Monitor/README.md`：パフォーマンスカウンターの包括的なドキュメント
   - OS、SQL Server、AlwaysOnカテゴリに整理
   - 推奨しきい値と解釈ガイダンスを含む

6. **DBCCとトレースフラグリファレンス**
   - `DBCC/Trace Flag.sql`：SQL Serverの動作を変更するためのトレースフラグのドキュメント
   - `DBCC/DBCC Command.sql`：管理とトラブルシューティングに使用されるDBCCコマンドのリファレンス
   - 使用例と互換性情報を含む

7. **データベースCI/CDパイプライン**
   - `CI_CD/Azure DevOps/Build_DBProject.yml`：データベースプロジェクト用のAzure DevOpsパイプライン
   - DACPACを使用したデータベースプロジェクトのビルドとデプロイ
   - コンテナ化されたエージェントを介したDatadog監視との統合

## 主要ファイルとディレクトリ

- `Lock/`：ロックとブロッキングに関連するスクリプトを含む（高優先度の`BlockingChain.ps1`を含む）
- `SQL Database Managed Instance/`：Azure SQL管理インスタンスを操作するためのツール
- `Performance Monitor/`：監視用のパフォーマンスカウンターのドキュメント
- `DBCC/`：DBCCコマンドとトレースフラグのリファレンス
- `Query/`：実行中のクエリに関する情報を取得するためのスクリプト
- `Wait/`：待機統計を分析するためのスクリプト
- `Index/`：インデックスの使用状況と保守を監視するためのスクリプト
- `Memory/`：メモリ使用状況を分析するためのスクリプト
- `Tools/EZMonitor/`：リアルタイム監視ツール
- `CI_CD/`：CI/CDパイプライン設定
- `Datadog/`：Datadog監視統合
- `Database Project/`：スキーマ定義を含むサンプルデータベースプロジェクト
- `PowerShell/`：様々なSQL Server操作用のPowerShellスクリプト
- `README.md`：リポジトリの概要を提供するメインドキュメントファイル

## 主要機能とクラス

1. **BlockingChain.ps1**
   - ブロッキングチェーンを識別するために再帰的CTEを使用
   - 主な機能：他のセッションをブロックしているセッションを検出して報告
   - ブロッキング階層情報をJSONで出力

2. **Set-MIPortForward.ps1**
   - 主な機能：Azure SQL管理インスタンスへのポート転送を設定
   - `netsh interface portproxy`コマンドを使用
   - エンドポイント情報を取得するためにSQL MIシステムビューをクエリ

3. **SessionMonitor.ps1**
   - 主な機能：アクティブなSQLセッションを継続的に監視
   - セッション情報を収集するためにDMVを使用
   - PowerShell Grid Viewで結果を表示

4. **Install-SQLServer.ps1**
   - SQL Serverインストール用のPowerShell DSC設定
   - `xSQLServer` DSCモジュールを使用
   - LCMとSQLServerの設定ブロックを定義

5. **SQLクエリスクリプト**
   - システム情報を取得するための様々なSQLスクリプト
   - ほとんどのスクリプトは、包括的な情報を提供するために複数のシステムビューを結合するパターンに従う
   - スクリプトは機能領域（ロック、待機、クエリなど）ごとに整理
