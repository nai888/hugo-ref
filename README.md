# Hugo Ref
A Hugo "theme" containing shortcodes for numbered figures and tables. It functions very similarly to [Hugo Gloss](https://github.com/nai888/hugo-gloss), and can be used either jointly or independently.

## Setup

### Installation

Within your Hugo site's Git repo, run:

```bash
git submodule add https://github.com/nai888/hugo-ref.git themes/hugo-ref
```

Then, in your `hugo.toml` file, add the theme. Note that Hugo Ref is *not* a full theme, merely a few shortcodes, so you'll want to pair it with another theme.

```toml
theme = ['hugo-ref', ...]
```

To later update the theme submodule:

```bash
git submodule update --remote themes/hugo-ref
```

### Styling

Hugo Ref comes without any styling, because each theme handles importing of custom CSS in a different way. Wherever you are able to add custom stylings, add the following:

```css
article { /* or whatever your glosses are contained within */
  counter-reset: ref, tab;
}

figure.fig,
figure.tab {
  margin: 1.5rem 0;
  text-align: center;
}

figure.fig {
  counter-increment: fig;
}

figure.tab {
  counter-increment: tab;
}

figure.fig figcaption,
figure.tab figcaption,
figure.tab caption {
  caption-side: bottom;
  font-size: 0.9rem;
}

figure.fig figcaption::before {
  content: "Figure " counter(fig) ". ";
  font-weight: bold;
}

figure.tab figcaption::before {
  content: "Table " counter(tab) ". ";
  font-weight: bold;
}

figure.tab table {
  margin-left: auto;
  margin-right: auto;
}
```

## Usage

### Images

To embed an image as a figure, use the `fig` shortcode while specifying a `src`. For example:

```go
{{< fig src="/image.png" alt="An image" caption="An illustrative image." name="image" />}}
```

When the Hugo site is generated, it will turn the above code into the following HTML:

```html
<figure class="fig" id="fig-image">
  <img src="/image.png" alt="An image">
  <figcaption>An illustrative image.</figcaption>
</figure>
```

`caption` is optional; if excluded, the `<figcaption>` will still be added since the autonumbering is linked to it, but it will not have any content.

### Other Figures

Figures can be used for more than just images. Excluding the `src` will render the content rather than embedding an image. Further, using `{{% fig %}}` instead of `{{< fig >}}` will render the content as markdown, so any markdown formatting or content will display correctly.

```go
{{% fig name="test" caption="Further testing." %}}
  This is *another* example.
{{% /fig %}}
```

When the Hugo site is generated, it will turn the above code into the following HTML:

```html
<figure class="fig" id="fig-test">
  <figcaption>Further testing.</figcaption>
  <p>This is <em>another</em> example.</p>
</figure>
```

`caption` is optional; if excluded, the `<figcaption>` will still be added since the autonumbering is linked to it, but it will not have any content.

### Tables

Use the `tab` shortcode in the same way for tables. For example:

```go
{{< tab name="testtable" caption="A test table." >}}
  |   | A  | B  |
  |---|----|----|
  | 1 | 1A | 1B |
  | 2 | 2A | 2B |
{{< /tab >}}
```

When the Hugo site is generated, it will turn the above code into the following HTML:

```html
<figure class="tab" id="tab-testtable">
  <figcaption>A test table.</figcaption>
  <table>
    <thead>
      <tr>
        <th></th>
        <th>A</th>
        <th>B</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>1</td>
        <td>1A</td>
        <td>1B</td>
      </tr>
      <tr>
        <td>2</td>
        <td>2A</td>
        <td>2B</td>
      </tr>
    </tbody>
  </table>
</figure>
```

`caption` is optional; if excluded, the `<figcaption>` will still be added since the autonumbering is linked to it, but it will not have any content.

### References

The CSS will add autonumbering to each figure and table. They are then available to reference via hyperlink from anywhere else on the page using the `ref` shortcode, which will correctly insert the correct figure or table number even if placed prior to the referenced figure/table. **Note:** `name` on the `fig` and `tab` shortcodes is optional, but must be present and unique in order to reference it.
