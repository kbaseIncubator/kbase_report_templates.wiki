The KBase app [Templatomatic](https://github.com/ialarmedalien/Templatomatic) demonstrates a number of different ways to generate HTML reports that contain tables, with interactivity provided by DataTables.

Template rendering and report generation code can be found in [lib/Templatomatic/MakeTemplates.py](https://github.com/ialarmedalien/Templatomatic/blob/master/lib/Templatomatic/MakeTemplates.py). All examples produce the same output table, but demonstrate different means of achieving the same end.

Templatomatic is available on [CI](https://ci.kbase.us/#catalog/apps/Templatomatic/run_Templatomatic) and [AppDev](https://appdev.kbase.us/#catalog/apps/Templatomatic/run_Templatomatic) under the 'dev' (D) and 'beta' (B) tags, and you can examine its output by running it in a narrative.

Note that the KBaseReport client in `lib/installed_clients` has been [updated to v3.1.0](https://github.com/kbaseIncubator/kbase_report_templates/wiki/Updating-KBaseReport-in-your-app).

## Tables in Templatomatic

Table data should be structured either as an array of arrays (a list of lists), where each sub-array represents a line in the table, or an array of objects (a list of dicts), with each object (dict) representing a table row. DataTables.js can then convert this data into a beautifully-formatted HTML structure. 

The methods `standalone_report_array_of_arrays` and `standalone_report_array_of_objects` demonstrate populating a table using data included as template variables. `create_report_in_directory` creates a report that runs off a JSON or TSV file in the same output directory as the report.

Whatever method of supplying data is used, a list of table columns in DataTables-compliant format must be supplied to ensure that the table is created correctly. See the method `edge_data_cols` for the headers used in the example table in Templatomatic.

## File formats, JSON dumps, inline data... what do I use?

As `Templatomatic` illustrates, there are many ways to display the same data using templates and DataTables. Which one you use is up to you, although your dataset may make some options more advisable than others.

* If your app already generates TSV, CSV, or JSON, you can display the data as a table by supplying a list of columns to display; see `create_report_in_directory` for examples of tables created with TSV and JSON data. The template needs to be rendered first and the resulting file, along with the TSV/CSV/JSON file, provided to `KBaseReport.create_extended_report` as a directory.

* If you have a python data structure, you can convert it into a list of dictionaries (in JSON terms, an array of objects) or a list of lists (an array of arrays); each list item is a row in the table. The template can be rendered directly by `KBaseReport.create_extended_report`.

* For datasets over 5,000 rows, DataTables operates more efficiently on externally-sourced data, i.e. data in a TSV/CSV/JSON file.
