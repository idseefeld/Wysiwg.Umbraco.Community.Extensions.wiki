The _**Generic Component**_ module makes it possible to pick a custom `ViewComponent` as block content.
The backoffice preview will be rendered via API request of the `ViewComponent` Razor view like in the regular frontend.

This will not require the normal backoffice extension, but the backoffice preview performance will be degraded.

The component picker finds all `classes` decorated with the `[BlockElementComponent]` attribute e.g.:
```
using WysiwgUmbracoCommunityExtensions.Attributes;
...

[BlockElementComponent]
public class ContactFormBlock : ViewComponent
...
```
