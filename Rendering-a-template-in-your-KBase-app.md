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

    # render a template file (in the scratch directory so can be accessed by the KBaseReport app)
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



    # Rendering a set of templates
    data = {
        'this': { ... },
        'that': { ... },
        ...
    }

    html_links = []
    for item in some_list_of_items:
        output = kr.render_template({
            'template_file': os.path.join(self.scratch, 'templates', 'report_template.tt'),
            'template_data_json': json.loads(data[item]),
            'output_file': os.path.join(self.scratch, 'html_files', item + '.html'),
        })
        html_links.append(output[0].path)


    index_file = kr.render_template({
        'template_file': os.path.join(self.scratch, 'templates', 'index_template.tt'),
        'output_file': os.path.join(self.scratch, 'html_files, 'index.html'),
    })
    html_links.prepend(index_file[0].path)

    # create the extended report
    kr.create_extended_report({
        'html_links': html_links,
        'direct_html_link_index': 0,
        'workspace_name': params['workspace_name'],
        ... (etc.)
    })
