This Wiki is devoted to providing details on information that fall outside the scope of public README contents but are still useful for understanding the ecosystem.

### Ecosystem

The Cerberus ecosystem is a set of packages that revolve around two concepts:

1. Internal Utilities
2. External Libraries

#### External Libraries

Our external libraries are dependent upon each other in a strict chain that you can see in our publishing Action workflow. Understanding this dependency chain is important for knowing the impact each package has on the ecosystem as a whole:

<img width="1364" height="419" alt="cerby-ecosystem" src="https://github.com/user-attachments/assets/5ca94592-f548-40a8-8908-b3902dd9a3ae" />

This chart shows us that the starting point is our Figma package and the Panda-Preset is dependent on 3 other packages.

### Helpful Pages:

- [Prompts](https://github.com/omnifed/cerberus/wiki/Prompts): Helpful prompts to run if you use AI in your workflow. All we ask is that you limit vibe-coding to doc pages. Any public API should be driven primarily by human design.
