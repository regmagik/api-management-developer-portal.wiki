Welcome to the API Management developer portal wiki!

When running in development, at localhost:8080, and doing Publish you may need to disable CORS, since the publish is using the managed instance of the developer portal.

## <a name="fix"></a> Fix Publish from localhost designer mode
When opening localhost designer and trying to publish you may get CORS error: 
Access to XMLHttpRequest at 'https://apimboris.developer.azure-api.net/publish' from origin 'http://localhost:8080' has been blocked by CORS policy: Request header field authorization is not allowed by Access-Control-Allow-Headers in preflight response.

One way to solve this error while publishing from localhost:8080 is to disable CORS by passing parameters to Chrome via command line. For example, run the following command as administrator:
```
"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" --disable-web-security --disable-gpu --user-data-dir=c:\users\cors-off
```

