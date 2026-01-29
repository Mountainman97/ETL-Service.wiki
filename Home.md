Here we explain the Backend of the ETL-Service with its modular structure.

## Task Description

The ETL service is responsible for executing ETL processes in an automated and highly parallelized manner. Here, we define an ETL process where a SQL database makes the service configurable and traceable through log tables. The service is to be programmed in C#.NET and run as a service on a Windows server. At a later stage, the service may be enhanced with a GUI for configuration purposes and potentially for generating reports.

## Backend

Two Microsoft SQL databases are maintained in the backend. One is ETL.NET, which handles the configuration and logging of the service. The other is ETL.NET_stage, which contains the transferred data.

### ETL.NET_stage

This database includes staging tables, which hold the imported data. It distinguishes between transaction data (STDB) and master data (STDS) tables within the transformation schema.

### ETL\.NET

#### Service Configuration

To configure the service, the `conf.Konfigurationsparameter` table is used. Each parameter is assigned a _type_, _value_, and _minimum_ and _maximum values_.

Configurable parameters include:

- `Debug`: enables additional output
- `LogInterval`: number of minutes the service waits before writing an interim log
- `Anzahl_ETL_Threads`: number of threads the service is allowed to execute in parallel

#### ETL Process Configuration

To set up an ETL process, the following tables and their dependencies are required:

<img alt="ER_config" src="https://github.com/user-attachments/assets/1310ec97-e30f-4d7d-854c-6d15ffafc54d" />

##### Workflow (ETL_Workflows)

- Master package specified by `ETL_Pakete_ID` $\rightarrow$ `ETL_Pakete`
- Fallback package specified by `ETL_Fallback_Pakete_ID` $\rightarrow$ `ETL_Pakete`
- Associated schedule by `ETL_Zeitplaene_ID` $\rightarrow$ `ETL_Zeitplaene`
    - [Scheduler](#scheduler)
- `Uebernahme_von` - `Uebername_bis`: define which time region should be read
    - if only `Uebernahme_von` is given the period is set from then to execution time
- `Uebernahme_Tage_Rueckwirkend`: defines the number of days to retrieve from execution time backwards (expects `Uebernahme_von` and `Uebername_bis` to be `NULL`)
- Set `Ist_Aktiv`to 1 to execute workflow
- `Parallelsperre`: ensures standalone execution of workflow when necessary

###### Email (conf.Email_Verteiler_Workflow)

- describes for which Workflow an email should be send to what receiver (possible in CC), also only for errors
- `ETL_Workflow_ID`: Workflow to define for
- `Empfaenger`: Email-Adress of receiver
- `CC`: set to true if **Empfanger** shall be set in CC
- `Nur_Fehler`: set to true if receiver only receives mail when workflow has failed
- `Ist_Aktiv`: enables turning on and off mailing for this address

##### Packages (ETL_Pakete)

- Defines restrictions for _source_, _target_, or _none_ $\rightarrow$ `Paket_Quell_Ziel_Einschraenkung`
    - **TODO**: Not Implemented Yet $\rightarrow$ maybe remove
- `Mandantenbezug` indicates tenant association if set to 1
    - **TODO**: Not 100% implemented yet
- `Parallelsperre`: ensures standalone execution of package when necessary
- Definition of package dependencies is specified in `ETL_Paket_Abhaengigkeiten`

##### Dependencies (ETL&#95;Paket&#95;Abhaengigkeiten)

- Used to define hierarchies between packages and execution sequences
- `ETL_Pakete_ID`: Affected package
- `Vorlauf_ETL_Pakete_ID`: Required package to be completed first
- Relation can be en/disabled using the `Ist_Aktiv` attribute
- `ETL_Workflow_ID`: needed to associate relation to different workflows

##### Configurations (ETL_Konfigurationen)

- Defines source and target connections
- `Quell_ETL_Connections_ID`: Connection for data reads $\rightarrow$ `ETL_Verbindungen`
- `Ziel_ETL_Connections_ID`: Connection for data writes $\rightarrow$ `ETL_Verbindungen`
- Connection strings and connection information can then be retrieved under `ETL_Verbindungen`

##### Realization (ETL&#95;Paket&#95;Umsetzungen)

- Configured through `ETL_Konfigurationen_ID` $\rightarrow$ `ETL_Konfigurationen`
- `Parallelsperre`: ensures standalone execution of realization when necessary
- A number of `Anzahl_Parallele_Schritte` steps can be executed simultaneously
    - If this number exceeds the service's maximum thread count, the maximum thread count is used as the limit

##### Dependency between Realizations and Packages (ETL&#95;Pakete&#95;Paketumsetzungen)

- Defines which realization belongs to which package
- Enables reusing realization within multiple packages
- Maps `ETL_Pakete_ID` to `ETL_Paket_Umsetzungen_ID`
- `Paketpriorisierung` defines execution order or realizations
- `Mandanten_ID`: needed to determine the correct connections
- Relation can be en/disabled using the `Ist_Aktiv` attribute
- `ETL_Workflow_ID`: needed to associate relation to different workflows

##### Package Steps (ETL_Paketschritte)

- `Parallelsperre`: ensures standalone execution of step when necessary
- `Zeitscheibe`: signals that the step should be executed using the time-slicing method, meaning data will be processed on a monthly basis
- `Aufgabentyp`:
    - *SQL*: Execute SQL commands/queries
    - *EXCEL*: Transfers data from/to EXCEL files
    - *CSV*: Transfers data from/to CSV files
- `Befehlstyp`: What kind of task to execute?
    - *COPY*: Executes a SQL query and transfers data to the target table
    - *SQL_TARGET*: Executes a SQL command without transfer
    - *TRANSFER*: Transfers data from EXCEL to target table
    - *TEST*: Dummy function that waits for given seconds
- `Befehl`:
    - A number for `TEST`, representing the wait time in seconds
    - SQL command (without "return") for `SQL_TARGET`
    - SQL query (with "return") for `COPY` (to be transferred to the target)
    - File path containing the Excel files and column mapping for `TRANSFER`
- Either data is written to the `Zieltabelle` or the command is executed
    - **NOTE**: this field can also include multiple tables seperated by a komma (Example: Tale1,Table2,Table3) $\rightarrow$ this enables the granted execution of transformations that can write into multiple tables
- Both `Zieltabelle` and `Quelltabelle` are used to guarantee exclusive access to tables (read/write)

#### Package Step Parameters (ETL_Paketschritt_Parameter)

- Can be used to add additional parameters to step execution
- Implemented attributes:
    - *Kopfzeile* (header): wether or  not write the header to CSV Files
    - *Trennzeichen* (delimiter): the delimiter used within CSV Files
    - *Zahlenformat* (numberFormat): the format to write numbers
    - *Datumsformat* (dateformat): the format to write dates
    - *Textqualifier* (stringqualifier): character to use to signalize string
    - *Escapecharacter*: character to use to escape in strings
    - *Leerwert* (null value): string to write when NULL value occurs

##### Dependency between Package Step and Package-Step-Parameter (ETL&#95;Paketschritte&#95;Paketschritt&#95;Parameter)

- Defines which parameter belongs to which step
- Enables reusing and using multiple parameters for steps
- Maps `ETL_Paketschritte_ID` to `ETL_Paketschritt_Parameter_ID`
- Relation can be en/disabled using the `Ist_Aktiv` attribute
- `ETL_Workflow_ID`: needed to associate relation to different workflows

##### Dependency between Realizations and Package Steps (ETL&#95;Paketumsetzungen&#95;Paketschritte)

- Defines which package step belongs to which realization
- Enables reusing packages steps within multiple realizations
- Maps `ETL_Paketschritt_ID` to `ETL_Paket_Umsetzungen_ID`
- `Schritt_Reihenfolge` defines execution order of steps
- Relation can be en/disabled using the `Ist_Aktiv` attribute
- `ETL_Workflow_ID`: needed to associate relation to different workflows

#### Schedule Configuration

Schedules in `ETL_Zeitplaene` define when and how often workflows run. A `Anfangsdatum` and optional `Endedatum` determine execution validity. Only within this timespan the workflow is executing. In case of no end date, the workflow is executed until service stops or workflow is deactivated.

If the workflow is to be executed without specific restrictions at a fixed interval, a `Zeitplan_Intervalle_ID` greater than 1 must be specified. This allows for intervals such as "Daily," "Weekly," etc. If 1 is used, the additional constraints of this table will be utilized to calculate the next execution.

Additionally, a `Startzeit` must be specified. This will always be used as the reference point in the execution calculation.

Additional settings, influencing the executiontime, include:

- `Tageswiederholung` **or** `Wochenwiederholung`: only one of them can be greater than 0
    - If greater than 0, a repetition will be scheduled in the corresponding period
- `An_jedem_Tag` and `In_jedem_Monat`:
    - If one or both entries are set to True, no further execution restrictions will be added
    - If either or both are not True, the attributes `Montag`-`Sonntag` and `Januar` to `Dezember` will be considered, and execution will only occur on those days where the entry is True
- `Woche_des_Monats`: $[0, 5]$
    - Executes the workflow only in the specified week of the allowed months, provided that a day of the week is allowed
    - If 0 is specified, this argument is not considered
- `Monatsletzter`: Executes the workflow on the last day of the month, provided that the month and day are allowed
- `Sofort_Ausfuehrung`:
    - Triggers direct execution when the service starts
    - After the first execution, the remaining schedule will be followed

#### Logging

To monitor the operation of the service, additional tables are used for logging. These are related as follows:

<img alt="ER_logging" src="https://github.com/user-attachments/assets/c79cdacd-bd40-4569-b8c7-fcb8cee709b7" />

Based on the **calculated execution time**, all workflow executions are logged in `ETL_Zeitplan_Ausfuehrungen`. The expected execution time is recorded during the calculation and completed during the execution with `Startzeitpunkt`, `Endzeitpunkt`, `Ausgefuehrt` and `Erfolgreich`.

In addition, for each run of a **workflow**, a process run is recorded in `ETL_Prozesslaeufe`. This indicates which workflow is scheduled to start at what time, has started, and has ended, as well as whether it was started and completed successfully. A similar structure applies to the **packages** in the `ETL_Paket_Prozesslaeufe` table, which are linked to their respective package ID and the parent process run (`ETL_Prozesslaeufe_ID`).

At the level of **realizations**, the process of each realization is recorded in `ETL_Paketumsetzung_Prozesslaeufe`. This associates the process with the *ETL_Prozesslauf*, *ETL_Paket_Prozesslauf* and *realization*, and it also lists the timing data. Additionally, the configuration and the connections to the source and target are noted. We also record the parent `ETL_Prozesslaeufe_ID` and `ETL_Paket_Prozesslaeufe_ID`.

Finally, at the **package step level**, the process is recorded in `ETL_Paketschritt_Prozesslaeufe`. This references the parent *ETL_Prozesslaeufe*, *ETL_Paket_Prozesslauf*, *ETL_Paketumsetzung_Prozesslauf*, and the *Paketschritt_ID*, as well as the timing data.

Based on the Prozesslauf_IDs, the service logs messages in `ETL_Meldungen`, indicating which tasks the service is currently processing. Additionally, errors are tracked in `ETL_Fehlermeldungen`. This aims to facilitate simple and quick error analysis using various attributes (messages, stack trace, etc.).

## Service

The C#.NET service should enable highly parallelized execution of ETL processes. This execution should be optimized as much as possible through configurations from the backend. It must ensure minimal resource consumption while guaranteeing rapid data processing. Additionally, the service must prevent multiple parallel processes from writing to the same tables. There should also be an option to execute processes in a standalone mode, where further parallel executions are locked. If a manual or automatic lock exists, the order of execution must be preserved (for example, through queues). Moreover, the service should support a time-slicing mechanism for handling extremely large data volumes.

### Requirements

- Highly parallel
- Configuration through Backend
- Optimization for data transfer
    - Minimizing ressource consumption
    - High data transfer speed
- Parallellocks
    - Manuel (lock of processes for stand-alone execution)
    - Automatic (lock of processes when multiple process try to access the same table)
    - Guarantee the correct execution order when resolving locks (queues)

### Important Used Functionalities

#### Semaphores

To design the process to be highly parallel, we must ensure that only one process accesses certain variables, etc., at a time. To achieve this, we use the so-called semaphore ([SemaphoreSlim (C#)](https://learn.microsoft.com/de-de/dotnet/api/system.threading.semaphoreslim?view=net-8.0)). We utilize it for two purposes:

1. Exclusive Access to Variables (one semaphore per variable)
2. Execution Locking (Parallellock)
    - The first process that can run in parallel acquires the semaphore (all subsequent processes cannot)
    - The last process running in parallel releases the semaphore
    - A process that should run exclusively (lock) must acquire the semaphore
        - It will wait until all running processes are completed
    - When the locked process finishes, it always releases the semaphore afterward

Setting and releasing semaphores is critical and can cause issues. If semaphores are not released correctly, processes can interfere with each other, the overall process can end up in a deadlock, and a restart of the service may be necessary. Similarly, performance can be impacted. It should always be ensured that semaphores are used only as long as absolutely necessary.

#### Windows-CredntialManager

To enable the service to send a result/info email, a secure authentication for the mail server has been set up in the Windows credentials. This authentication must exist on the respective system to successfully send an email.

#### Environmentvariables

To define in which environment (Production, Test, or Development) the service is executed, 3 environment variables must be set:
- `<ServiceName>_Stage`: Identifier for Service Version (e.g., `PROD`, `TEST`, `DEV`, `IOP`)
- `<ServiceName>_datasource`: Combination of server and Server Instance
- `<ServiceName>_user`: Database user to use in target
- `<ServiceName>_pwd`: Password of database user in target $\leftarrow$ **mandatory!**
- `<ServiceName>_db`: Database to use in target

This enables flexible execution of the service at different levels without the need to compile the code for a specific environment. To set the environment variables, the following command can be used in CMD with administrator privileges: `setx <ServiceName>_... "Value" /M` (e.g., `setx ETLService_DEV_user "ETL-User" /M`)

#### Registryentries

When installing the service, the installation can receive a commandlineparameter that determines the servicename (`/ServiceName=<Servicename>`). If the service shall be called ETLService, the parameter can be ignored. If service was installed with special name the name also needs to be given when uninstalling it. Otherwise the ETLServicewill be uninstalled.

The Servicename also impacts the environmentvariables which start with chosen servicename.

### Modules

In the following, we describe the four main modules and their functionalities. This aims to provide a comprehensive insight into the functionalities of the modules. In the following image, you can see the general structure of the modules and their connections. Each module consists of a fundamentally similar structure with four necessary procedures: `Init` $\rightarrow$ `Start` $\rightarrow$ `Finish` and `Abort`.

<img alt="Ablauf_grob" src="https://github.com/user-attachments/assets/21e08a17-a2f9-4e91-b007-750507f45b08" />

**INIT**: The goal here is to prepare the corresponding module for execution. This includes:
- Generating the prozess run ID
- Waiting in the queue if other processes are blocking the execution
- Setting the flag to block execution if required for this process
- Waiting until no locks are active
- Incrementing the counter for executing modules at the level (including acquiring the semaphore to lock execution)
    - At this point, it is also determined whether a semaphore needs to be taken (see the graphic below in the Finish section)

After the completion of the Init function, the module is automatically started.

**START**: Depending on the module, this function ensures that the corresponding child modules are started or that the actual task is initiated. This principle can be followed in the image below. The module-specific function in Start will be described in more detail later. Upon successful completion, the `Finish` function is automatically called.

<img alt="ETLZusammenhaenge" src="https://github.com/user-attachments/assets/40de99da-8fb5-4e3f-93a7-d50b373bcfcb" />

**FINISH**: The goal is to carry out all necessary follow-up actions for the module. This includes removing lock flags (if previously set) and decreasing the counter for executing modules (which automatically releases the semaphore for the level as well, based on the subsequent graphic). Depending on the module, it may also be necessary to remove the module from the lists of the parent module.

<img alt="SemaphoreManagementDecision" src="https://github.com/user-attachments/assets/e45c3043-595a-4b07-ba7b-0942abed2327" />

**ABORT**: This is the function that is called in the event of an error and is intended to ensure that all started and future tasks are terminated or not executed, and that necessary variables are reset. This includes, among other parts, potentially decreasing the execution counters to release any semaphores. Depending on the module, this function may also include other elements.

**Error Handling**: In the event of an error, it is propagated up to the workflow. The workflow catches the error and aborts itself (Abort $\uparrow$). This, in turn, triggers the cancellation of each started package, which subsequently terminates the realizations, and these in turn stop the steps.

<img alt="Errorhandling" src="https://github.com/user-attachments/assets/3836068d-c39d-45ba-bb57-799799e7d237" />

If an unexpected error occurs during error handling, we cannot guarantee safe continuation. The service will then terminate with error code 17. If it is not possible to set all scheduled executions to "ended," the service will terminate immediately with error code 44.

| Errorcode| Meaning |
|--|--|
| 17 | ETL-Service needs to be stopped due to errors while error handling |
| 44 | The termination of all scheduled executions in the database has failed |
| 77 | An error occured while stopping the service |

#### Workflow

##### Lifecycle

To ensure a structured and controlled execution of multiple workflows, workflows have a lifecycle. This allows us, for example, to limit the number of workflow classes created, as we can simply reuse them once they have been executed.

Every newly created workflow is classified as **Unknown**. Once the new or existing workflow is rescheduled by the scheduler, its status changes to **Scheduled**. In this state, it is regularly checked for execution, and when it is about to be executed, its status is updated to **Initializing**. It remains in this state until the execution actually begins, at which point it changes to **Executing**. Depending on the outcome of the execution, the workflow will then be updated to either **Finished** (successful execution) or **Failed**.

**Important**: The workflow can only be in either Finished or Failed status. If the workflow is executed again, it remains in the list (as **Finished** or **Failed**) and is reintegrated after the execution.

<img alt="Workflow_Lifecycle" src="https://github.com/user-attachments/assets/7dc1fe35-f3ff-4667-87b8-35af723967b3" />

##### Functionalities

In addition to the previously described procedures (Init, Start, Finish, Abort), the workflow also implements the **Create** function, which is called during creation or rescheduling. This function ensures that the `ZeitplanAusfuehrungen_ID` is set within the workflow, and the workflow is marked as **_Scheduled_**.

Once the workflow is started, it is set to **_Executing_** and creates the master package, which it then executes. Only after the master package has completed will the workflow itself be finished. When the workflow has been successfully completed, all logging lists, the ProzesslaeufeIDs, and the ZeitplanAusfuehrungen_ID are reset. This ensures that we can guarantee a correct re-execution of the workflow and allows the workflow object to be reused.

**ABORT**: In addition to the previously described procedure in the event of an abortion, the workflow must also wait for not only all packages to complete, but also for all started threads and processes to finish. Once this is accomplished, the workflow is set to **_Failed_**. Additionally, all logging lists, the ProzesslaeufeID, and the ZeitplanAusfuehrungenID must be reset to ensure a correct next execution.

<img alt="Ablauf_detail_Workflow" src="https://github.com/user-attachments/assets/ec81e9e5-e70c-4a37-bed1-2fb0b2835f92" />

#### Package

In addition to the four basic functions, the package also implements two additional functions. During the initialization of the package, dependent packages need to be checked. This is done in `HandleDependencies`. In this function, any packages that must be executed beforehand are run, and the package waits for their successful execution. Each dependent package is also listed in the workflow.

During the execution of the package, the main task is to correctly start the realizations. To achieve this, the function `HandleRealizations` has been developed. This function creates and executes realizations based on their prioritization. Realizations with the same priority are started simultaneously. If a realization has a lower priority, the execution waits for the completion of the previously executed realizations. Once all realizations have been successfully executed, the package can be completed.

<img alt="Ablauf_detail_Package" src="https://github.com/user-attachments/assets/edf1c99a-9d62-40a2-a54b-816bb8a2df1d" />

#### Realiztation

The general execution of the realizations proceeds as previously described. In the case of explicit execution (`Start`), the read steps are first created. After all steps exist, they are initialized sequentially, and the execution waits for the completion of the initialization of each step. The sequential nature is important here, as we must consider the order and parallel locking. If a step must wait during initialization, subsequent steps will also be executed later. Once all steps have been successfully executed, the realization can be completed.

<img alt="Ablauf_detail_Realization" src="https://github.com/user-attachments/assets/05cccab6-271a-493a-bf6a-db485323645a" />

#### Step

When executing a step, several important points must be considered:

**INIT**: During the initialization of the package step (if it does not lock), it must wait on various conditions (all other modules only wait for an unlocked state or the locking of the process):
- Unlocked State: The step must wait until any locks are released.
- Limit for Concurrent Package Steps: This limit must not be exceeded, as defined in the realization.
- Limit for Concurrent Threads: This limit must not be exceeded, as defined in the processor.
- Tables Availability: The tables to which data is to be written or read must not be currently in use (this is stored in the processor and workflow).

**START**: The package step must first read all necessary connection configurations. These can be retrieved from the database using a configuration ID (`GetPackageConnections`). Additionally, the command to be executed must be checked for possible placeholders and replaced if necessary (`ReplacePlaceholder`). This is important because some queries are designed to be variable, for example, based on time periods.

**Current Funtional Capabilities (`Execute`)**:

- Dummy Function: This can be used to implement test steps that wait for a specified time (simulating the execution of a normal package step) $\rightarrow$ `RunDummy`
    - _Task Type_: Arbitrary (not considered)
    - _Command Type_: TEST
    - _Command_: <Integer> (time in seconds to wait)
- Execute a Query on a Target Database (`ExecuteCommand`): This does not pull data from a source
    - _Task Type_: SQL
    - _Command Type_: SQL_TARGET
    - _Command_: SQL command to be executed (e.g., a `TRUNCATE` statement)
- Transfer Data from a Source Database to a Target Database (`CopyData` & `CopyDataTimesliced`)
    - _Task Type_: SQL
    - _Command Type_: COPY
    - _Command_: SQL command to be executed on the source database to retrieve data
- Transfer Data from an Excel File to a Target Database (`TransferDataFromExcelToDB`)
    - _Task Type_: EXCEL
    - _Command Type_: TRANSFER
    - _Command_: File path where the Excel file to be transferred and a column mapping are located
- Transfer Data from the DB to a CSV File (`TransferDBToCSV`)
    - _Task Type_: CSV
    - _Command Type_: TRANSFER
    - _Command_: SQL Command to extract the wanted data from DB
    - _Target Table_: Path to CSV File to write data to

<img alt="Ablauf_detail_Step" src="https://github.com/user-attachments/assets/bf7194a1-d8ad-4e20-a0d8-d10fd365799e" />

### Scheduler

The scheduler is responsible for determining which workflows should be executed and when. It must take into account the conditions defined in ETL_Zeitplaene. Based on this, the next execution is recorded in ETL_Zeitplan_Ausfuehrungen, and the processor decides whether a workflow needs to be started or not.

#### Basic Functionality

The primary task of the scheduler is to calculate the next execution time for all active workflows (`GetWorkflows`). The scheduler also checks if any workflows have been disabled. Ultimately, it returns a list of workflows that are ready to be started. If an error occurs while calculating the execution time of a workflow, that error is added to an error list. This error list is logged at regular intervals, provided it contains entries for the affected workflows. The scheduler plays a crucial role in ensuring the efficient and timely execution of ETL processes, while also maintaining a record of any issues that may arise during scheduling.

An overview of how workflows are scheduled or descheduled can be found in the following diagram:

<img alt="DecisionMakingWorkflowScheduling" src="https://github.com/user-attachments/assets/7e259c77-8282-47bc-a19d-0855332490d5" />

This visual representation provides a clear understanding of the conditions and triggers that dictate the scheduling status of each workflow.

#### Calculation of Executiontimes

1. Extract all necessary information from `ETL_Zeitplaene` and `ETL_Zeitplan_Intervalle` (`GetTimeplanInformation`)
2. Direct execution and not yet executed? $\rightarrow$ Return the current time (`CheckDirectExecution`)
3. Manual schedule or interval schedule? (`GetExecTime`)
    - Manual (`CalculateNextManualExecution`)
        - Calculate the months in which execution is allowed (`ExtractTimesToExecuteOn`)
        - Calculate the days on which execution is allowed (`ExtractTimesToExecuteOn`)
        - **A**: If the last day of the month is enabled: calculate the next last day of the month for allowed months (`GetLastOfMonth`)
        - Calculate the time between executions (`CalculateTimeBetweenExecutions`)
        - Weekly repetition? (only if no daily repetition)
            - Create a mapping of weekdays and execution times (`GetWeekRepetitionMapping`)
        - Calculate the next month and year in which execution may occur (`GetNextYearMonthToExecute`)
        - **B**: If a specific week of the month is specified (`GetFirstDateofExecutionInWeek`, `GetWeekDates`, `GetNextFirstDateInWeek`)
            - Calculate the first execution opportunity for the chosen week
        - **C**: Otherwise: (`GetNextTheoreticalStart`)
            - Define the first possible date
            - Keep adding time (based on weekly repetition, etc.) until the time is in the future and the month and weekday are allowed
        - Next execution from last of the month (A), first execution in week (B), and next calculation (C) (`GetNextExecutionDate`)
    - Interval
        - Keep adding interval minutes until the calculated time is in the future
4. If the workflow is already scheduled $\rightarrow$ Update the requested time (`GetWorkflow`)

<img alt="Ablaufdiagram_Scheduler" src="https://github.com/user-attachments/assets/d28726b9-8eec-4424-81cf-67d1804edbc8" />

