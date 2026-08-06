The goal of this page is to document the design of how Cerberus approaches presets - specifically around base vs. themes. 

**Allowed options**: 

- conditions
- globalCss
- globalFontface
- patterns
- staticCss
- theme
- themes
- utilities

### Problem

Cerberus themes are built around the concept of [Semantic Tokens](https://panda-css.com/docs/theming/tokens#semantic-tokens) which are a sister-definition of the Primitive tokens. Semantic token values are Primitive tokens, whereas Primitive token values are static CSS values.

```text
Semantic Tokens → Primitive Tokens / Primitive Tokens → #000000
```

Thus, themes fundamentally rewire `semanticTokens` to instead point to a new primitive value related to that theme.

The good news is that Presets allow `themes` to be defined which allow a `semanticToken` child property. Ultimately, this means the user must statically pre-generate the theme in order for it to utilize dynamic colors via the `colorPalette` via the `staticCss` property.

#### What do theme presets own?

...TBD

