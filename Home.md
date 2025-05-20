# Distributive versions
There are 4 different versions: 32 and 64-bit, with encryption support and without and 64-bit version with scripting/encription.<br>
The encryption versions use modified sqlite3.dll from [SQLite3 Multiple Ciphers](https://utelle.github.io/SQLite3MultipleCiphers/). The no-encryption versions use standard library. Both `sqlite3.dll` libraries are built from source by [mingw64](https://www.mingw-w64.org/)-compiler.<br>

Windows 10 has incompatible library (e.g. [#25](https://github.com/little-brother/sqlite-gui/issues/25), [#123](https://github.com/little-brother/sqlite-gui/issues/123), [#125](https://github.com/little-brother/sqlite-gui/issues/125)) for [editor control](https://docs.microsoft.com/en-us/windows/win32/controls/rich-edit-controls). That is why `msftedit.dll` from Windows 7 was added to distributives.<br>

# Comparison with another SQLite editors
The most popular solutions are [DB Browser for SQLite (DB4S)](https://sqlitebrowser.org/) and [Sqlite Studio](https://sqlitestudio.pl/). They both are great, robust and cross-platformed. If you need mostly to edit table data then DB4S is your choice. If you also work with queries, Sqlite Studio is more suitable for you. If you work with another databases e.g. [PostgreSQL](https://www.postgresql.org/) or [MySQL](https://www.mysql.com/) then take a look at [HeidiSQL](https://www.heidisql.com/), [DBeaver](https://dbeaver.io/) and extremely powerfull and paided [DataGrip](https://www.jetbrains.com/datagrip/).

But if you find UI of these editors are overcomplicated then try sqlite-gui. Despite the fact that sqlite-gui doesn't have some basic features (you can't edit table structure and UI supports only English), it compensates them by many others. 

<details>
  <summary>Each software use own way to work with data/resultset with over thousands rows</summary>

  * sqlite-gui cuts rows by limit. The default value is `10 000`. Can be increased in settings.
  * DB4S wraps an original query to `with t as (...) limit N offset K` to get data only for a visible part. Plus executes an query to get row count `with t as (...) select count(*) from t`. If the original query is complex (with joins and materialized sub-results), it hit the performance by executing query multiple times.
   For a simple query e.g. `select * from t where id between 30 and 6000` (without `order`-clause) it's a fastest solution.
  * SQLiteStudio uses the same technique as DB4S for paggination by `1000` rows.
</details>


If sqlite-gui is not simple enought then try [sqlite-x](https://github.com/little-brother/sqlite-x).

# AI assistance
The app use a free [Pollinations.AI](https://github.com/pollinations/pollinations)-service to provide the next AI features:
* Query and runtime errors explanations;
* Fixing errors in an query;
* Query formatting;
* Chat with AI.

![изображение](https://github.com/user-attachments/assets/4dc44b28-731b-48a4-afb9-146a4eafdb9f)<br>
<i>You can enable/disable some features from a statusbar AI-menu.

Most operations require several requests to AI provider, but Pollinations.AI has rate limit as 1 request per 3 sec. So the answers are a little bit slow and sometime the app freezes. For that reason autocomplete by AI is not supported. If you have a paid OpenAI account then you can switch the app to using it.

All messages between the app and AI-provider can be found in `ai_messages` in `prefs.sqlite`.

<details>
  <summary>How to configurate AI</summary>

  ### Parameters stored in `prefs`-table
| name |default|description |
|---|---|---|
|ai-model|`openai-large`| Using LLM-model. You can obtain a model list [here](https://text.pollinations.ai/models).|
|ai-api-url|`text.pollinations.ai/openai`|AI service provider|

| ai-request-attempt-count|3||
| ai-delay-between-requests|2000|ms|
| ai-request-timeout|5000|ms. Increase if you have `AI service is unavalable`-error too often.|
| ai-fix-attempt-count|3||

### Prompt configuration in `ai_config`-table
The app uses OpenAI-style interaction with AI. The app can configurate a context by sending `system`-prompts. User's requests are wrapped in a predefined prompts and sent as `user`-messages.<br>
You can specify prompts for any model. If there is no prompt for a current model then the prompt for `default`-model will be applied.

Prompts are written in English by default and that is why some operation e.g. `Query explanation` returns answers in English. You can rewrite the prompts in your language to get answers in your language but be sure that current LLM-model supports it. The default `openai-large` works perfectly with many languages.

Any interaction starts by sending a system `default-init-prompt`-prompt to define a context. if AI doesn't have access to a database then `default-no-access-init-prompt` are used. You can specify separate init prompts for each of `chat`, `execute`, `explain`, `format` and `fix-error` operations. By default only `chat` has it. The template for `prompt-id` is `<action><-no-access|>-init-prompt`.

If AI has access to the database then you should mention `GET:` and `QUERY:`-marks in AI answers.<br>
If AI doesn't have access then it's a good idea to pass a list of tables and function as the initial context by `{{TABLES}}` and `{{FUNCTIONS}}`. There is no need to send it if the access is granted because AI model can obtain this data itself from `sqlite_master`-table.

 ### How to change AI service provider
The app sending OpenAI-compatible requests to url defined by `ai-api-url` in `prefs`-table. [OpenAI requires](https://platform.openai.com/docs/api-reference/authentication) auth information in HTTP-headers.
```
Authorization: Bearer $OPENAI_API_KEY
OpenAI-Organization: YOUR_ORG_ID
OpenAI-Project: $PROJECT_ID
```
You should set it up in `ai_config`-table as a value for `request-headers`-key.

:warning: This feature wasn't tested. If you have some troubles, let me know.
</details>

# Charts
The query result can be viewed as a chart. There are several types of the chart: `lines`, `dots`, `areas`, `histogram` and `bars`. For example, the data below can be viewed as `lines` with `sale_dates` as axis-X and `items` and `revenue` as Y-values or as `bars` group by `city` and bars - `items` and `revenue`.

| city | sale_date | items | revenue | comment |
|---|---|---|---|---|
|Moscow|2021-05-29|10|100|aaa|
|London|2021-05-30|7|200|bbb|
|Paris|2021-05-27|14|150|NULL|
|Berlin|2021-05-31|20|250|ccc|
|Cairo|2021-05-24|18|NULL|NULL|

<details>
  <summary>Try examples for yourself</summary>
  
  ```sql
  select 'Moscow' city, '2021-05-29' sale_dates, 10 items, 100 revenue, 'aaa' comment
  union all
  select 'London', '2021-05-30', 7, 200, 'bbb'
  union all
  select 'Paris', '2021-05-27', 14, 150, NULL
  union all
  select 'Berlin', '2021-05-31', 20, 250, 'ccc'
  union all
  select 'Cairo', '2021-05-24', 18, NULL, NULL
  ```
</details>

Keep in mind
* The text columns are ignored
* Dates should have `YYYY-MM-DD` or `YYYY-MM-DD HH:MI` (the separator can be any: `.`, `/` or `-`) format.
* A chart is builded by a grid data and therefore is limited to 10 000 points.

# Pinned resultsets
You can keep a resultset between queries or even app runs. Just pin a required resultset for it.<br>
Use `-- <caption>` before an query to give the pinned tab a special name. 

![pinned_results](https://github.com/little-brother/sqlite-gui/assets/20204037/5c548a30-306d-41ca-8023-8b45cdab98a8)

The data of resultsets is stored in prefs.sqlite on app closing.

# Quick references

If you have `id` in `table B` that referenced to a row in an another `table A` then you can view this row by `Alt + Click`. You can set returned data in `Database` > `Adjust references`-dialog. If you want to set references for attached databases (non-main schemes) then you should edit `refs`-table in `prefs.sqlite` manually.
  Column | Description
  ------------ | -------------
  dbname | Database filename e.g. test.sqlite
  schema | Schema of `table B`. Usually it is `main`.
  tblname| `Table B` name
  colname| `Table B` colname
  refname| Hint title
query | Query that will be executed by `Alt + Click`. Commonly the query returns all columns from `table A`.<br>Example: `select * from "main"."customers" t where t."id" = ?1`

Some of rows are builded automatically by foreign keys references.

:warning: Since version 1.7.2 refs format has been slightly changed. The reference name was moved to `refname`-column and the `query`-column should returns only necessary data.

### Alternative usage
Let suppose you have table `T` with column `A`. The column contains urls and you want to open them by `Alt + Click`. You should do the next two steps:
1. Go to `Add-ons` > `SQLite extensions` and install `exec`-extensions.
2. Go to `Database` > `Adjust references` and set for `T`.`A` the next query `select exec('explorer ?1')`

# Query parameters
In an query literals may be replaced by a parameter that matches one of following templates: `?`, `?N` (e.g. `?1`, `?2`), `:a`, `@b` and `$c`.
```
select * from t where id > @id;
select * from t where name like '%' || ?txt || '%';
```
The binding dialog will be appeared on the query execution.

# Query shortcuts
You can create shortcuts for commonly used queries in editor. There are three predefined shortcuts: `Alt + F1` returns a table info, `Ctrl + 1` - first 100 rows and `Ctrl + 2` - row count. You can create new shortcuts for your own queries or redefine these by `Query` > `Shortcuts` in the main menu. After you hit a shortcut keys, application will get selection (or word under caret), substitute the selection instead of `$SUB$` and execute the resulting query. Herewith, the text in the editor will not be changed.<br>
Check [the next video](https://www.youtube.com/watch?v=O7H4AgDIS4Y) for SSMS with the similar feature, if you have any questions.

# Cross database queries
Typically, if you want to work with data from non-SQLite sources, you should export the data as `csv` and then import it into a database. In some cases you can use virtual tables e.g. [`vsv`](https://github.com/little-brother/sqlite-extensions/tree/main/vsv) for csv and tsv files or [`xlite`](https://github.com/x2bool/xlite) for Excel and Open Document. sqlite-gui provides another way for it using [`odbc`](https://github.com/little-brother/sqlite-extensions/tree/main/odbc)-extension. You should choose `Database` > `Attach database by ODBC` and specify [ODBC](https://en.wikipedia.org/wiki/Open_Database_Connectivity)-connection parameters ([video example](https://www.youtube.com/watch?v=2tmPtnUo8PM)). Underhood the app attachs a new in-memory database, then scan ODBC source for a table list and finally create virtual tables one-by-one that present remote data as usual tables. No changes are made in the original database. You can attach several heterogeneous sources to execute queries over them all.

![odbc](https://github.com/little-brother/sqlite-gui/assets/20204037/64b4d6f1-34c8-4dd7-8077-94781f76cb6f)<br>
Before you attach an external source, you need to install an appropriate ODBC driver. The list of ODBC drivers can be found here - https://wiki.python.org/moin/ODBCDrivers. Usually Windows already has drivers for Excel, Access and MS SQL Server. The connection examples for various databases are here - http://connectionstrings.com 


The main disadvantages are ODBC-slowness and simplicity `odbc`-extension that ignoring any source indexes and any other optimizations. Most likely, large queries over 100K+ rows will take a long time to complete. The solution is to create views (if it possible) that make all hard work on a source. Also due limitation of `odbc`-extension and ODBC-drivers themself, odbc virtual tables are read-only.

# Custom functions
These functions are allowed to extend SQLite within the application. Each function has a name and a SQL code implementation (`select`-statement with one returning value). Use `?1`, `?2`, ... as function arguments e.g.
```
select max(?1, ?2) + max(?2, ?3)
```

You can use `exec`-extension to call a non-SQL code
```
select exec('powershell -nologo ""Get-Content ?1""')
select exec('python ?1.py ?2 ?3')
``` 
At this time only scalar functions are supported.

# Jinja scripting
The scripting extends SQL by [Jinja](https://en.wikipedia.org/wiki/Jinja_(template_engine))-like templating. This can be especially useful given that SQLite doesn't have any procedural extension. This feature requires [inja](https://github.com/little-brother/sqlite-gui/releases/download/1.7.0/inja.zip)-extension, which is distributed separately because experimental. Below are examples of how you can use the scripting (input the code as usual in SQL editor). 

```
{# 1. Share parameters between queries #}
{% set id = 10 %} 
select * from books where id = {{ id }};
select * from orders where book_id = {{ id }};

{# 2. Data generation #}
{% for i in range(20) %}
    insert into t (id, value) values ({{ i }}, abs(random() % 10)); 
{% endfor %}

{# 3. Logic implementation #}
{% for row in query("select id, fullname, position from employees") %}
     {% if row.position == "manager" %}
          -- {{ row.fullname }}
          select * from orders where employee_id = {{ row.id }};
     {% endif %}
{% endfor %}
```

<details>
  <summary>Dive deeper into scripting</summary>
<br>

Popular tool [**dbt**](https://docs.getdbt.com/) for data transformation already uses this way to extends SQL-scripts. It looks like more convenient than lua-scripting in SQlite Manager or Tcl-scripting in SQLite Studio. The jinja-like templates are widely distributed in many products because the syntax is a very simple and intuitive but expandable.

There are only three operators which use `{% ... %}` braces: `set`, `for` and `if`.
```
{# Set local variable; Use double-quote to quote string #}
{% set name = "Alex" %} 

{# And then use {{ ... }} to substitute a variable value #}
select '{{ name }}'; --> select 'Alex'

{# Loop over array or object #}
{% for i in [3, 4, 5] %} ... {% endfor %}
{% for key, value in {"x": 10, "y": 20} %} ... {% endfor %}

{# Conditional #}
{% if x == 10 %} ... {% else %} ... {% endif %}
```
The fourth operator is a `macro` and it can be used as custom function e.g.
```
{% macro f (a, b) %} {{ a }} + {{ b }} * 2 {% endmacro %}
select {{ f(1, 2) }}; --> select 5;
select {{ f(2, 3) }}; --> select 8;
``` 
Unfortunately `inja`-extension has only a basic support of Jinja templates by a [library](https://github.com/pantor/inja) limitation and it doesn't support macros, filters and some another features yet. But `inja`-extension provides a special function `call(code, data)` for it:
```
{% set f = "{{ a }} + {{ b }} * 2" %}
select {{ call(f, {"a": 1, "b": 2}) }}; --> select 5;
select {{ call(f, {"a": 2, "b": 3}) }}; --> select 8;
``` 

There are 3 another extension-specific functions to fetch data from SQLite to variable
```
{% set val = query_value("select 12 + 3;") %}
select {{ val }}; --> select 15;
select {{ query_value("insert into t (name) values ('AAA') returning id;") }}; --> select <auto-id>;

{% set row = query_row("select * from books where id = " + 10) %} {# returns an object #}
select {{ row.id}}, '{{ row.title }}' as title; --> 10, Catherine Ryan Hyde

{% set dataset = query("select * from books") %} {# returns an array #}
{% for row in dataset %}
    update books set price = price + 10 where id = {{ row.id }};
{% endfor %}

-- Arguments passing
{% set val = query_value("select ?1 + ?2;", 12, 3) %}
{% set row = query_row("select ?1 + ?2 as val;", [12, 3]) %}
{% set rows = query("select * from books where id = @id", {"@id": 5}) %}
``` 
Also there are 3 helper functions `tojson`, `fromjson` and `quote`
```
{% set row = query_row("select ?1 + ?2 as x, ?1 - ?2 as y;", [12, 3]) %}
select {{ quote(tojson(row)) }}; --> {"x":"15","y":"9"}

{% set books = fromjson(query_value("select books from v_json_orders where id = ?1", 1)) %}
{% for row in books %}
select {{ quote(row.title) }} title;
{% endfor %}
```
And one function `raise_error` to stop the script and show a message
```
{% if value < 10 %}
{{ raise_error("Too small") }}
{% endif %}
```
There is no magic in how it works. The app reads a template from an editor, passes the template to `inja`-function that generating a plain SQL-code and this code is running as usual. Therefore if you need to execute any DML-command that depending on previous steps then you should use `query`, `query_row` and `query_value` instead of plain SQL insertions.
```
{# Incorrect usage #}
insert into t (id) values (1);
{% set id = query_value("select id from t where id = 1") %} {# id will be empty! #}

{# Correct usage #}
{% set id = query("insert into t (id) values (1) returning id") %}
```

</details>

<details>
  <summary>Scripting in a terminal mode</summary>

In this case the script has a different behaviour. It will be evaluated and outputed without executing e.g.
```
{# Use additional "-" to remove white-space characters in a result #}
{% for i in range(3) -%}
select {{i}};
{%- for %}
```
Returns
```
select 1;
select 2;
select 3;
```

</details>

# Data generator
You can define your own "type" in a dropdown box on the right side of column name e.g. `animal` with values `cat`, `dog`, `hare` and `fox`. Open `generators`-table in `prefs.sqlite`. You need to add four rows with `type` equals to `animal` and `value` one of `cat`, `dog`, `hare` and `fox`. That's all. 

# Add-ons
## SQLite extensions
The simplest way to extend SQLite is a using extensions. The application has an extension manager which uses own repository https://github.com/little-brother/sqlite-extensions. The repository provides binaries, help/info files and optionally source codes.<br>

<details>
  <summary>Virus warnings for extension binaries</summary>
<br>

Some antiviruses [don't like](https://stackoverflow.com/questions/62364507/compiled-c-executable-is-detected-as-a-virus-by-windows-defender) a small exe/dlls. These are a known issues [1](https://github.com/little-brother/sqlite-gui/issues/3), [2](https://github.com/little-brother/sqlite-gui/issues/75). <br>
Below example for [standard](https://www.sqlite.org/src/dir?ci=tip&name=ext/misc) SQLite extensions are builded by `gcc -I ../include -shared x.c -o x.dll -s`
* [series.dll](https://www.virustotal.com/gui/file/51ad7435b59bde8692b49260a1c29928ee3a4a65bf57818ac8ad0bd5d7fe279e/detection) - 15 warnings
* [uuid.dll](https://www.virustotal.com/gui/file/0e3dfbc81f8969bec128c8b4bdd3059f7b0442fd827543856d1f21e953b81def/detection) - 37 warnings

This problem occurs for default Code::Block 17 gcc compiler (5.1.0). To build dlls less/without warnings the compiler needs to be updated to [latest version](https://osdn.net/projects/mingw/releases/) (9.2.0). But sometimes that's not enough: there is opinion that antiviruses don't like a non-msvcrt (gcc) entry point.<br>
It is worth noting: dll with a new unique name makes VirusTotal less suspicious. The next check will use a file hash.
</details>

## Value viewer plugins
These plugins are using to preview values in more human-readable form e.g. to show `json` as a tree. All plugins are stored in https://github.com/little-brother/sqlite-gui-value-viewers. The repository provides binaries, sources and info files.<br>

![Value viewer plugin](https://github.com/user-attachments/assets/013ae86b-f737-4b01-b350-3bda39861a8b)

Check [plugin Wiki](https://github.com/little-brother/sqlite-gui-value-viewers/wiki) to get more details. 

## Column modifier plugins
Sometimes you may need to slightly transform values in a resultset before analyzing it. Some transformation easily can be implemented as a part of an query, but others aren't e.g. splitting each 3 digits in a number 1234567 to 1 234 567. The solution is a column modifier. It doesn't change an original dataset and can be reverted at any time. Modifiers can change a text, text and background colors and even entire cell rendering. All plugins are stored in https://github.com/little-brother/sqlite-gui-column-modifiers. The repository provides binaries and sources.<br>

Any [custom function](https://github.com/little-brother/sqlite-gui/wiki#custom-functions) with a single argument can be used as a column modifier.

![Column modifier plugin](https://github.com/user-attachments/assets/ba1ae21d-4e2d-4672-8d44-5e817e0ecac6)

Check [plugin Wiki](https://github.com/little-brother/sqlite-gui-column-modifiers/wiki) to get more details. 

# Export/Import data via ODBC
The app provides easy way to work with external data through ODBC-extension.The extension uses 32-bit drivers and supports only two data types `text` and `numeric` (double). Also each ODBC driver has own oddity/limitation that couldn't be fixed easily. 

When configuring a 32 bit ODBC datasource for an Excel file created in Microsoft Office 2010 or above you need to have the driver for .xlsx files. The 32 bit version of this driver is not installed by default with Office 2013 or above. To add this driver you need to install the [Microsoft Access Database Engine 2010 Redistributable](https://www.microsoft.com/en-US/download/details.aspx?id=13255).

### Excel
* `delete from <table>` returns `succeeded`-status without real deleting data.
* An table could be referenced as `<tblname>$B23` that means worksheet `<tblname>` and cell `B23`.
* `SQLExecDirect` that is called in app raises run-time error if the document is opened.
* Don't forget remove "Read-only" flag in connection parameters.
### CSV
* The driver works in read-only mode.

# Import Google Spreadsheets
You need a Google account and Google API key to obtain data from Google Sheets. With this key you can import any **public** sheets. Import non-public sheets requires OAuth2 authorization and it is not currently supported.

Follow the next steps to create API key:
1. Open [Google console](https://console.cloud.google.com).
2. Create a new project and select it as Active.
3. Open `API and Services` and push `+ ENABLE APIS AND SERVICES`.
4. Find `Google Sheets API`, open it and enable it.
5. Return on `API and Services` and choose `Credentials`.
6. Push `+ Create credentials` and choose `API key`.
7. Additional step: push `Edit` and choose `Restrict key` with `Google Sheets API` only checked.

# Multithreading to execute queries in parallel
SQLite [supports](https://sqlite.org/threadsafe.html) three different threading modes: single-thread, serialized and multi-thread. The first two imply that an application uses a one (shared) connection to access to a database and all queries are executed sequentially. That is not a problem for simple queries that are usually used. The most popular SQLite tools are using one connection. So their interface will be blocking when you try to execute a longer query and do something else at once e.g.
```
with t(x) as (select 1 union all select x + 1 from t limit 10000), t2(x) as (select x from t order by random())
select avg(t.x * t2.x) from t, t2;
```
The using multi-thread mode (when each tab uses own connection) allowed to:
* execute queries in parallel
* interrupt queries independently
* make UI more responsive

:warning: The app uses a one auxilary connection to fetch meta data and to work in tools and a separate connection for each editor tab (include the teminal tab). There are issues related with it: 
* `attach`, `detach` and `pragma` commands will only affect the tab that called them.
* each tab (connection) has own `temp`-schema. So if you want share in-memory data between tabs you should use `TEMP2`-schema instead.

The another one option to more parallel opportunities is a using [Write-Ahead Logging (WAL)](https://sqlite.org/wal.html). WAL provides more concurrency as readers do not block writers and a writer does not block reader (reading and writing can proceed concurrently). 

# Database encryption
The app supports encryption through a `vfs`-extension provided by [SQLite3 Multiple Ciphers](https://github.com/utelle/SQLite3MultipleCiphers). This extension is built into `sqlite3.dll`. If you don't need encryption, use `*-no-ciphers` distributive version with original `sqlite3.dll`. 

# REST API web server
This feature allows to manipulate (do [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) operations) in SQLite database via `http`-requests. It can be useful for those who need to emulate site backend or a microservice. Available links are built automatically based on metadata. The feature is disabled by default in `Settings`. After turning on, the server will be available at `http:\\127.0.0.1:3000`.<br> 
**Limitation**: A table should have a single column primary key for CRUD.

Method | Url |  Description
-------|-------|------
GET | /api/:table?:tail | Returns all rows by query `select * from :table :tail`
GET | /api/:table/:id | Get row from `:table` with primary key equals to `:id`
GET | /api/:table/:id/:fktable | Get linked rows in `:fktable` by foreign key
POST | /api/:table | Insert a new row by a request body. Keys without existent columns will be ignored.
PUT | /api/:table/:id | Update row. Keys without existent columns will be ignored.
DELETE | /api/:table/:id | Delete row by `:id`

`POST`, `PUT` and `DELETE` methods return an object id e.g. `{"id": 10}` on success.

### Request examples
Method | Url |  Body
---|---|----
GET | /api/books?limit 100 
GET | /api/books?where price > 10 | 
GET | /api/books/10 | 
GET | /api/employees/7/orders | 
POST | /api/books | {"title": "ABC", "price": 5}
PUT | /api/books/10 | {"title": "NEW"} 
DELETE | /api/books/10 | 

# prefs.sqlite 
Table | Description
------------ | -------------
prefs | User preferences such a window position, font attributes and etc.
addons | Installed plugins and extensions.
recents | Recently opened databased.
attached_recents | Recently attached databased.
odbc_recents | Recently attached databased via ODBC.
history | Succeeded queries
gists | User saved queries
generators | Values for a data generator
functions | Custom functions
refs | Quick references. Some of rows are builded automatically by foreign keys.
disabled | All disabled index and triggers are stored here
encryption | Encryption profiles for databases
cli | Succeeded queries in a terminal
diagrams | Table's positions on diagrams
query_params | The values used for parametrized queries early
search_history | Last 20 search strings in Search dialogs
shortcuts | Query shortcuts
functions | Custom functions
help | Strings for popup help. 
pinned | Pinned objects in the nav tree. 
pinned_results | Pinned resultsets.
sheets | Google sheet urls.

You can add own strings to `help` table. But don't change existing rows because the table will be updated automatically by new release and you'll lose your changes. The best way to change them or add something is just let me know.

Number values of `prefs`-table are stored in memory and overrided on exit. So their editing does not affect.<br>
You can change `prefs`-values via terminal. 

### Advanced settings
There are couple settings which can be changed only trougth the terminal by `.set`-command e.g. `.set cli-font-size 10`.

  Option | Default | Description
  ------------ | ---- | ---------
  cli-font-size | 8 | The terminal's output font size
  cli-row-limit | 10 | Row limit in query result in the terminal output
  backup-prefs | 0 | Backup `prefs.sqlite` on start
  use-highlight | 1 | Enable/Disable text highlighting in editors 
  use-legacy-rename | 0 | Equals to `pragma legacy_alter_table = ?1`
  max-column-width | 400 | Max column width in a resultset. Set to `0` to turn off this limitation.
  last-update-check | 0 | Last check date in `YYMMDD`-format
  http-server-debug | 0 | Debug REST API web server to `http-debug.txt`
  format-keyword-case<br>format-function-case| 1 | Define how query formatter works with keywords and functions<br>0 - don't change<br> 1 - use lower case<br> 2 - use upper case
  ignore-readonly-prefs | 0 | Don't alert user if prefs.sqlite is read only
  extended-query-plan   | 0 | Show a full execution plan for an query 

# Command line arguments 
```
sqlite-gui [--profile <file>.sqlite] [--readonly] [database [<table or view>]] [--csv-import <input>.csv <tablename>] [--csv-export <output>.csv <query>]
```
The order of the individual commands is not important.

## Examples
  * Open the specified database at startup
    ```  
    sqlite-gui D:/databases/bookstore.sqlite 
    ```
  * Open only the specified table/view for editing at startup
    ```  
    sqlite-gui D:/databases/bookstore.sqlite books
    ```
  * Import CSV file with default settings
    ```  
    sqlite-gui D:/databases/bookstore.sqlite --import-csv "D:/data/my file.csv" my_table > import-result.txt
    ```
  * Export query result to CSV file with default settings
    ```  
    sqlite-gui D:/databases/bookstore.sqlite --export-csv D:/export/books.csv "select * from books" > export-result.txt
    ```
  Use quotes if a database path or a table name contains a space or another special symbols. 

# Debugging
Some operations e.g. an query formatting, can crush the application. You can enable `Use logger.exe for debugging` in settings to catch the last before a crush. This text will be especially usefull as a bug report.

# How to build
  * sqlite3.dll + sqlite3.def
    ```
    // original
    gcc -shared -Wl,--output-def=sqlite3.def sqlite3.c -o sqlite3.dll -DSQLITE_ENABLE_DBSTAT_VTAB -DSQLITE_ENABLE_COLUMN_METADATA -DSQLITE_THREADSAFE=2 -DSQLITE_ENABLE_FTS4 -DSQLITE_ENABLE_FTS5 -DSQLITE_ENABLE_GEOPOLY -DSQLITE_ENABLE_RTREE -DSQLITE_ENABLE_MATH_FUNCTIONS -s -O2 -static

    // SQLite3 Multiple Ciphers version, mingw64-32 is required
    gcc -shared sqlite3mc.c -o sqlite3.dll -DSQLITE_SECURE_DELETE -DSQLITE_ENABLE_DBSTAT_VTAB -DSQLITE_ENABLE_COLUMN_METADATA -DSQLITE_THREADSAFE=2 -DSQLITE_ENABLE_FTS4 -DSQLITE_ENABLE_FTS5 -DSQLITE_ENABLE_GEOPOLY -DSQLITE_ENABLE_RTREE -DSQLITE_ENABLE_MATH_FUNCTIONS -D_WINDOWS -DWIN32 -DNDEBUG -DSQLITE_API=__declspec(dllexport) -m32 -s -O2 -static -msse4 -maes
    ```
 * libsqlite3.a
    ```
    cd include 
    dlltool -d sqlite3.def -l libsqlite3.a -D sqlite3.dll
    copy libsqlite3.a ..\lib\x64
    ```
 * libtinf.a
    ```
    cd include 
    gcc -c -o tinflate.o tinflate.c
    ar rcs libtinf.a tinflate.o
    copy libtinf.a ..\lib\x64
    ```
 * Application x64
   ```
   mkdir bin
   mkdir obj

   set PATH=C:\mingw64\mingw64\bin;%PATH%
   del bin\sqlite-gui.exe

   windres.exe -J rc -O coff -i src\resource.rc -o obj\resource.res
   g++ -Wall -std=c++11 -DUNICODE -D_UNICODE -D_WIN32_WINNT=0x0600 -Os -std=c++11 -m64 -U__STRICT_ANSI__ -Iinclude -c src\dbutils.cpp -o obj\dbutils.o
   g++ -Wall -std=c++11 -DUNICODE -D_UNICODE -D_WIN32_WINNT=0x0600 -Os -std=c++11 -m64 -U__STRICT_ANSI__ -Iinclude -c src\dialogs.cpp -o obj\dialogs.o
   g++ -Wall -std=c++11 -DUNICODE -D_UNICODE -D_WIN32_WINNT=0x0600 -Os -std=c++11 -m64 -U__STRICT_ANSI__ -Iinclude -c src\http.cpp -o obj\http.o
   g++ -Wall -std=c++11 -DUNICODE -D_UNICODE -D_WIN32_WINNT=0x0600 -Os -std=c++11 -m64 -U__STRICT_ANSI__ -Iinclude -c src\main.cpp -o obj\main.o
   g++ -Wall -std=c++11 -DUNICODE -D_UNICODE -D_WIN32_WINNT=0x0600 -Os -std=c++11 -m64 -U__STRICT_ANSI__ -Iinclude -c src\prefs.cpp -o obj\prefs.o
   g++ -Wall -std=c++11 -DUNICODE -D_UNICODE -D_WIN32_WINNT=0x0600 -Os -std=c++11 -m64 -U__STRICT_ANSI__ -Iinclude -c src\tools.cpp -o obj\tools.o
   g++ -Wall -std=c++11 -DUNICODE -D_UNICODE -D_WIN32_WINNT=0x0600 -Os -std=c++11 -m64 -U__STRICT_ANSI__ -Iinclude -c src\utils.cpp -o obj\utils.o
   g++ -Llib -o bin\sqlite-gui.exe obj\dbutils.o obj\dialogs.o obj\http.o obj\main.o obj\prefs.o obj\tools.o obj\utils.o obj\resource.res -static -s -static -m64  -lgdi32 -luser32 -lkernel32 -lcomctl32 -lgdiplus -lcomdlg32 -lshlwapi -lmsimg32 -lwininet -lws2_32 -lole32 -luuid -luxtheme  lib\x64\libsqlite3.a lib\x64\libtinf.a -mwindows
   ``` 
   or use [Code::Blocks 17](https://sourceforge.net/projects/codeblocks/files/Binaries/17.12/Windows/) with installed [mingw64](https://www.mingw-w64.org/) (MingW-W64-builds). To support Windows 10 `-static` linker flag is required.

# Are you need more topics?
Get into contact with me by email lb-im@ya.ru