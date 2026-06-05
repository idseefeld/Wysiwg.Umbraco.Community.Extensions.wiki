# Setup of WYSIWG Block Grid Elements

## Installation

Add the package to an existing Umbraco website (v15+) from nuget:

`dotnet add package Umbraco.Community.wysiwgUmbracoCommunityExtensions`

## Setup

Start (Debug) the website and login to the backoffice. Go to the settings section and you should find a new dashboard **_WYSIWG_**.

### Version 17+

A new option allows you to enable or disable culture variants for BlockGrid elements. Document types with the BlockGrid should vary by culture and the grid property itself should be shared across cultures to enable the same structure. 

![wysiwg-dashboard v17](https://github.com/user-attachments/assets/7ca37639-be02-4722-bbdc-59bad677089a)


### Version 15+

![wysiwg-dashboard v15](https://github.com/user-attachments/assets/1140123e-41f4-4951-b9e4-b150ca2821e9)

Setup WYSIWG by clicking the button, wait until the success notification and refresh the page.<br>
Now you should find new Document and Data types: 

![doc-data-types](https://github.com/user-attachments/assets/9e7bd020-91f1-42bf-ab33-a70d940dbb4b)

Finally create a document type with template, name it **_Simple Page_** and add a property named _**Grid**_. Enable **_Vary by Culture_** even if you do not support multiple languages. Otherwise you have to disable **_Vary by Culture_** for the three Wysiwg65_Content Elements > Block Elements: Headline, Paragraph and Cropped Picture<br>
Before you proceed in your IDE, you should create the page model with ModelsBuilder. 

_**Otherwise you will get an complie time error regarding `'Umbraco.Cms.Web.Common.PublishedModels.SimplePage'` when you use the following markup.**_

## CSS & HTLM

Place the Datatype "wysiwg65_BlockGrid" on a document type and create a new content node. You should see the new Block Grid view in the backoffice!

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

    <link href="~/styles/wysiwyg-blockgrid.min.css" rel="stylesheet" />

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

The referenced `~/styles/wysiwyg-blockgrid.min.css` is already installed and linked to data type:
![blockgrid-css](https://github.com/user-attachments/assets/11db4912-d807-4f27-8348-0164fb98407e)
_In the screenshot you still see the previous name `/wwwroot/styles/customblockgrid.min.css`._

Read more about [CSS variables](./CSS-Variables).
