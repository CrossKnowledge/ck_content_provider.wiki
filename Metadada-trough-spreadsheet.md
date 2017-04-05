=== Structure of the provider file (provider.csv)===

<tab class=wikitable sep=bar head=top>
Name | Type | Example Value | Required | Description
displayName | Alphanum |CK Solution | true | Display provider name 
description | Alphanum |Learning resources that are unique to some of the solutions that CrossKnowledge has to offer. | true | Description of the provider
behaveLikeCrossKnowledge | Boolean | true|false | If content is the Crossknowledge.
</tab>

'''MR1 :''' This file is not mandatory. If there isn't a file, the provider has values null.

'''MR2 :''' If behaveLikeCrossKnowledge is null this value default is true.

=== Structure of meta data in Excel (catalog.csv)===
The Excel has the following field:

<tab class=wikitable sep=bar head=top>
Name | Type | Example Value | Required | Description
courseid | Alphanum | LEAD1 | true | Id of content	
title | Alphanum | Management | true | title of content	
description | Alphanum |  | false | 
locale | fr OR fr_FR | fr | true | Language of the content
summary | Alphanum | How to manage | false | Description of the content
type | TBD | | false | "a" => Audio, "d" => Document to download, "p" => Image, "i" => Interactive content (Scorm), "r" => Reading document, "v" => Video, "w" => Website, Url => public file hosted at other servers, etc.
subtype | Alphanum | | true | If the content is categorized, put category here
runtime | CKLM_VIDEO/CKLM_FILE/CKLM_SCORM/CKLM_AICC | CKLM_VIDEO | true | The technical runtime used to launch the content
tags | Alphanum |<nowiki>Communication|Leadership</nowiki> | false | Tags, separate by the pipe in Excel
themes | Alphanum |<nowiki>Managament>Leader|Business</nowiki> | false | Themes, separate by the pipe in Excel, and for the sub theme separate by '>'.<br/> Also used to distinct groups of LRs from each other in the CKLM interface: the theme is the name for the column of groups of LRs on the page to edit a Filtered selection. If subtheme is used, the theme>subtheme combination will appear in CKLM as 1 single name for the column in the page to edit Filtered selections.
authorid | Alphanum |FREDERICO_LOPES | false | Author id, as found in an external excel file
duration | Numeric | 5 | false | Duration, the time to read the content in minutes
targetaudience | Alphanum |Leader, senior manager, manager | false | List of audience
scoreinprogress | y or n | n | false | If the content has a system of score, yes(y) or not (n)
level | Numeric | 3 | false | level of the content in CKLS
objectives | Alphanum | Step to coaching | false | What will you learn
detailedcontent | Alphanum | Business strategy | false | Included
publication_date | Date | 01/01/2017 | false | Publication date the content
content_url | Link |  | false | Is required if type is equals w
thumbnail | Link |  | false | Is required if type is equals w
alternate_url | Link |  | false | Used to type equals w
subtitle | Link |  | false | Used to type equals w
</tab>


'''MR1 :''' There are as much file metadata as exiting locales. The locale used for content will be the locale in the file, in the locale column.

'''MR2 :''' If publication date is null in csv, this date is current date.

=== Structure of the authors file (authors.csv)===

<tab class=wikitable sep=bar head=top>
Name | Type | Example Value | Required | Description
authorid | Alphanum |FREDERICO_LOPES | true | Author id, as found in an external excel file
firstname | Alphanum |Frédérico | true | Author first name
lastname | Alphanum |Lopes | true | Author last name
locale | fr OR fr_FR, ... | en | false | the locale used for the biography, if is empty used the content
biography | Alphanum | Educação para a imagem e para o som na sociedade tecnológic | false | the biography of the author
jobtitle | Alphanum |  | false | 
company | Alphanum | Crossknowlegde | false | 
email | Alphanum |  | false | e-mail adress
</tab>

'''MR1 :'''  This file is not mandatory. If there isn't a file, the author will not created

'''MR2 :'''  If locale of the content is encontred in catalog use this in biography else use any locale.

=== Provider folder structure ===
The folder with the files above has to be in this structure:

* <provider-flag>/
** <provider-flag>/input/
** <provider-flag>/input/provider.csv
** <provider-flag>/input/catalog.csv
** <provider-flag>/input/authors.csv
** <provider-flag>/input/files/provider.jpg (Provider thumbnail)
** <provider-flag>/input/files/<all_content_files>

=== Nomenclature for files ===
* authorThumbnail (author) : {AuthorID}.jpg

===Rules to create LOV ===
We have in the metadata file, these following data :
*refId
*locale
*url

If type of learning resource is equals "w", the values are in csv.

The files will be:
*to url: 
**to CKLM_VIDEO : 
***if ''CourseID_fr-FR_HQ.mp4'' exists this file is used 
***else ''CourseID_HQ.mp4'' is used 
**to CKLM_SCORM : 
***if ''CourseID_fr-FR.zip'' exists this file is used 
***else ''CourseID.zip'' is used 
**to CKLM_FILE : 
***if ''CourseID_fr-FR.pdf'' exists this file is used 
***else ''CourseID.pdf'' is used 
**to CKLM_AICC : 
***if ''CourseID_fr-FR.zip'' exists this file is used 
***else ''CourseID.zip'' is used 
*to alternateUrl: 
**to CKLM_VIDEO : 
***if ''CourseID_fr-FR_LQ.mp4'' exists this file is used 
***else ''CourseID_LQ.mp4'' is used 
*to subtitles : <br/>
**if ''CourseID_fr-FR.vtt'' exists, this file is used 
**else if ''CourseID.vtt'' is used 
**else no subtitle for the LOV
* thumbnail
** if CourseID_fr-FR_thumbnail.jpg exists this file is used
** else CourseID_thumbnail.jpg is used
