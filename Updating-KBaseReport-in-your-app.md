KBaseReport must be updated to version 3.1 or later. On AppDev and CI, the latest version of KBaseReport is available under the `dev` tag.

If you have a KBaseReportClient in `lib/installed_clients/KBaseReportClient.py`, you will need to reinstall it to take advantage of the new methods added in 3.1.

```
kb-sdk install -t dev KBaseReport
```

Within your code, instantiate the client with the `service_ver` argument:

``` py
        self.reporter = KBaseReport(self.callback_url, service_ver='dev')
```
