# Markdown

## Mermaid Diagrams

You can embed **[Mermaid code blocks](https://mermaid-js.github.io/mermaid/#/)** in any Markdown files in this repository.  
A Mermaid code block is a textual representation of a diagram with labels and arrows.  
Here is an example of a Mermaid code block:  

    ```mermaid
    sequenceDiagram
      Alice->>John: Hello John, how are you?
      John-->>Alice: Great!
      Alice-)John: See you later!
    ```
and the corresponding diagram is:

![generated image](https://mermaid.ink/img/eyJjb2RlIjoic2VxdWVuY2VEaWFncmFtXG4gIEFsaWNlLT4-Sm9objogSGVsbG8gSm9obiwgaG93IGFyZSB5b3U_XG4gIEpvaG4tLT4-QWxpY2U6IEdyZWF0IVxuICBBbGljZS0pSm9objogU2VlIHlvdSBsYXRlciEiLCJtZXJtYWlkIjp7InRoZW1lIjoiZGVmYXVsdCJ9LCJ1cGRhdGVFZGl0b3IiOmZhbHNlfQ)

Pushing code to this repository triggers an automated Github workflow that transforms the textual representation of the diagram into an image.
It uses an action named [compile-mermaid-markdown-action](https://github.com/neenjaw/compile-mermaid-markdown-action) that does the following:
- For each Mardown file containing Mermaid diagrams
    - Build an SVG image (visual representation of the diagram) out of the Mermaid code block (textual representation) 
    - Store the generated image(s) in `doc/img`
    - Update the Markdown file to add a link to generated SVG image next to the corresponding Mermaid code block
    - Commit both the updated Markdown file(s) and generated SVG image(s)

This **does not work** however for Markdown files **in the wiki**.