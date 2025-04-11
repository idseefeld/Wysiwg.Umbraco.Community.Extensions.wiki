### These are the correct steps for getting started:

## Installation

Add the package to an existing Umbraco website (v15+) from nuget:

`dotnet add package Umbraco.Community.wysiwgUmbracoCommunityExtensions`

Currently you need to manually setup the Block Grid views in the backoffice. This will be automated in a future release: While debuging your website call /umbraco/swagger and choose from the dropdown *wysiwgUmbraco Community Extensions Backoffice API*, authorize (in the popup leave client_secret blank) and click *Try it out* and _**Execute**_ buttons in the install panel. This should respond with status 200: "Installed"<br>
![Screenshot: swagger dashboard](https://github.com/idseefeld/Wysiwg.Umbraco.Community.Extensions/blob/0e2b927b120908aee72b9adfde5641f0be680f19/docs/screenshots/swagger-install.jpg)

Now go to the settings section of the backoffice and you should find new Document and Data types:<br>

![Screenshot: document and data types](https://github.com/idseefeld/Wysiwg.Umbraco.Community.Extensions/blob/0e2b927b120908aee72b9adfde5641f0be680f19/docs/screenshots/doc-data-types.jpg)

Before you proceed in your IDE, you should create a "**_Simple Page_**" document type with template with.<br>
Add property "**_Grid_**", select property editor "**_Block Grid_**" and configuration "**_wysiwg65_BlockGrid_**". Choose Label above in the appearance section.<br>
Allow the page at root.

Finally build the typed models with ModelsBuilder. <br>
_**Otherwise you will get an compile time error regarding `'Umbraco.Cms.Web.Common.PublishedModels.SimplePage'` when you use the following markup.**_

## CSS & HTLM
In your IDE (e.g. Visual Studio) you should find the file `\Views\SimplePage.cshtml` which will not do much in its initial state.
An example markup for the page could be:
```html
@using Umbraco.Cms.Web.Common.PublishedModels;
@inherits Umbraco.Cms.Web.Common.Views.UmbracoViewPage<SimplePage>
@{
    Layout = null;
}
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />

    <title>Simple Page</title>

    <link rel="shortcut icon" type="image/png" href="/favicon.png" />

    <link href="~/styles/customblockgrid.min.css" rel="stylesheet" />

    <style>
        figure{
            margin: 0
        }
        figure img{
            width: 100%;
        }
        body, html{
            margin: 0;
        }
        #canvas{
            max-width: 1200px;
            margin: 0 auto;
        }
    </style>
</head>
<body id="top">
    <div id="canvas">
        @await Html.GetBlockGridHtmlAsync(Model.Grid)

        <footer>
            <a href="/umbraco" target="_blank">backoffice</a>
        </footer>

    </div>
</body>
</html>
```

Currently the _**Crop Alias**_ Dropdown on the **_Picture with Crop_** Block Grid element is configured with data type _**wysiwg65_CropNames**_ and correspond with the crops defined on data type _**wysiwg65_ImageMediaPicker**_. You can change the values and add more crops.
There are known issues with Original [none] option, as it will be rendered only in backoffice and you need to configure the same crops on data type _**Image Cropper**_ (or the cropper used on _**Image**_ media type)

The referenced customblockgrid.min.css could be extracted from the backoffice data type:
![Screenshot: wysiwg65_BlockGrid data type](https://github.com/idseefeld/Wysiwg.Umbraco.Community.Extensions/blob/0e2b927b120908aee72b9adfde5641f0be680f19/docs/screenshots/blockgrid-css.jpg)

Just click the [Link to default layout stylesheet]() and copy the content into file `wwwroot/styles/customblockgrid.min.css`.
