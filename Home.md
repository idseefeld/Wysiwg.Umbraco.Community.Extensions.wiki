# Welcome to the Wysiwg.Umbraco.Community.Extensions wiki!
This package is my approach to get into the new backoffice "_**[Bellissima](https://docs.umbraco.com/umbraco-cms/customizing/project-bellissima)**_".
Indeed it is overwhelming as a lot of new technologies are involved.

During my exploration I found another approach by [Rick Butterfield](https://github.com/rickbutterfield) and his package [BlockPreview](https://github.com/rickbutterfield/BlockPreview). BlockPreview reuses the Razor views for the frontend rendering in the backoffice.

Currently I am not sure how much time I shall invest into my approach and where the advantages might be. I definitely like the idea of reused modules as we all have not the time and technical skills to to do a job twice and keep it up to date. Therefore I like to proceed with another approach. I shall build a solution which will reuse the backoffice web components in the frontend. This gives developers with focus on frontend technologies the opportunity to stick with their tech stack. May be this will enable a new way of editing directly in the frontend - ideally in place.

![BOvsFrontend-v3](https://github.com/user-attachments/assets/d01ca900-5f39-4d7d-b7e4-8ef29eecb034)

1. [Setup of WYSIWG Block Grid Elements](./Setup-of-WYSIWG-Block-Grid-Elements)
2. [CSS Variables](./CSS-Variables)

## Video Demo
[Watch a demonstration on YouTube](https://youtu.be/myfRycBckF8)


## Fix for Umbraco version 15.4.0
On pages where you use the WYSIWG BlockGrid you need to enable _**Vary by Culture**_ and _**Vary by Segment**_.

Version 15.4.0 of this package adds a new update option for the content elements like _Headline_, _Paragraph _and _Cropped Picture_
This was necessary, because Umbraco has removed the _Vary by segment_ setting from element types and does not remove these during update.

## Errata
In release 15.3.0-beta the setup instructions are not complete! <br>
[Read the updated version here.](https://github.com/idseefeld/Wysiwg.Umbraco.Community.Extensions/wiki/errata-release-15.3.0%E2%80%90beta)
