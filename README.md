# Contao PocketBase DIETL.MOBI Bundle

A Contao 6 bundle that connects a [PocketBase](https://pocketbase.io) backend (the data store of the DIETL.MOBI mobile app) with your Contao website. It syncs the app's collections into Contao, exposes them in the back end, and provides front end modules and content elements that mirror the app: galleries, a wine list, a photo map and a timeline.

## Features

### Synchronisation
- Two-way sync between PocketBase collections and Contao tables (`tl_pb_*`): galleries, photos, routes, waypoints, wine, wine categories, books, to-dos, shopping lists, story maps, timeline events and more.
- Back end modules to browse and edit the mirrored records, with a sync button and a console command.
- Media files (photos, thumbnails) are downloaded to `files/mobi/`.
- Insert tags and generic content elements to output any synced entity (single record or list).

### Front end modules and content elements
Every module below is available both as a front end module and as a content element.

| Type | Description |
|---|---|
| **Gallery** | Gallery overview (cards) and photo grid with a PhotoSwipe lightbox. Optional per-photo permissions. |
| **Wine list** | Paginated, filterable list (e.g. white wine) with search fields and preview images. A click opens a floating, draggable detail dialog with all metadata, all photos and a map tab (Leaflet) that locates the winery. |
| **Photo map** | Leaflet map showing the geo points of photos, with a gallery filter. Clicking a photo opens a lightbox with all photos of that gallery. |
| **Timeline** | Horizontal time axis with 45° rotated labels above and below the line, and tiles for events, galleries, routes and restaurant visits. Type filters, dark-theme friendly. A click on a tile opens a detail dialog with all images and data. |

### Per-photo permissions
Visibility can be controlled for each single photo (table `tl_pb_photo_access`, not synced), so that e.g. family sees more photos than friends. Permissions are enforced in all gallery and map listings.

### Performance
- Images are resized through the Contao image studio.
- Timeline thumbnails are generated server-side in the background and cached.

## Requirements
- PHP ^8.1
- Contao ^6.0
- A reachable PocketBase instance with a superuser account
- GD extension (EXIF recommended) for thumbnail generation

## Installation

```bash
composer require michael-dietl/contao-pb-dietl-mobi-bundle
php vendor/bin/contao-console contao:migrate
php vendor/bin/contao-console cache:clear
php vendor/bin/contao-console assets:install --symlink
```

## Configuration

In the Contao back end under *System → Settings*, set:

- PocketBase URL
- PocketBase user name (superuser)
- PocketBase password

Then run the sync from the back end button or sync a single table via the console:

```bash
php vendor/bin/contao-console dietl:mobi:sync tl_pb_books
```

Create front end modules or content elements of the types *Wine list*, *Photo map* and *Timeline* and place them on a page.

## Notes
- Files in `files/mobi` are publicly reachable by URL; per-photo permissions only hide photos in the listings.
- Local-only data must not be added to synced tables, because a sync replaces all rows. Use separate tables instead.
- The map uses Leaflet and OpenStreetMap tiles; the wine map geocodes via Nominatim.

## License

GPL-3.0-or-later © Michael Dietl
