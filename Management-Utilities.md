# 管理ユーティリティ

管理ユーティリティは、SQL Serverインスタンスの設定、メンテナンス、および管理を支援するツールとスクリプトのコレクションです。

## SQL管理インスタンスツール

Azure SQL管理インスタンス（MI）の操作と管理を簡素化するためのユーティリティ：

1. **Set-MIPortForward.ps1**: Azure SQL管理インスタンスへのポート転送を設定するPowerShellスクリプト
   - Windowsの`netsh`コマンドを使用してポート転送ルールを作成
   - 正しいエンドポイント情報を決定するためにMIのシステムビューをクエリ
   - 管理インスタンスへの安全な接続を確立

2. **MI接続ユーティリティ**: Azure SQL管理インスタンスへの接続を管理するためのツール
   - 接続文字列の生成
   - 接続のトラブルシューティング
   - ネットワーク構成の検証

## DBCCコマンドとトレースフラグ

SQL Serverの動作を診断、トラブルシューティング、および変更するためのリファレンス：

### DBCCコマンド

| コマンド | 説明 | 使用例 |
|---------|------|--------|
| DBCC CHECKDB | データベースの整合性をチェック | `DBCC CHECKDB('DatabaseName')` |
| DBCC SHRINKFILE | データベースファイルを縮小 | `DBCC SHRINKFILE(N'FileName', 100)` |
| DBCC FREEPROCCACHE | プランキャッシュをクリア | `DBCC FREEPROCCACHE` |
| DBCC MEMORYSTATUS | メモリ使用状況を表示 | `DBCC MEMORYSTATUS` |
| DBCC SHOW_STATISTICS | 統計情報を表示 | `DBCC SHOW_STATISTICS('TableName', 'IndexName')` |

### トレースフラグ

| トレースフラグ | 説明 | 互換性 |
|--------------|------|--------|
| 1222 | デッドロックの詳細情報を提供 | SQL Server 2005+ |
| 2371 | 統計情報の自動更新しきい値を変更 | SQL Server 2008 R2 SP1+ |
| 3226 | バックアップ成功メッセージのログ記録を無効化 | すべてのバージョン |
| 4199 | クエリオプティマイザの修正を有効化 | SQL Server 2005+ |
| 8048 | NUMA対応メモリ割り当てを有効化 | SQL Server 2012+ |

## PowerShell DSC for SQL Server

PowerShell Desired State Configuration（DSC）を使用してSQL Serverのインストールと構成を自動化：

1. **Install-SQLServer.ps1**: SQL Serverインストール用のPowerShell DSC構成
   - `xSQLServer` DSCモジュールを使用
   - LCMとSQLServer用の構成ブロックを定義
   - インストール、構成、およびセキュリティ設定を自動化

2. **DSCリソース**: SQL Server管理のための主要なDSCリソース
   - xSQLServerSetup: SQL Serverのインストール
   - xSQLServerFirewall: ファイアウォール規則の構成
   - xSQLServerLogin: ログインの作成と管理
   - xSQLServerDatabase: データベースの作成と構成
   - xSQLServerAlwaysOnService: AlwaysOn可用性グループの構成

これらのDSC構成とリソースは、SQL Serverの展開と構成を一貫した再現可能な方法で自動化するのに役立ちます。
