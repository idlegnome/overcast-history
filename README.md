# Overcast History

Visualize your podcast listening history from [Overcast](https://overcast.fm). No account, no server — everything runs in your browser.

**[Try it at overcast-history.pages.dev](https://overcast-history.pages.dev)**

## How to use

1. Go to [overcast.fm/account](https://overcast.fm/account) and sign in
2. Scroll to **Export** and click **All data (OPML)**
3. Drop the downloaded file onto the page

Your listening history loads instantly. Nothing is uploaded anywhere.

## What you get

- Total episodes, shows, and hours listened
- Top shows by episode count and time
- Searchable, filterable episode list with links back to Overcast
- Filter by year or by show

## Customization

Open `index.html` in a text editor. At the top of the `<style>` block you'll find a short list of variables:

```css
:root {
  --font:       Georgia, "Times New Roman", serif;
  --font-ui:    system-ui, sans-serif;
  --accent:     #cc0000;
  --ink:        #222;
  --muted:      #888;
  --rule:        #eee;
  --bg:         #fff;
  --bg-alt:     #fafafa;
  --bg-hover:   #fdf0f0;
  --base-size:  13px;
}
```

Change any of these to restyle the page — colors, fonts, sizes — without touching anything else.

## Privacy

Your OPML file is parsed entirely in your browser. It is never sent to any server.
