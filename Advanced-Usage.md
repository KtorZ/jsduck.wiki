This page covers some advanced command line options that allow you to create guides, videos and other sections that the [official Ext JS 4 documentation][official] has.

## The welcome page

This is the simplest. Just use `--welcome=path/to/your-page.html`. The file should contain only the `<body>` part of an HTML file. You might also want to include your own stylesheet, which you can place to the `<head>` section using something like that:

    --head-html='<link rel="stylesheet" href="style.css" type="text/css">'

## Class categories

To create the listing of classes by categories as seen on the opening page of API Documentation, you use the `--categories` option to specify a JSON file that defines which classes belong to which categories. The file should have the following structure:

    {
        "categories": [
            {
                "name": "Components",
                "groups": [
                    {
                        "name": "Windows",
                        "classes": [
                            "Ext.MessageBox",
                            "Ext.window.*"
                        ]
                    },
                    {
                        "name": "Forms",
                        "classes": [
                            "Ext.FormPanel",
                            "Ext.form.*"
                        ]
                    },
                    ...
                ]
            },
            ...
        ]
    }

You can list the classes one-by-one or use the wildcard `*` to let JSDuck include all the classes matching the specified pattern.

[official]: http://docs.sencha.com/ext-js/4-0/

