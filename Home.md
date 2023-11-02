# Distributive versions
There are 5 different versions: 32 and 64-bit, with encryption support and without and 64-bit version with scripting/encription.<br>
The encryption versions use [modified sqlite3.dll](https://utelle.github.io/SQLite3MultipleCiphers/). The no-encryption versions use standard library. Both `sqlite3.dll` libraries are built from source by [mingw64](https://www.mingw-w64.org/)-compiler. The last version contains additional extension `inja.dll`.<br>

Windows 10 has incompatible library (e.g. [#25](https://github.com/little-brother/sqlite-gui/issues/25), [#123](https://github.com/little-brother/sqlite-gui/issues/123), [#125](https://github.com/little-brother/sqlite-gui/issues/125)) for [editor control](https://docs.microsoft.com/en-us/windows/win32/controls/rich-edit-controls). That is why `msftedit.dll` from Windows 7 was added to distributives.<br>

# Feature comparison 
<details>
  <summary>sqlite-gui vs DB Browser for SQLite vs Sqlite Studio</summary>

<br/>

Feature|sqlite-gui|[DB4S](https://sqlitebrowser.org/)|[Sqlite Studio](https://sqlitestudio.pl/)
-------|----------|----|-------------
Syntax highlighting|+|+|+
Autocomplete |+|+|+
**Edit table structure**|-/+|+|+
Charts|+|+|-
Edit multiple databases at the same time|+/-|+|+
Parallel queries|+|+/-|+/-
User-defined functions|+/-|-|+
Encrypted database support|+|+|+
**Multi-languages**|-|+|+
**Cross-platformed**|-|+|+
Code auto-formatting|+/-|-|+
Data generator|+|-|+
Query history|+|-|+
Parametrized queries|+|-|+
Edit data in resultset|-|+|+
BLOB support|+|+|+
Extensions|+|+|+
Unique features|<ul><li>Multiple results for one tab</li><li>Pinned resultsets</li><li>Resultset filters</li><li>Resultset transposition</li><li>Resultset heatmap</li><li>Resultset comparison</li><li>Show referenced data</li><li>Enable/Disable indeces and triggers</li><li>Edit views with `instead of`-triggers</li><li>Help for standard functions and pragmas</li><li>Compare query with clipboard content</li><li>Colorized data grid by value types</li><li>Scripting</li><li>Terminal mode</li><li>Custom shortcuts</li><li>REST API web-server</li></ul>|<ul><li>[Database hub](https://dbhub.io/)</li></ul>|<ul><li>Plugins</li><li>Themes</li><li>User collations</li><li>Custom hot keys</li></ul>

:information_source: The major disadvantages of sqlite-gui are **bolded**.

Each software use own way to work with data/resultset with over thousands rows:
* sqlite-gui cuts rows by limit. The default value is `10 000`. Can be increase in settings.
* DB4S wraps an original query to `with t as (...) limit N offset K` to get data only for a visible part. Plus executes an query to get row count `with t as (...) select count(*) from t`. If the original query is complex (with joins and materialized sub-results), it hit the performance by executing query multiple times.
  For a simple query e.g. `select * from t where id between 30 and 6000` (without `order`-clause) it's a fastest solution.
* SQLiteStudio uses the same technique as DB4S for paggination by `1000` rows.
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

![Pinned resultsets](https://raw.githubusercontent.com/little-brother/sqlite-gui/master/resources/pinned_results.png)

The data of resultsets is stored in prefs.sqlite on app closing.

# Quick references
If you have `id` in `table B` that referenced to a row in an another `table A` then you can view this row by `Alt + Click` with a simple preparation.

Open `refs`-table in `prefs.sqlite` and click by it in an editor.

Column | Description
------------ | -------------
dbname | Database filename e.g. test.sqlite
schema | Schema of `table B`. Usually it is `main`.
tblname| `Table B` name
colname| `Table B` colname
refname| Hint title
query | Query that will be executed by `Alt + Click`. Commonly the query returns all columns from `table A`.<br>Example: `select * from "main"."customers" t where t."id" = ?1`

Some of rows are builded automatically by foreign keys references. Check [video](https://youtu.be/XL1_lFhzLKo) to see it in action.

:warning: Since version 1.7.2 refs format has been slightly changed. The reference name was moved to `refname`-column and the `query`-column should returns only necessary data.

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

# Extensions
The simplest way to extend SQLite is a using extensions. The application is distributed with a pack of extensions.<br>
Extensions from `/extensions/vfs` are loaded always regardless of the `Autoload extensions`-option.

<details>
  <summary>Regexp (standard)</summary>

  Check examples in [the code](https://www.sqlite.org/src/file?name=ext/misc/regexp.c&ci=tip).
</details>

<details>
  <summary>Fileio (standard)</summary>

  Implements SQL functions `readfile` and `writefile`, and eponymous virtual type `fsdir`. 
  ```
  select readfile('D:/data/1.txt')
  select writefile('D:/data/' || id, data) from myblobs
  select * from dsdir('D:/data')
  ```
</details>

<details>
  <summary>Series (standard)</summary>

  Provides a one table function `generate_series`
  ```
  select * from generate_series(0, 100, 5)
  ```
</details>

<details>
  <summary>Uuid (standard)</summary>

  [Implements](https://www.sqlite.org/src/file?name=ext/misc/uuid.c&ci=tip) `uuid()`, `uuid_str(X)` and `uuid_blob(X)` functions that handling RFC-4122 UUIDs.
</details>

<details>
  <summary>Ora (custom)</summary>

* **rownum (startBy)**<br>
  Returns a row number starting from a passed argument
  ```
  select *, rownum(0) from mytable
  ```

* **concat (str1, str2, ...)**<br>
  Concatenates strings. Equals to str1 || str2 || ...
  ```
  select concat(str1, str2, str3) from mytable
  ```

* **decode (expr, key1, value1, ke2, value2, ..., defValue)**<br>
  Compares expr to each key one by one. If expr is equal to a key, then returns the corresponding value.<br> 
  If no match is found, then returns defValue. If defValue is omitted, then returns null.
  ```
  decode(1 < 2, false, 'NO', true, 'YES', '???') --> YES
  decode(1 > 2, false, 'NO', true, 'YES', '???') --> NO
  ```

* **crc32 (str)**<br>
  Calculate crc32 checksum

* **md5 (str)**<br>
  Calculate md5 checksum

* **base64_encode (str)**<br>
  Encodes the given string with base64.
  ```
  select base64_encode('foobar') --> Zm9vYmFy
  ```

* **base64_decode (str)**<br>
  Decodes a base64 encoded string.
  ```
  select base64_encode('Zm9vYmFy') --> foobar
  ```

* **strpart (str, delimiter, partno)**<br>
  Returns substring for a delimiter and a part number
  ```
  select strpart('ab-cd-ef', '-', 2); --> cd
  select strpart('20.01.2021', '.', 3); --> 2021
  select strpart('20-01.2021', '-.', -1); --> 2021
  ```
* **conv (num, from_base, to_base)**<br>
  Converts a number from one numeric base number system to another numeric base number system. 
  After the conversion, the function returns a string representation of the number.
  The minimum base is 2 and the maximum base is 36.
  Only positive numbers are supported.
  ```
  select conv(15, 10, 2) --> 1111
  ```
* **tosize (nBytes)**<br>
  Returns a human readable size
  ```
  select tosize(1024) --> 1.00KB
  select tosize(2 * 1024 * 1024) --> 2.00MB
  ```
* **levenshtein(str1, str2)**<br>
  Calculates [Levenshtein distance](https://en.wikipedia.org/wiki/Levenshtein_distance) between two strings
  ```
  select levenshtein('9128 LEEWARD CIR, INDIANAPOLIS, IN', upper('9128 Leeward Circle, Indianapolis, IN')) --> 3
  ```
</details>

<details>
  <summary>XML (custom)</summary>
Implements functions are useful for managing XML content stored in an SQLite database as text. Uses <a href="https://en.wikipedia.org/wiki/XPath#Syntax_and_semantics_(XPath_1.0)">XPath 1.0</a> to obtain a data.<br>

* **xml_valid(xml)**<br>
Returns 1 if the argument is well-formed XML and 0, otherwise.<br>
  ```
  select xml_valid('<a>A</a>'); --> 1
  select xml_valid('<a>A/a>'); --> 0
  ```

* **xml_extract(xml, xpath, delim = "")**<br>
Extracts a node content or an attribute value.<br>
  ```
  select xml_extract('<a>A</a>', 'a'); --> <a>A</a>
  select xml_extract('<a>A</a>', 'a/text()'); --> A
  select xml_extract('<a>A</a><a>B</a>', 'a/text()', ','); --> A,B
  select xml_extract('<a id = "1">A</a>', 'a/@id'); --> 1
  ```

* **xml_append(xml, xpath, insertion, pos = after)**<br>
Appends a node or an attribute based on the pos (one of `first`, `before`, `after`, `last`, `child` or `child first`/`child last`).<br>
The `child` is ignored for the attribute. The insertion should be valid (there is no check).<br>
  ```
  select xml_append('<a>A</a><a>B</a><a>C</a>', 'a[2]', '<b>D</b>', 'after') xml; 
  --> <a>A</a><a>B</a><b>D</b><a>C</a>
 
  select xml_append('<a>A</a><a>B</a><a>C</a>', 'a[2]', '<b>D</b>', 'child') xml; 
  --> <a>A</a><a>B<b>D</b></a><a>C</a>
 
  select xml_append('<a>A</a><a id="1">B</a><a id="2">C</a>', 'a/@id', 'x="2"', 'first') xml; 
  --> <a>A</a><a x="2" id="1">B</a><a x="2" id="2">C</a>
  ```

* **xml_update(xml, xpath, replacement)**<br>
Updates nodes or attributes. The replacement should be valid (there is no check). If the replacement is `NULL` then the call equals to **xml_remove(xml, path)**.<br>
  ```
  select xml_update('<a>A</a><a id="1">B</a><a id="2">C</a>', 'a[2]', '<b>D</b>');
  --> <a>A</a><b>D</b><a id="2">C</a>

  select xml_update('<a>A</a><a id="1">B</a><a id="2">C</a>', 'a/@id', '3');
  --> <a>A</a><a id="3">B</a><a id="3">C</a>
  ```

* **xml_remove(xml, xpath)**<br>
Remove nodes or attributes.<br>
  ```
  select xml_remove('<a>A</a><a id="1">B</a><a id="2">C</a>', 'a[2]');
  --> <a>A</a><a id="2">C</a>

  select xml_remove('<a>A</a><a id="1">B</a><a id="2">C</a>', 'a/@id');
  --> <a>A</a><a>B</a><a>C</a>
  ``` 
		
* **xml_each(xml, xpath)**<br>
It's a table-valued function.<br>
  ```
  select * from xml_each('<a>A</a><a>B</a><a>C</a>', 'a/text()'); --> Three rows: A, B and C
  ```


  :information_source: You can use `exec`-extension to import XML data from files
  ```
  create table xmlData as 
  select line file, exec('powershell Get-Content D:/xmlFolder/' || line || ' -Encoding UTF8') xml
  from exec('powershell Get-ChildItem -Path D:/xmlFolder -Name')
  -- or 'powershell Get-ChildItem -Path D:/xmlFolder -recurse | select fullname -expandproperty fullname'
  ```
</details>

<details>
  <summary>ODBC (custom)</summary>
This extension uses to work with an external data.<br>

* **odbc_read(connectionString, query, target)**<br>
  Read data via ODBC from external source and write it to SQLite table. If the target table doesn't exist, it'll be created.<br>
  Use `TABLES` as the query to obtain a table list.
  ```
  select odbc_read('Driver={Microsoft Text Driver (*.txt; *.csv)};Dbq=D:/csv/', 'select * from animals.csv', 'animals')
  ```

* **odbc_write(query, connectionString, target)**<br>
  Upload an query resultset from SQLite to external database. The target table must exists.
  ```
  select odbc_write('select * from animals where family = "Felidae"', 'DSN=Zoo.mdb', 'cats')
  ```

* **odbc_query(connectionString, query)**<br>
  Execute an query on external database e.g. to create or purge a target table.<br>
  ```
  select odbc_query('DSN=Zoo', 'create table cats (id integer, name varchar2(50))')
  ```

* **odbc_dsn()**<br>
  Returns local DSN list as json array: `{"result": ["MyData", "Csv", ...], ...}`
  ```
  select odbc_dsn()
  ```

Remarks
* A result of a function is a json: `{"result": "ok", ...}` on done and `{"error": "<msg>"}` on error.
* Use 32bit ODBC manager `C:\Windows\SysWOW64\odbcad32.exe` to define a local DSN.
* You should install appropriate ODBC driver to gain access to [MySQL](https://dev.mysql.com/downloads/connector/odbc/), [PosgreSQL](https://odbc.postgresql.org/), [Mongo](https://github.com/mongodb/mongo-odbc-driver/releases), etc.
</details>

<details>
  <summary>Exec (custom)</summary>
This extension is used to run any external app and grab its output e.g. get remote data by <code>curl</code>.<br>
 
* **exec(cmd, codepage = 'UTF16')**<br>
Executes shell command and returns console output as result.<br>
`Codepage` defines code page of command output and is a one of: `ANSI`, `CP437`, `UTF7`, `UTF8`, `UTF16`.
If cmd starts from `powershell` and `codepage` is empty then `CP437` is used.
  ```
  select exec('powershell -nologo "Get-Content C:/data.txt"');
  select * from exec('powershell Get-Content C:/data.txt -Encoding UTF8', 'CP437');
  ```
</details>


<details>
  <summary>inja (custom)</summary>
This extension is used for scripting features.<br>
 
* **inja(template, arg1, arg2, ...)**<br>
Parse jinia-like templates.<br>
  ```
  select inja('{% for i in range (2) %}select {{ i }}; {% endfor %}'); --> select 1; select 2;
  ```
</details>

<details>
  <summary>Icu (third party)</summary>

  Adds partial support for national symbols by modifiсation `lower` and `upper` functions.
  ```
  select lower('Ы'); --> `ы`
  ```
  You can download SQLite with built-in ICU-support [here](https://github.com/utelle/SQLite3MultipleCiphers/releases).
</details>


<details>
  <summary>Vsv (third party)</summary>

  SQLite virtual table for reading VSV (Variably Separated Values), which are like CSV files, but subtly different.<br>
  Check [source](https://github.com/little-brother/sqlite-gui/blob/master/extensions/vsv.c) to get more details.
  ```
  create virtual table temp.vsv using vsv(...);
  select * from vsv;
  ```
</details>

Check [sqlean](https://github.com/nalgeon/sqlean) project to get more extensions.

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
recents | Recently opened databased.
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
    copy libsqlite3.a lib/libsqlite3.a
    ```
 * Extensions e.g. `json1` (pure-C) or `xml` (C++)
    ```
    cd extensions
    gcc -I ../include -shared json1.c -o json1.dll -s -static-libgcc
    g++ -I ../include -shared xml.cpp ../include/pugixml.cpp -o xml.dll -s -static -DPUGIXML_NO_STL -Os
    ```
 * Application x64
   ```
   mkdir bin
   mkdir obj

   set PATH=C:\mingw64\mingw64\bin;%PATH%
   del bin\sqlite-gui.exe

   windres.exe   -J rc -O coff -i src\resource.rc -o obj\resource.res
   g++ -Wall -std=c++11 -m32 -DUNICODE -D_UNICODE -D_WIN32_WINNT=0x0501 -Os -std=c++11 -m64 -U__STRICT_ANSI__ -Iinclude -c src\dialogs.cpp -o obj\dialogs.o
   g++ -Wall -std=c++11 -m32 -DUNICODE -D_UNICODE -D_WIN32_WINNT=0x0501 -Os -std=c++11 -m64 -U__STRICT_ANSI__ -Iinclude -c src\http.cpp -o obj\http.o
   g++ -Wall -std=c++11 -m32 -DUNICODE -D_UNICODE -D_WIN32_WINNT=0x0501 -Os -std=c++11 -m64 -U__STRICT_ANSI__ -Iinclude -c src\main.cpp -o obj\main.o
   g++ -Wall -std=c++11 -m32 -DUNICODE -D_UNICODE -D_WIN32_WINNT=0x0501 -Os -std=c++11 -m64 -U__STRICT_ANSI__ -Iinclude -c src\prefs.cpp -o obj\prefs.o
   g++ -Wall -std=c++11 -m32 -DUNICODE -D_UNICODE -D_WIN32_WINNT=0x0501 -Os -std=c++11 -m64 -U__STRICT_ANSI__ -Iinclude -c src\tools.cpp -o obj\tools.o
   g++ -Wall -std=c++11 -m32 -DUNICODE -D_UNICODE -D_WIN32_WINNT=0x0501 -Os -std=c++11 -m64 -U__STRICT_ANSI__ -Iinclude -c src\utils.cpp -o obj\utils.o
   g++ -Llib -o bin\sqlite-gui.exe obj\dialogs.o obj\http.o obj\main.o obj\prefs.o obj\tools.o obj\utils.o  obj\resource.res -static -m32 -s -static -m64  -lgdi32 -luser32 -lkernel32 -lcomctl32 -lgdiplus -lcomdlg32 -lshlwapi -lmsimg32 -lwininet -lws2_32 -lole32 -luuid lib\x64\libsqlite3.a -mwindows
   ``` 
   or use [Code::Blocks 17](https://sourceforge.net/projects/codeblocks/files/Binaries/17.12/Windows/) with installed [mingw64](https://www.mingw-w64.org/) (MingW-W64-builds). To support Windows 10 `-static` linker flag is required.

# Virus warnings
Some antiviruses [don't like](https://stackoverflow.com/questions/62364507/compiled-c-executable-is-detected-as-a-virus-by-windows-defender) a small exe/dlls. These are a known issues [1](https://github.com/little-brother/sqlite-gui/issues/3), [2](https://github.com/little-brother/sqlite-gui/issues/75). <br>
Below example for [standard](https://www.sqlite.org/src/dir?ci=tip&name=ext/misc) SQLite extensions are builded by `gcc -I ../include -shared x.c -o x.dll -s`
* [series.dll](https://www.virustotal.com/gui/file/51ad7435b59bde8692b49260a1c29928ee3a4a65bf57818ac8ad0bd5d7fe279e/detection) - 15 warnings
* [uuid.dll](https://www.virustotal.com/gui/file/0e3dfbc81f8969bec128c8b4bdd3059f7b0442fd827543856d1f21e953b81def/detection) - 37 warnings

This problem occurs for default Code::Block 17 gcc compiler (5.1.0). To build dlls less/without warnings the compiler needs to be updated to [latest version](https://osdn.net/projects/mingw/releases/) (9.2.0). But sometimes that's not enough: there is opinion that antiviruses don't like a non-msvcrt (gcc) entry point.<br>
It is worth noting: dll with a new unique name makes VirusTotal less suspicious. The next check will use a file hash.

# Third-party software
* [SQLite](https://sqlite.org/index.html) is a C-language library that implements a small, fast, self-contained, high-reliability, full-featured, SQL database engine;
* [SQLite3 Multiple Ciphers](https://utelle.github.io/SQLite3MultipleCiphers/) implements an encryption extension for SQLite with support for multiple ciphers;
* [inja](https://github.com/pantor/inja) is a template engine for modern C++, loosely inspired by `Jinja` for Python;
* [JSON for Modern C++](https://github.com/nlohmann/json) is a json library. Used by `inja`;
* [pugixml](https://github.com/zeux/pugixml) is a C++ XML processing library;
* [uthash](http://troydhanson.github.io/uthash/) is C-library for hash-tables. Used by `XML`-plugin;
* [dmp](https://github.com/little-brother/sqlite-gui/blob/master/include/dmp.h) is modified [diff-match-patch](https://github.com/arrbee/diff-match-patch-c). Used for query comparison;
* Extensions: [vsv](http://www.dessus.com/files/vsv.c), [icu](https://www.mail-archive.com/sqlite-users@mailinglists.sqlite.org/msg30403.html).

# Are you need more topics?
Get into contact with me by email lb-im@ya.ru