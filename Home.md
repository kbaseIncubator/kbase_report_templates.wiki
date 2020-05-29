Welcome to the kbase_report_templates wiki!

# KBase Report Templates

This repository contains templates for generating KBase HTML reports.

Templated reports require [KBaseReport v3.1.0](https://github.com/kbaseapps/KBaseReport) or later; please ensure that the environment you are developing in (appdev / CI / production, etc.) has this version of the KBaseReport service available.

Reports are generated using [Template Toolkit](http://www.template-toolkit.org), a templating library available in both [python](https://github.com/lmr/Template-Toolkit-Python) and perl. Comprehensive documentation for the perl version is [available
online](http://www.template-toolkit.org/docs/manual/index.html) and is easier to access
than looking up methods in the [python
version](https://github.com/lmr/Template-Toolkit-Python).

Data are presented using [DataTables](https://datatables.net), a javascript library for creating flexible, customisable tables. DataTables is very customisable (and can hence be very confusing) so these templates use some sensible defaults. You can customise your tables further if you wish.

## Example App

See [Templatomatic](https://github.com/ialarmedalien/Templatomatic) for examples of how to use templates in a KBase app. It can be found on CI and AppDev by searching the apps with the 'dev' tag for `templatomatic`.

See the navigation options on the right for topics of interest.