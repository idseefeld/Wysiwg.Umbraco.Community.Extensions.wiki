# More Layout Configurations

Currently this package creates and configures four layout elements for its BlockGrid.
Umbraco needs for each column / area setup a dedicated content element.
My solution handles up to 50 of these. You just have to name their alias `wysiwg65_layoutX` where X is a number from 1 to 50:
`wysiwg65_layout1, wysiwg65_layout2, wysiwg65_layout3, ..., wysiwg65_layout50`

If you really need more layout configurations you can add a partial view `[YOUR_PATH_TO_WEBSITE]\Views\Partials\blockgrid\items.cshtml` with this content:
```html
@using Umbraco.Cms.Core.Models.Blocks
@using Umbraco.Extensions
@model IEnumerable<BlockGridItem>
@{
    if (Model?.Any() != true) { return; }
}

<div class="umb-block-grid__layout-container">
    @foreach (var item in Model)
    {
        var areasTemplates = new List<string>();
        for (var i = 1; i <= 50; i++)
        {
            areasTemplates.Add($"{WysiwgUmbracoCommunityExtensions.Constants.Prefix}layout{i}");
        }
        var alias = areasTemplates.InvariantContains(item.Content.ContentType.Alias)
        ? WysiwgUmbracoCommunityExtensions.Constants.DefaultItemAreasTemplate
        : item.Content.ContentType.Alias;
        var componentFolder = alias.StartsWith(WysiwgUmbracoCommunityExtensions.Constants.Prefix) ? WysiwgUmbracoCommunityExtensions.Constants.Prefix.Replace("_", "/") : "Components/";
        var partialViewName = string.Concat(BlockGridTemplateExtensions.DefaultFolder, componentFolder, alias);

        <div class="umb-block-grid__layout-item"
             data-content-element-type-alias="@alias"
             data-content-element-type-key="@item.Content.ContentType.Key"
             data-element-key="@item.ContentKey"
             data-col-span="@item.ColumnSpan"
             data-row-span="@item.RowSpan"
             style=" --umb-block-grid--item-column-span: @item.ColumnSpan; --umb-block-grid--item-row-span: @item.RowSpan; ">
            @{
                try
                {
                    @await Html.PartialAsync(partialViewName, item)
                }
                catch (InvalidOperationException)
                {
                    <p>
                        <strong>Could not render component of type: @(alias)</strong>
                        <br />
                        This likely happened because the partial view <em>@partialViewName</em> could not be found.
                    </p>
                }
            }
        </div>
    }
</div>
```

Within the `for`-loop in line 12 you can increase the maximum to your needs.