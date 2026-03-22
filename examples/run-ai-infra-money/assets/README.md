# Assets

Photo assets are not included in the repository (too large for git).

To make this example work with photos:

1. Place your photo in `originals/` as `personal-photo-01.jpg`
2. Copy the same file to `selected/cover-candidate-01.jpg`
3. Copy the same file to `derived/cover-main.jpg`

The `carousel.html` references `./assets/derived/cover-main.jpg` for the cover.
Without the photo, all slides except the cover will render correctly.
