The KBase app [Templatomatic](https://github.com/ialarmedalien/Templatomatic) demonstrates a number of different ways to generate HTML reports that contain tables, with interactivity provided by DataTables.

Template rendering and report generation code can be found in [lib/Templatomatic/MakeTemplates.py](https://github.com/ialarmedalien/Templatomatic/blob/master/lib/Templatomatic/MakeTemplates.py). All examples produce the same output table, but demonstrate different means of achieving the same end.

Templatomatic is available on [CI](https://ci.kbase.us/#catalog/apps/Templatomatic/run_Templatomatic) and [AppDev](https://appdev.kbase.us/#catalog/apps/Templatomatic/run_Templatomatic) under the 'dev' (D) tag, and you can examine its output by running it in a narrative.

## KBaseReport client

KBaseReport must be updated to version 3.1 or later. On AppDev and CI, the latest version of KBaseReport is available as version `dev`.

If you have a KBaseReportClient in `lib/installed_clients/KBaseReportClient.py`, you will need to reinstall it to take advantage of the new methods added in 3.1.

```
kb-sdk install -t dev KBaseReport
```

Within your code, instantiate the client with the `service_ver` argument:

``` py
        self.reporter = KBaseReport(self.callback_url, service_ver='dev')
```

## File formats, JSON dumps, inline data... what do I use?

As `Templatomatic` illustrates, there are many ways to display the same data using templates and DataTables. Which one you use is up to you, although your dataset may make some options more advisable than others.

* If your app already generates TSV, CSV, or JSON, you can display the data as a table by supplying a list of columns to display.

* If you have a python data structure, you can convert it into a list of dictionaries (JSON objects) or a list of lists; each list item is a row in the table.

* For datasets over 5,000 rows, DataTables operates more efficiently on externally-sourced data, i.e. data in a TSV/CSV/JSON file.
