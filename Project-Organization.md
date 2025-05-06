# Project Organization

The repository is organized by functional areas, with each directory focusing on a specific aspect of SQL Server management and monitoring:

## Core Systems and Services

1. **Blocking Chain Monitoring**
   - `Lock/BlockingChain.ps1`: A PowerShell script that identifies and reports on blocking chains within SQL Server instances
   - Uses recursive queries against system views to build a visual representation of blocking relationships
   - Outputs JSON-formatted data with blocking session details including SQL text and resource information

2. **SQL Database Managed Instance Tools**
   - `SQL Database Managed Instance/Set-MIPortForward.ps1`: Configures port forwarding to Azure SQL Managed Instances
   - Uses Windows `netsh` commands to create port forwarding rules
   - Queries system views in the MI to determine the correct endpoint information

3. **DMV Query Collection**
   - Various `.sql` files organized in directories such as `Query/`, `Lock/`, `Wait/`, `Index/`
   - Retrieves information from system views and DMVs for different aspects of SQL Server operation
   - Main entry point is through execution of individual SQL scripts

4. **Real-time Session Monitoring**
   - `Tools/EZMonitor/SessionMonitor.ps1`: Monitors active SQL Server sessions in real-time
   - Displays information about queries, resource usage, and wait statistics
   - Uses PowerShell's Out-GridView for an interactive display of session data

5. **Performance Counter Reference**
   - `Performance Monitor/README.md`: Comprehensive documentation of performance counters
   - Organized into OS, SQL Server, and AlwaysOn categories
   - Includes recommended thresholds and interpretation guidance

6. **DBCC and Trace Flag Reference**
   - `DBCC/Trace Flag.sql`: Documents trace flags for modifying SQL Server behavior
   - `DBCC/DBCC Command.sql`: Reference for DBCC commands used for administration and troubleshooting
   - Includes usage examples and compatibility information

7. **Database CI/CD Pipeline**
   - `CI_CD/Azure DevOps/Build_DBProject.yml`: Azure DevOps pipeline for database projects
   - Builds and deploys database projects using DACPACs
   - Integrates with Datadog monitoring via containerized agents

## Main Files and Directories

- `Lock/`: Contains scripts related to locks and blocking, including the high-priority `BlockingChain.ps1`
- `SQL Database Managed Instance/`: Tools for working with Azure SQL Managed Instances
- `Performance Monitor/`: Documentation of performance counters for monitoring
- `DBCC/`: References for DBCC commands and trace flags
- `Query/`: Scripts for retrieving information about running queries
- `Wait/`: Scripts for analyzing wait statistics
- `Index/`: Scripts for monitoring index usage and maintenance
- `Memory/`: Scripts for analyzing memory usage
- `Tools/EZMonitor/`: Real-time monitoring tools
- `CI_CD/`: CI/CD pipeline configurations
- `Datadog/`: Datadog monitoring integration
- `Database Project/`: Example database project with schema definitions
- `PowerShell/`: PowerShell scripts for various SQL Server operations
- `README.md`: Main documentation file providing an overview of the repository

## Main Functions and Classes

1. **BlockingChain.ps1**
   - Uses recursive CTEs to identify blocking chains
   - Main functionality: Detects and reports on sessions blocking other sessions
   - Outputs JSON with blocking hierarchy information

2. **Set-MIPortForward.ps1**
   - Main function: Configures port forwarding to Azure SQL Managed Instances
   - Uses `netsh interface portproxy` commands
   - Queries SQL MI system views to get endpoint information

3. **SessionMonitor.ps1**
   - Main function: Continuously monitors active SQL sessions
   - Uses DMVs to collect session information
   - Displays results in a PowerShell Grid View

4. **Install-SQLServer.ps1**
   - PowerShell DSC configuration for SQL Server installation
   - Uses the `xSQLServer` DSC module
   - Defines Configuration blocks for LCM and SQLServer

5. **SQL Query Scripts**
   - Various SQL scripts that query DMVs for system information
   - Most scripts follow a pattern of joining several system views to provide comprehensive information
   - Scripts are organized by functional area (locks, waits, queries, etc.)
