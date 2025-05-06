# コードベース固有の用語集

1. **BlockingChain**：ツリー構造でSQLブロッキング関係を識別するスクリプト。[`Lock/BlockingChain.ps1`]

2. **blocked_path**：ブロックされたプロセスのパスを示す文字列（例：「1 <- 2 <- 3」）。[`Lock/BlockingChain.ps1`]

3. **Set-MIPortForward**：SQL管理インスタンスへのポート転送を設定するPowerShellスクリプト。[`SQL Database Managed Instance/Set-MIPortForward.ps1`]

4. **netsh portproxy**：ポート転送ルールを作成するために使用されるWindowsネットワークコマンド。[`SQL Database Managed Instance/Set-MIPortForward.ps1`]

5. **SQLServerUtil**：システムビューから情報を取得するためのリポジトリのユーティリティコレクション。[`README.md`]

6. **DMV（動的管理ビュー）**：内部サーバー状態情報を提供するSQL Serverビュー。[様々な.sqlファイル]

7. **SessionMonitor**：アクティブセッションに関するリアルタイム情報を表示するPowerShellスクリプト。[`Tools/EZMonitor/SessionMonitor.ps1`]

8. **EZMonitor**：SQL Serverアクティビティの簡易監視ツールのコレクション。[`Tools/EZMonitor/`]

9. **トレースフラグ**：DBCC TRACEONを介して設定される、SQL Serverの動作を変更する設定。[`DBCC/Trace Flag.sql`]

10. **DBCCコマンド**：メンテナンスと診断タスクのためのデータベースコンソールコマンド。[`DBCC/DBCC Command.sql`]

11. **SQLメモリモデル**：SQL Serverで使用されるメモリ管理アーキテクチャ。[`Memory/System Memory.sql`]

12. **ページ寿命予測（PLE）**：ページがバッファプールに滞在する秒数。値が低いとメモリ圧力を示す。[`Performance Monitor/README.md`]

13. **DACPAC**：データベーススキーマをデプロイするためのデータ層アプリケーションパッケージ。[`CI_CD/Azure DevOps/Build_DBProject.yml`]

14. **ProjectDB**：スキーマ定義とデプロイメント設定を含むサンプルデータベースプロジェクト。[`Database Project/ProjectDB/`]

15. **xSQLServer**：SQL Server管理用のリソースを含むPowerShell DSCモジュール。[`PowerShell/DSC/Install-SQLServer.ps1`]

16. **Datadogエージェント**：SQLメトリクスを収集するためにAzure Container Instanceとしてデプロイされる監視エージェント。[`Datadog/Azure Container Instance/`]

17. **ブロッキングセッションID**：他のセッションをブロックしているセッションのSPID。[様々な.sqlファイル]

18. **sys.dm_exec_requests**：SQL Serverで実行中の各リクエストに関する情報を返すDMV。[様々な.sqlファイル]

19. **sys.dm_os_waiting_tasks**：待機中のタスクに関する情報を返すDMV。[様々な.sqlファイル]

20. **sys.dm_exec_sql_text**：SQLハンドルに関連付けられたSQLテキストを返すDMV。[様々な.sqlファイル]

21. **バッファキャッシュヒット率**：メモリ内で見つかったページの割合。重要なパフォーマンスカウンター。[`Performance Monitor/README.md`]

22. **待機統計**：SQL Serverセッションが何を待っているかに関するデータ。パフォーマンストラブルシューティングの鍵。[`Wait/`]

23. **DBCC MEMORYSTATUS**：メモリ情報用のDMVに置き換えられたコマンド。[`Memory/DBCC MEMORYSTATUS 相当の DMV.sql`]

24. **インデックス使用統計**：データベース内でインデックスがどのように使用されているかに関するデータ。[`Index/`]

25. **AlwaysOnカウンター**：可用性グループに固有のパフォーマンスカウンター。[`Performance Monitor/README.md`]
