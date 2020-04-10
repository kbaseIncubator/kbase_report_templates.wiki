Template rendering is performed using the KBaseReport app, which is included as an installed client in new python KBase apps.

There are two ways to render templates using the KBaseReport app. If you only plan on creating one HTML file as the output of your app method, you can use the `template` parameter of the KBase extended report. The value should be a `dict` containing the following key-value pairs:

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
            'template_data_json': json.loads(template_data),
        },
        'workspace_id': params['workspace_id'],
    })

```

Note that you cannot use the `direct_html` or `html_links`/`direct_html_link_index` options at the same time; the KBaseReport app will return an error.

## Multiple HTML files

If you create multiple HTML files as part of your report, you will need to use KBaseReport's `render_template` function. 

``` python

    # Rendering a set of templates
    data = {
        'this': { ... },
        'that': { ... },
        ...
    }

    html_links = []
    for item, item_data in data.items():
        output = kr.render_template({
            'template_file': os.path.join(self.scratch, 'templates', 'item_report_template.tt'),
            'template_data_json': json.loads(item_data),
            'output_file': os.path.join(self.scratch, 'html_files', item + '.html'),
        })
        # output is in the form [{ 'path': '/path/to/the/rendered/file' }]
        html_links.append(output[0].path)


    index_file = kr.render_template({
        'template_file': os.path.join(self.scratch, 'templates', 'index_template.tt'),
        'output_file': os.path.join(self.scratch, 'html_files, 'index.html'),
    })
    # ensure this is the file shown in the report section of the narrative
    html_links.prepend(index_file[0].path) 

    # create the extended report
    ext_report = kr.create_extended_report({
        'html_links': html_links,
        'direct_html_link_index': 0,
        'workspace_id': params['workspace_id'],
    })
    return {
        'report_name': ext_report['name'],
        'report_ref':  ext_report['ref'],
    }
