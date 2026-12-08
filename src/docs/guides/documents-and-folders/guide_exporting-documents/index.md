---
layout: default
title: Export Documents
nav_order: 4
redirect_from:
  - /guides/v2/guide_exporting-documents-v2.html
  - /guide_exporting-documents-v2.html
parent: Repository Folders and Documents
grand_parent: Guides
---

<!--© 2026 Laserfiche.
See LICENSE-DOCUMENTATION and LICENSE-CODE in the project root for license information.-->

# Export Documents

**Applies to**: Repository API v2.
<br/>
<sup>[See Repository API v1](../guide_exporting-documents-v1/).</sup>

Laserfiche API V2 provides two types of APIs for retrieving a document from the repository:

- **Simple Export:** this is for exporting documents in a _synchronous_ style. The export may time out, and hence fail, if it takes longer than 60 seconds.
- **Async Export:** this is for exporting documents in an _asynchronous_ style, i.e. using the [long operation](../../../getting-started/guide_long-operations/).

## Simple Export

Retrieve a document from the repository in a synchronous style, using the following POST request.
**Request Overview**

```
POST https://api.laserfiche.com/repository/v2/Repositories/*{repositoryId}*/Entries/*{entryId}*/Export?pageRange=*{pageRange}*
```

- The **pageRange** parameter is a comma-separated range of pages to include. Ex: 1,3,4 or 1-3,5-7,9. This value is ignored when exporting the document as **Edoc** or **AlternateEdoc**, neither of which is made of pages. If no value is given, the API will export all pages.
- A Laserfiche administrator may configure the document repository to have audit reasons that can be selected when performing various actions. These audit reasons include "Export" audit reasons, which give specific reasons on why a document may need to be exported. You can include an auditReasonId and optionally a comment in the request body. The available audit reasons for a repository can be retrieved through this GET request:

```
GET https://api.laserfiche.com/repository/v2/Repositories/{repositoryId}/AuditReasons
```

The **request body** has the following structure:

- **auditReasonId:** the ID of the audit event to associate with the export operation.
- **auditReasonComment:** the comment of the audit event to associate with the export operation.
- **part:** the part of the document to export. Options include: **Image**, **Text**, **Edoc**, and **AlternateEdoc**.
- **alternateEdocName:** the name of the alternate electronic document to export. Required when **part=AlternateEdoc**, and rejected with a 400 on any other part rather than silently ignored. A name the document does not have is a 404. See the [Alternate electronic documents guide](../guide_alternate-electronic-documents/) for the naming rules and the rest of that surface.
- **imageOptions:** the options applied when exporting as **Image**, i.e. when **part=Image**.
  - **format:** the image format to export as. Options include: **MultiPageTIFF**, **SinglePageTIFF**, **PNG**, **PDF**, and **JPEG**. The default value is MultiPageTIFF. MultiPageTIFF format is a single multi-page TIFF file. SinglePageTIFF format is multiple single-page TIFF files (in a single zip file).
  - **encoding:** the compression of the pages in a TIFF export. Only applicable when format is **MultiPageTIFF** or **SinglePageTIFF**; any other format with an encoding is rejected with a 400. Options include:
    - **AsStored** (the default when encoding is omitted): the stored pages are copied without being decoded, so the export is about the size of the stored document. Pages keep the compression they are stored in: most often CCITT G4, LZW or JPEG inside the TIFF (compression 7), sometimes CCITT G3, Deflate or PackBits. Some older TIFF readers cannot open JPEG or Deflate inside a TIFF; for those, use **Lossless**. Pages that must be redrawn (annotations, redactions, rotation, a watermark) are written G4 when black-and-white and LZW otherwise. In a **MultiPageTIFF**, if a page cannot be copied or redrawn into the export, the whole export is written uncompressed instead, with the same pixels.
    - **Lossless:** CCITT G4 or LZW only, with the same pixels as Uncompressed at a fraction of the size. Black-and-white pages are normally G4; pages that render in gray or color (including a black-and-white page with an included color annotation) are LZW. No page is written as JPEG inside the TIFF, so use Lossless for readers that cannot open compression 7.
    - **Uncompressed:** every page is decoded and written uncompressed (black-and-white pages stay G4). This was the output when encoding was omitted, before AsStored became the default; set it to keep that output.
    - **G4:** every page is converted to black and white and written CCITT G4.
    - **LZW:** every page is decoded and written LZW at its own bit depth.
    - **JPEG:** pages are re-encoded as JPEG inside the TIFF using **jpegCompressionLevel**; black-and-white pages without annotations stay G4.
  - **jpegCompressionLevel:** the quality level for JPEG compression when exporting as **Image**. The value must be between 0 and 100 (inclusive). The default value is 70.
  - **includeAnnotations:** indicates if the annotations need to be included. The default value is true.
  - **convertPdfAnnotations:** indicates if the annotations on the image need to be converted to PDF annotations when exporting to PDF format. The default value is true. This option is only applicable when exporting to PDF format and includeAnnotations is true.
  - **pagePrefix:** the page prefix of the individual files, when exporting to multi-file format (e.g.zip). The value must have a length of at most 10 characters and only valid characters that can be included in file names are allowed. The default value is ", Page ".
  - **includeRedactions:** indicates if redactions are included. The default value is true.
  - **watermark:** the watermark element added to the image. This includes the following properties:
    - **text:** the text of the watermark. The value must be a string with a length of at most 100 characters and must not be all whitespace characters. Using emojis in the text is not supported.
    - **position:** the position of the watermark. The default value is DeadCenter. Assuming that the page is divided into a 3x3 grid, then position can be specified using the following values:
      - TopLeft, TopCenter, TopRight, MiddleLeft, DeadCenter, MiddleRight, BottomLeft, BottomCenter, BottomRight.
    - **rotationAngle:** the rotation angle of the watermark. The value must be between 0 and 360 (inclusive). The default value is 0.
    - **pageSpanPercentage:** the percentage of the page that the watermark spans on. The value must be between 1 and 100 (inclusive). The default value is 50.
- **textOptions:** the options applied when exporting as **Text**, i.e. when **part=Text**. - **includeRedactions:** indicates if redactions are included. The default value is true. - **redactionCharacter:** the character that replaces the original character in a redacted text. The value must be a string of length 1 and must not be a whitespace character. The default value is "X".
  If export is successful, the API will return a 200 HTTP response status code with a _download link_ in the response. Make another HTTP call to that download link to return the exported file.

```
HTTP 200 OK
```

```json
{
  "@odata.context": "https://api.laserfiche.com/repository/v2/$metadata#Repositories('r-abc123')/entries(2161949)/Export",
  "value": "{downloadLink}"
}
```

### Large TIFF exports

A TIFF file cannot be larger than 4 GB. A **MultiPageTIFF** export that is larger than 4 GB fails with a 400 (`invalidRequest`) instead of returning a file with pages missing. For **ExportAsync**, the task fails with the same error. An **Uncompressed** export that would be too large is rejected before any page is rendered.

To export a document that large, do one of the following:

- Export fewer pages at a time with **pageRange**.
- Use **SinglePageTIFF**, which writes each page as its own file.
- Export as **PDF**.
- If **encoding** is **Uncompressed**, change it to **Lossless**, which writes the same pixels in less space. This does not help if an **AsStored** or **Lossless** export was itself written uncompressed (see **AsStored** above).

## Async Export

Retrieve a document from the repository in an asynchronous style, using te following POST request.
**Request Overview**

```
POST https://api.laserfiche.com/repository/v2/Repositories/*{repositoryId}*/Entries/*{entryId}*/ExportAsync?pageRange=*{pageRange}*
```

The query parameters and the request body structure is the same as the **Simple Export** API.
If export is started successfully, the API will return a 202 HTTP response status code with a _task ID_.

```
HTTP 202 Accepted
```

```json
{
  "@odata.context": "https://api.laserfiche.com/repository/v2/$metadata#Repositories('r-abc123')/entries(2161949)/ExportAsync",
  "@odata.type": "#Laserfiche.Repository.StartTaskResponse",
  "taskId": "98b07b1d-2a0f-4f7e-843d-28335a7ddfa2"
}
```

The _task ID_ can be used to check the status of the export task and retrieve its result.

```
GET https://api.laserfiche.com/repository/v2/Repositories/{repositoryId}/Tasks?taskIds={taskId}
```

```
HTTP 200 OK
```

```json
{
  "@odata.context": "https://api.laserfiche.com/repository/v2/$metadata#Tasks",
  "value": [
    {
      "id": "98b07b1d-2a0f-4f7e-843d-28335a7ddfa2",
      "taskType": "ExportEntry",
      "percentComplete": 100,
      "status": "Completed",
      "startTime": "2023-09-07T14:12:26.6577411Z",
      "lastUpdateTime": "2023-09-07T14:12:32.1602651Z",
      "errors": [],
      "result": {
        "entryId": 2161949,
        "uri": "{downloadLink}"
      }
    }
  ]
}
```

Make another HTTP call to the _download link_ to return the exported file.
