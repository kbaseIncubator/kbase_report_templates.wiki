Template rendering is performed using the KBaseReport app, which is included as an installed client in new python KBase apps.

There are several ways to render templates using the KBaseReport app.

**Please note that template data has to be serialised as JSON to be transferred to the KBaseReport app, so complex Python data structures and objects should be converted to arrays or dictionaries.**

If you only plan on creating one HTML file as the output of your app method, and it does not need any other files to render correctly, you can use the `template` parameter of the KBase extended report. The value should be a `dict` containing the following key-value pairs:

* `template_file` (required): the path to the template to be used;
* `template_data_json` (optional): a JSON encoding of the data to populate the template with.

The template file must be in the `scratch` directory or a subdirectory thereof to allow KBaseReport to access it.

Sample code:

``` python
from installed_clients.KBaseReportClient import KBaseReport

    # copy your templates to the scratch directory so the KBaseReport app can access them
    # self.appdir is /kb/module
    copytree(
        os.path.join(self.appdir, 'templates'),
        os.path.join(self.scratch, 'templates')
    )
    
    # instantiate the report client
    kr = KBaseReport(self.callback_url, service_ver='dev')

    # Rendering a single report
    template_data = {
        'page_title': 'My KBase Report',
        'tool_output': { ... },
        'list_of_stuff': [ ... ],
    }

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

The `render_template` and `render_templates` endpoints allow you to render a template file (or set of templates) without requiring you to create a new report. This is useful if, for example, you want to render a template to include in a report with supporting files, or you want to output data in a certain file format.

### `render_template`
Sample code using `render_template` to create an HTML page, which is then added to an extended report:

``` python
# render the report template
result = kr.render_template({
    'template_file': os.path.join(self.scratch, 'templates', 'report.tt'),
    'template_data_json': json.dumps({
        'file_path': data_file,
        'data': {...},
    }),
    'output_file': os.path.join(self.scratch, 'rendered_report.html')
})
# result is in the form [{ 'path': '/path/to/the/rendered/file' }]

# include the result in the html links of an extended report
report_output = kr.create_extended_report({
    'workspace_id': params['workspace_id'],
    'html_links': [
        {
            'name': 'rendered_report.html',
            'path': result[0]['path'],
        },
        ...
    ],
    'direct_html_link_index': 0,
})
```

### `render_templates`

Example of `render_templates` usage to create a set of pages with details from an app's output, and an index page linking to them
```python
# render templates
app_output = {
    'NC_029174': { ... },
    'NC_091276': { ... },
    'NC_172618': { ... },
}
template_args = []

# create individual pages for a set of samples
for nc, nc_data in app_output.items():
    template_args.append({
        'template_file': os.path.join(self.scratch, 'templates', 'sample_report.tt'),
        'template_data_json': json.dumps({
            'sample_id': nc,
            'data': nc_data,
        }),
        'output_file': os.path.join(self.scratch, 'results', nc + '.html'),
    })

# add an index file
template_args.append({
        'template_file': os.path.join(self.scratch, 'templates', 'index.tt'),
        'template_data_json': json.dumps({
            'data': app_output,
        }),
        'output_file': os.path.join(self.scratch, 'results', 'index.html'),

})

# all the output files are in the directory `scratch/results`    
output_files = kr.render_templates(template_args)

# add the whole directory to the report
report_output = kr.create_extended_report({
    'workspace_id': params['workspace_id'],
    'html_links': [
        {
            'name': 'index.html', # this file is shown by default
            'path': os.path.join(self.scratch, 'results'),
            'description': 'results of running app',
        },
        ...
    ],
    'direct_html_link_index': 0,
})

```