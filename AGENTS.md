# MageSuite_FileUpload

## Overview

- Module: `MageSuite_FileUpload`
- Namespace: `MageSuite\FileUpload`
- Package: `creativestyle/magesuite-file-upload`
- GitLab repo: `magesuite/file-upload`
- Project: reusable MageSuite module
- Depends on (none declared in `etc/module.xml`, see Known inaccuracies):
  - `Magento_Cms`: `Wysiwyg\Images\Storage` extension lists and the upload plugin
  - `Magento_Widget`: the `file_link_widget` widget and the widget declaration plugin
  - `Magento_MediaGallerySynchronization`, `Magento_MediaGalleryIntegration`: extension lists of the new media gallery
  - `Magento_Ui`: image-uploader mixin
- Admin config: none
- Used by: `creativestyle/magesuite-widget-notification-modal` (sequences this module, injects `Model/ParseFilePathFromMediaDirectoryUrl.php`, plugs into the widget declaration)

## Summary

Extends the Magento WYSIWYG media gallery and the new media gallery so that non-image files (PDF, Office documents, CSV, XML, archives, MP4/WebM video) and WebP/SVG images can be uploaded and selected, and keeps Magento's image adapter (GD2 and ImageMagick) from trying to open, resize or save those files. It also adds the `File URL` CMS widget, which lets an editor pick a file from the media library and inserts it into content as a `{{media url="..."}}` directive.

## Features

### 1. Additional upload file types (MGS-5248, MOV-240, FC-74, IPET-3235, LP-3021)

- Why: editors need documents and videos in CMS/content constructor, and WebP/SVG wherever PNG/JPG are allowed
- Entry: `etc/di.xml` (global) arguments for `Magento\Cms\Model\Wysiwyg\Images\Storage` (`extensions` → `allowed`, `media_allowed`, `image_allowed`), `Magento\MediaGallerySynchronization\Model\FetchMediaStorageFileBatches` (`fileExtensions`), `Magento\MediaGalleryIntegration\Plugin\SaveImageInformation` (`imageExtensions`)
- Entry: `Plugin/Cms/Model/Wysiwyg/Images/Storage/UnsetUploadedFileType.php`, `before` `uploadFile`, global, plugin `set_file_uploaded_type_to_null`, no sortOrder
- Entry: `view/adminhtml/web/js/form/element/image-uploader-mixin.js` on `Magento_Ui/js/form/element/image-uploader`, appends `svg` and `webp` to `allowedExtensions` when it is a string
- Logic:
  - the plugin always passes `type = null` to `Storage::uploadFile()`, so every gallery upload is validated against the `allowed` list (extensions and MIME types), not `image_allowed`/`media_allowed`
  - arrays merge with Magento core lists; this module only adds entries
- Gotchas:
  - a new type must be added in up to four places: `Storage` `allowed` (+ `media_allowed`/`image_allowed`), `nonImageFilesExtensions` (feature 2) when it is not an image GD/ImageMagick can open, and the two new media gallery lists
  - `svg` is not in the `Storage` lists here; it is only added to the new media gallery and the UI uploader mixin
  - `SaveImageInformation` is configured in two separate `<type>` blocks in `etc/di.xml` (pdf added later); both merge
  - `csv` is mapped to MIME `text/plain`; `xls` to `application/vnd.ms-office`

### 2. Skip image processing for non-image files (MOV-574)

- Why: the gallery passes every uploaded file to the image adapter (thumbnails, resize); non-image files must not reach it. Moved from a GD2-only plugin to `AbstractAdapter` so ImageMagick is covered too
- Entry: `Plugin/Magento/Framework/Image/Adapter/AbstractAdapter/DisableImageProcessingForNonImageFiles.php`, `around` `open`, `save`, `resize` on `Magento\Framework\Image\Adapter\AbstractAdapter` (so GD2 and ImageMagick), global, sortOrder 10; extension list injected as `nonImageFilesExtensions` in `etc/di.xml`
- Logic:
  - `open`/`save` are skipped when the file extension is in the list; `save` without destination always proceeds
  - `resize` is skipped when no source file was opened (`getFileSrcName()` empty)
- Gotchas:
  - extension check is case-sensitive: `FILE.PDF` is still processed
  - the list contains `webp`, so WebP files are never opened/resized by the adapter either (no thumbnails)
  - applies globally to every image adapter call, not only the gallery

### 3. File URL widget (TOYS-625)

- Why: insert a link to an uploaded file into CMS content
- Entry: `etc/widget.xml` widget `file_link_widget`, class `Widget/FileLink.php`; parameter `file_url` rendered by `Block/Adminhtml/Widget/FileChooser.php` (text input + button opening `cms/wysiwyg_images/index` with `type=file`)
- Entry: `Plugin/ParseFileUrlInWidget.php`, `before`/`after` `getWidgetDeclaration` on `Magento\Widget\Model\Widget`, global, sortOrder 10
- Logic:
  - before: the gallery returns an admin `___directive/<base64>` URL; `Model/ParseFilePathFromMediaDirectoryUrl.php` decodes it to a media-relative path (e.g. `wysiwyg/file.pdf`); other URLs become `''`
  - after: the inserted widget declaration is replaced by `{{media url="<path>"}}`, so the content does not contain the widget at all
  - `Widget/FileLink.php` (only when the widget directive is kept) renders the media base URL + `file_url`, unescaped
- Gotchas:
  - a manually typed URL that is not a `___directive` URL is turned into an empty path
  - magesuite-widget-notification-modal relies on `ParseFilePathFromMediaDirectoryUrl`; keep its signature

## Known inaccuracies

- `etc/module.xml` has no `<sequence>`, although the module configures and plugs classes of `Magento_Cms`, `Magento_Widget`, `Magento_MediaGalleryIntegration`, `Magento_MediaGallerySynchronization` and `Magento_Ui`
- commit `981ffd3` cites IPET-3180 (social login modal bug) for the null-destination fix in `DisableImageProcessingForNonImageFiles`; the ticket does not match
- MOV-574 is titled "Allow PDF upload in media gallery"; the commit moved the processing guard from GD2 to `AbstractAdapter` for ImageMagick
- `README.md` only links to an external documentation page

## Tests

- `Test/Unit/Plugin/ParseFileUrlInWidgetTest.php`: directive URL parsing, widget declaration replaced only for `FileLink`
- `Test/Unit/Widget/FileLinkTest.php`: rendered media URL, empty output without `file_url`
- both use `Magento\TestFramework\ObjectManager`, so they need the integration framework: `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-file-upload/Test/` (run as in `mgs-cli`)
- Not covered: extension lists, `UnsetUploadedFileType`, `DisableImageProcessingForNonImageFiles`, the JS mixin
