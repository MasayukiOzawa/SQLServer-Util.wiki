# Glossary of codebase-specific terms

1. **BlockingChain**: Script that identifies SQL blocking relationships in a tree structure. [`Lock/BlockingChain.ps1`]

2. **blocked_path**: String showing the path of blocked processes (e.g., "1 <- 2 <- 3"). [`Lock/BlockingChain.ps1`]

3. **Set-MIPortForward**: PowerShell script for configuring port forwarding to SQL Managed Instances. [`SQL Database Managed Instance/Set-MIPortForward.ps1`]

4. **netsh portproxy**: Windows networking command used to create port forwarding rules. [`SQL Database Managed Instance/Set-MIPortForward.ps1`]

5. **SQLServerUtil**: The repository's collection of utilities for retrieving info from system views. [`README.md`]

6. **DMVs (Dynamic Management Views)**: SQL Server views that provide internal server state information. [Various .sql files]

7. **SessionMonitor**: PowerShell script that displays real-time information about active sessions. [`Tools/EZMonitor/SessionMonitor.ps1`]

8. **EZMonitor**: Collection of tools for simplified monitoring of SQL Server activities. [`Tools/EZMonitor/`]

9. **Trace Flag**: Configuration that modifies SQL Server behavior, set via DBCC TRACEON. [`DBCC/Trace Flag.sql`]

10. **DBCC Command**: Database Console Command for maintenance and diagnostic tasks. [`DBCC/DBCC Command.sql`]

11. **SQL Memory Model**: Memory management architecture used by SQL Server. [`Memory/System Memory.sql`]

12. **Page Life Expectancy (PLE)**: Time in seconds a page stays in buffer pool; lower values indicate memory pressure. [`Performance Monitor/README.md`]

13. **DACPAC**: Data-tier Application Package for deploying database schema. [`CI_CD/Azure DevOps/Build_DBProject.yml`]

14. **ProjectDB**: Sample database project with schema definitions and deployment settings. [`Database Project/ProjectDB/`]

15. **xSQLServer**: PowerShell DSC module containing resources for SQL Server management. [`PowerShell/DSC/Install-SQLServer.ps1`]

16. **Datadog Agent**: Monitoring agent deployed as Azure Container Instance to collect SQL metrics. [`Datadog/Azure Container Instance/`]

17. **Blocking Session ID**: SPID of a session that is blocking another session. [Various .sql files]

18. **sys.dm_exec_requests**: DMV that returns information about each request executing in SQL Server. [Various .sql files]

19. **sys.dm_os_waiting_tasks**: DMV that returns information about waiting tasks. [Various .sql files]

20. **sys.dm_exec_sql_text**: DMV that returns SQL text associated with a SQL handle. [Various .sql files]

21. **Buffer cache hit ratio**: Percentage of pages found in memory; important performance counter. [`Performance Monitor/README.md`]

22. **Wait Statistics**: Data about what SQL Server sessions are waiting for; key for performance troubleshooting. [`Wait/`]

23. **DBCC MEMORYSTATUS**: Command replaced by DMVs for memory information. [`Memory/DBCC MEMORYSTATUS 相当の DMV.sql`]

24. **Index Usage Statistics**: Data about how indexes are being used in the database. [`Index/`]

25. **AlwaysOn Counters**: Performance counters specific to Availability Groups. [`Performance Monitor/README.md`]
