There are two ways to attach labels to the uploaded strings using Crowdin CLI

1. Specify Labels for each file-group in the `crowdin.yml` configuration file:

    Example:
    ```
    files: [
         {
             'source': ...
             'translation': ...
             'labels': [
                 "main-menu",
                 "application",
                 ...
             ]
             ...
         }
    ]
    ```

2. Specify Labels as command parameters:

    Example:

    `crowdin upload sources -s "..." -t "..." --label "main-menu" -- label "application"`