# Product photos

One picture per **model**. The brand-new card and the pre-owned card for
the same model share it, so 24 pictures cover all 34 listings.

Name the file after the model and storage, lower case, words joined by
hyphens:

    iphone-13-pro-max.jpg
    iphone-11.jpg

Then add the line in `index.html` under `MODEL_PHOTOS`:

    "iPhone 13 Pro Max": "photos/iphone-13-pro-max.jpg",

Nothing else needs changing. Both cards, the search dropdown and the
cart all pick it up.

## What makes a usable photo

- Square-ish, at least 600x600, under about 300KB once saved for the web.
- Plain light background, phone square to the camera, same framing each time.
- Daylight, no flash.

## Pre-owned

A shared model picture is fine for a used phone **because the card says
so**: the pre-owned card carries a line stating the picture shows the
model and that the handset's condition is confirmed in store. If a real
photo of an individual handset is ever wanted instead, that needs the
photo field in the manager app, not this folder.
