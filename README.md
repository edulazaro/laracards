![Laracards](art/banner.png)

# Laracards for Laravel: editorial social cards and blog covers

<p align="center">
    <a href="https://github.com/edulazaro/laracards/actions/workflows/tests.yml"><img src="https://github.com/edulazaro/laracards/actions/workflows/tests.yml/badge.svg" alt="Tests"></a>
    <a href="https://packagist.org/packages/edulazaro/laracards"><img src="https://img.shields.io/packagist/v/edulazaro/laracards" alt="Latest Stable Version"></a>
    <a href="https://packagist.org/packages/edulazaro/laracards"><img src="https://img.shields.io/packagist/dt/edulazaro/laracards" alt="Total Downloads"></a>
    <a href="https://packagist.org/packages/edulazaro/laracards"><img src="https://img.shields.io/packagist/php-v/edulazaro/laracards" alt="PHP Version"></a>
    <a href="https://github.com/edulazaro/laracards/blob/main/LICENSE.md"><img src="https://img.shields.io/packagist/l/edulazaro/laracards" alt="License"></a>
</p>

Editorial social cards and blog covers for Laravel. SVG templates rendered with `rsvg-convert` or `resvg`, or image templates drawn with GD and no binary at all, text fitted with real font metrics, and backgrounds that can be a flat colour, an Unsplash photo or an image you generated somewhere else.

```bash
composer require edulazaro/laracards
```

You also need one renderer binary on the machine:

```bash
apt install librsvg2-bin        # rsvg-convert, the default
# or grab resvg, a self-contained binary with better font control
```

## Why

Generating an OG card usually ends up one of two ways: a headless browser, which drags Node and a few hundred megabytes into every deploy, or a hand-rolled image script, which is fine until you want a photo behind the text.

Laracards composes the card as an SVG and shells out to a single binary. A background image is just another SVG layer embedded as a data URI, which is what lets one template serve a flat card, a stock photo and an AI-generated image without changing.

## Publish the config and the example template

```bash
php artisan vendor:publish --tag=laracards-config
php artisan vendor:publish --tag=laracards-templates
```

## A card

```php
use EduLazaro\Laracards\Card;

Card::make('why-agents-are-more-than-a-model')
    ->template('post')
    ->data([
        'category_label' => 'DESARROLLO',
        'title' => 'Por qué un agente de IA es mucho más que llamar a un modelo',
        'author_name' => 'Edu Lazaro',
        'date_formatted' => '7 de agosto, 2026',
        'brand_label' => 'ANDORRADEV.COM',
        'logo_uri' => DataUri::fromFile(public_path('img/logo.png')),
    ])
    ->output(public_path('img/blog/why-agents.png'))
    ->generate();
```

`title` is declared as a fit block in the config, so the generator turns it into `{{title_tspans}}` and `{{title_font_size}}` for the template.

## Size and format

Both are per template, with the values at the root of the config as the fallback. One project can serve a 1200x630 open graph card and a square social card from the same command.

```php
'width' => 1200, 'height' => 630, 'format' => 'png', 'quality' => 85,

'templates' => [
    'post'  => ['file' => 'post.svg'],
    'photo' => ['file' => 'photo.svg', 'format' => 'jpg'],
    'square'=> ['file' => 'square.svg', 'width' => 1080, 'height' => 1080],
],
```

`png`, `jpg` and `webp` are supported. PNG keeps a flat card crisp and lossless; behind a photograph, `jpg` is a fraction of the size. The renderers only write PNG, so anything else is converted with GD afterwards, and a JPEG is flattened onto white because it has no alpha.

The extension of an explicit `->output()` path wins over the configured format, because asking for a `.jpg` and getting a PNG named `.jpg` would be worse than any precedence rule. Size and format are part of the fingerprint, so changing either regenerates the cards that use them.

## Backgrounds

Three drivers, one code path. All of them end as a local file embedded through `__BACKGROUND_URI__`.

```php
$card->background(null);                              // template paints its own
$card->background(public_path('img/ai/hero.png'));    // anything already on disk
$card->unsplash('mountain fog');                      // downloaded once, then cached
```

The Unsplash driver caches by query, so re-running the command does not hit the API and the same query always yields the same card. Delete the cached file to ask for a different photo.

## Sources and the command

A `CardSource` maps a content collection to cards. One per kind of content, instead of one artisan command per kind of content.

```php
class BlogPostCards implements CardSource
{
    public function __construct(private BlogService $blog) {}

    public function cards(): iterable
    {
        foreach ($this->blog->all(includeScheduled: true) as $post) {
            yield Card::make($post->slug)
                ->template('post')
                ->data([
                    'title' => $post->title,
                    'category_label' => mb_strtoupper($post->category),
                    'author_name' => $post->author,
                    'date_formatted' => $post->date->translatedFormat('j \d\e F, Y'),
                ])
                ->background($post->cover)
                ->output(public_path("img/blog/{$post->slug}.png"));
        }
    }
}
```

Register it and run:

```php
'sources' => ['post' => App\Cards\BlogPostCards::class],
```

```bash
php artisan cards:generate
php artisan cards:generate --source=post --only=some-slug --force
php artisan cards:generate --dry-run
```

## Placing a block whose height you do not know

A headline can take one line or three, and SVG cannot do arithmetic, so the position has to be computed before the template sees it. Two things come out of every fit rule.

`anchor` decides which line lands on `baseline`. The default, `top`, puts the first line there. With `bottom`, the last line does, which keeps a short headline and a long one sitting on the same rule instead of drifting down the card.

```php
'title' => [
    'font' => 'default', 'x' => 80, 'max_width' => 1040,
    'max_lines' => 3, 'sizes' => [82, 72, 64, 56, 48], 'line_height' => 1.17,
    'anchor' => 'bottom', 'baseline' => 434,
],
```

The template reads the result from `{{title_baseline}}`, and everything that has to travel with the headline goes in a group translated to it:

```xml
<g transform="translate(0 {{title_baseline}})">
  <text x="80" y="-78" font-size="19" fill="#eab308">{{category_label}}</text>
  <text x="80" y="0" font-size="{{title_font_size}}">{{title_tspans}}</text>
</g>
```

Every block also exposes `{key}_bottom`, which is where it actually ends. That is how a subtitle hangs off a headline of unknown height and keeps the same gap in every card:

```xml
<g transform="translate(0 {{title_bottom}})">
  <text x="80" y="52" font-size="{{subtitle_font_size}}">{{subtitle_tspans}}</text>
</g>
```

Alongside those, a fit rule also fills `{key}_tspans`, `{key}_font_size` and `{key}_line_count`, and `{key}_highlights` when it asks for [highlighted lines](#highlighted-lines).

## Highlighted lines

A headline set on bars of colour, one per line and as wide as that line's text, is the marker-pen look of a lot of blog covers. SVG cannot draw it on its own, because it cannot measure its own text, so the fit rule does it: add `highlight` and the template gets `{key}_highlights`, one `<rect>` per line.

```php
'title' => [
    'font' => 'title', 'x' => 600, 'max_width' => 1000, 'max_lines' => 3,
    'sizes' => [80, 70, 60, 52], 'line_height' => 1.45, 'baseline' => 150,
    'align' => 'center',
    'highlight' => ['padding_x' => 12, 'padding_y' => 10],
],
```

```xml
<g fill="{{accent}}">{{title_highlights}}</g>
<text x="600" y="{{title_baseline}}" text-anchor="middle" font-size="{{title_font_size}}" fill="#fff">{{title_tspans}}</text>
```

The boxes go before the text in the template, so the text lands on top. Their height comes from the face's real ascent and descent plus `padding_y`, and their width from the measured line plus `padding_x` on each side. `align` tells them how the text is anchored on `x`, so a template that centres with `text-anchor="middle"` needs `'align' => 'center'` too. `'highlight' => true` takes the default padding, 10 and 6 pixels. A block needs a `baseline`, or a place in a `stack`, for its boxes to be placed.

In an image template the boxes are drawn with GD behind each line, in the colour given as `'highlight' => ['color' => '#2563eb']`.

## Image templates, no SVG and no binary

A template can also be a PNG, JPG or WebP. Laracards sees the extension and draws the text straight onto the image with GD, the same extension it already uses to measure text, so no renderer binary is needed and no other PHP library is pulled in. It is the way to keep an existing design that lives in an image, or to generate cards on a server where `librsvg` cannot be installed.

An image carries no positions, so the fit rules say where each block goes and how it looks. They are the same rules an SVG template uses, plus the two things an SVG would otherwise hold itself: `color` (`#rgb`, `#rrggbb`, `#rrggbbaa`, `rgb()` or `rgba()`, white by default) and `align` (`left`, `center` or `right`, left by default). With `center`, `x` is the centre of each line; with `right`, its right edge.

```php
'og' => [
    'file' => 'og.png',
    'fit' => [
        'title' => [
            'font' => 'bold', 'x' => 600, 'max_width' => 480, 'max_lines' => 3,
            'sizes' => [44], 'line_height' => 1.2,
            'color' => 'rgba(255,255,255,0.9)', 'align' => 'center',
            'baseline' => 300,
        ],
    ],
],
```

Every block needs a place: a `baseline`, as above, or a spot in a `stack`. A stack measures a group of blocks and centres the whole group on `center_y`, each block below the previous one with `gap` between them. A block that comes out empty drops out, so a card without a subtitle keeps its title centred:

```php
'stack' => ['fields' => ['title', 'subtitle'], 'center_y' => 315, 'gap' => 34],
```

`stack` works for SVG templates too: it fills `{key}_baseline` and `{key}_bottom` for the stacked blocks.

The card background, if the card has one, is drawn under the image, so a template with transparent areas works as an overlay on a photo, just as `__BACKGROUND_URI__` does in an SVG. Size, format, the manifest and the command behave exactly as with SVG templates. For image templates the template config is part of the fingerprint, since that is where colours and positions live: changing a colour regenerates the cards drawn with it.

When every configured template is an image, `cards:generate` runs without a renderer binary. An SVG template on a machine without one fails with a clear error.

## Text fitting is measured, not estimated

Wrapping by character count gives every glyph the same budget, so a title made of wide words silently runs off the card. Laracards measures with GD against the same font file, picks the largest size from the candidate list that fits in the given number of lines, and only ellipsizes when even the smallest one does not.

For a 1040px column at 82px:

| Title | Character count | Measured |
|---|---|---|
| `MMMMMMMM MMMMMMMM MMMMMMMM` | 2 lines, 1672px wide, 632px off the card | 3 lines, 818px |
| `Indemnizaciones millonarias por incumplimiento…` | 5 lines, truncated to 3 with an ellipsis | 3 lines at 56px, full title |

## Regeneration is decided by content, not by file existence

Every generated card records a fingerprint of its template, payload and background in a manifest. Change the title, move the publish date, swap the photo, and the card regenerates by itself on the next run. Nothing changes, nothing is rewritten.

This is what removes the "delete the PNG by hand because the date is printed on it" step.

## Fonts

The SVG declares its own `font-family`, so `rsvg-convert` resolves it through fontconfig: a brand face that is not installed on the machine silently falls back to something else, and the card looks different in production than on your laptop.

Two ways out. Install the face in the container, or switch to the resvg renderer and list the files:

```php
'renderer' => 'resvg',
'renderers' => [
    'resvg' => [
        'binary' => 'resvg',
        'font_files' => [public_path('fonts/Lato-Bold.ttf')],
    ],
],
```

A third way avoids touching the image at all: `rsvg-convert` reads fontconfig, and the renderer passes through whatever environment you give it.

```php
'rsvg' => [
    'binary' => 'rsvg-convert',
    'env' => ['FONTCONFIG_FILE' => resource_path('cards/fonts.conf')],
],
```

That file has to list the system font directories too, because it replaces the system configuration rather than adding to it:

```xml
<fontconfig>
  <dir prefix="relative">../../public/fonts</dir>
  <dir>/usr/share/fonts</dir>
  <cachedir prefix="relative">../../storage/app/laracards/fccache</cachedir>
</fontconfig>
```

`prefix="relative"` resolves against the config file, so the same file works on your laptop and inside a container without knowing the mount path.

Either way, keep `laracards.fonts` pointing at the same faces the templates declare, or the measurement drifts from the render.

## Generate locally, commit the output

Cards are static. Generating them on request means a render on the hot path and a binary dependency in your web container. Run the command when content changes and commit the images.

## Testing

Run the package tests with:

```
./vendor/bin/phpunit
```

The tests that exercise the renderer are skipped when no binary is installed, so a machine without `rsvg-convert` still gets a green suite for everything else.

## Contributing

Contributions are welcome! Please fork the repo, add tests, and submit a PR.

## Sponsors

Laracards is supported by the following sponsors. Thank you for keeping it growing:

<p>
  <a href="https://kenodo.com"><img src="art/logo-kenodo.png" width="24" alt="Kenodo"></a>&nbsp;<a href="https://kenodo.com">Kenodo</a>&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://andorradev.com"><img src="art/logo-andorradev.png" width="24" alt="AndorraDev"></a>&nbsp;<a href="https://andorradev.com">AndorraDev</a>
</p>

## Author

Created by [Edu Lazaro](https://edulazaro.com)

## License

Laracards is open-sourced software licensed under the [MIT license](LICENSE.md).
