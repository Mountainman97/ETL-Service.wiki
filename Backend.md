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