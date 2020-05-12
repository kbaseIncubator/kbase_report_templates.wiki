Template rendering is performed using the KBaseReport app, which is included as an installed client in new python KBase apps.

There are several ways to render templates using the KBaseReport app.

**Please note that template data has to be serialised as JSON to be transferred to the KBaseReport app, so complex Python data structures and objects should be converted to arrays or dictionaries.**

If you only plan on creating one HTML file as the output of your app method, you can use the `template` parameter of the KBase extended report. The value should be a `dict` containing the following key-value pairs:

* `template_file` (required): the path to the template to be used;
* `template_data_json` (optional): a JSON encoding of the data to populate the template with.

Sample code:

``` python
from installed_clients.KBaseReportClient import KBaseReport

    # somewhere in your code
    kr = KBaseReport(self.callback_url)

    # Rendering a single report
    template_data = {
        'page_title': 'My KBase Report',
        'tool_output': { ... },
        'list_of_stuff': [ ... ],
    }

    # copy your template to the scratch directory so the KBaseReport app can access it
    # render a template file as part of a KBase extended report:
    report_output = kr.create_extended_report({
        'template': {
            'template_file': os.path.join(self.scratch, 'templates', 'report_template.tt'),
            'template_data_json': json.dumps(template_data),
        },
        'workspace_id': params['workspace_id'],
    })

```

Note that you cannot use the `direct_html` or `html_links`/`direct_html_link_index` options at the same time; the KBaseReport app will return an error.

## Render multiple templates in a single report

It is possible to render more than one template by using `html_links` or `file_links`, both of which accept a file specified using a file name and the template specification:

``` python

    report_output = kr.create_extended_report({
        'html_links': [
            {
                'name': 'index.html',
                'template': {
                    'template_file': os.path.join(self.scratch, 'templates', 'index.tt'),
                    'template_data_json': json.dumps(template_data),
                },
            },
            {
                'name': 'sample_metadata.html',
                'template': {
                    'template_file': os.path.join(self.scratch, 'templates', 'metadata.tt'),
                    'template_data_json': json.dumps(sample_metadata),
                },
            },
        ],
        'direct_html_link_index': 0,
        'workspace_id': params['workspace_id'],
    })
```

In the report above, template file `index.tt` will be rendered using `template_data` and saved to `index.html`; likewise, `metadata.tt` template will be rendered with `sample_metadata` and saved to `sample_metadata.html`.

## Render a template without creating a report

KBaseReport v3.1.0 introduced a `render_template` endpoint, which allows you to render a template file without requiring you to create a new report. This is useful if, for example, you want to render a set of templates to include in a report, or you want to output data in a certain file format.

Sample code:

``` python

    # Rendering a set of templates
    data = {
        'this': { ... },
        'that': { ... },
        ...
    }

    rendered_files = []
    for item, item_data in data.items():
        output = kr.render_template({
            'template_file': os.path.join(self.scratch, 'templates', 'item_report_template.tt'),
            'template_data_json': json.dumps(item_data),
            'output_file': os.path.join(self.scratch, 'html_files', item + '.html'),
        })
        # output is in the form [{ 'path': '/path/to/the/rendered/file' }]
        rendered_files.append(output[0].path)
```