# Markdown

## Mermaid Diagrams

You can embed **[Mermaid code blocks](https://mermaid-js.github.io/mermaid/#/)** in any Markdown files of this repository.  
A Mermaid code block is a textual representation of a diagram with label and arrows.  
Here is an example:  

    ```mermaid
    sequenceDiagram
      Alice->>John: Hello John, how are you?
      John-->>Alice: Great!
      Alice-)John: See you later!
    ```
the generated image is:
![generated image](https://mermaid.ink/img/eyJjb2RlIjoic2VxdWVuY2VEaWFncmFtXG4gIEFsaWNlLT4-Sm9objogSGVsbG8gSm9obiwgaG93IGFyZSB5b3U_XG4gIEpvaG4tLT4-QWxpY2U6IEdyZWF0IVxuICBBbGljZS0pSm9objogU2VlIHlvdSBsYXRlciEiLCJtZXJtYWlkIjp7InRoZW1lIjoiZGVmYXVsdCJ9LCJ1cGRhdGVFZGl0b3IiOmZhbHNlfQ)
Push code to the repository triggers an automation which does the following:
- For each Mardown file containing Mermaid diagrams
    - transform each Mermaid code block into an SVG image stored in `doc/img`
    - Add the link to generated SVG image (the visual representation of the diagram) 

It does work for Markdown files in this wiki.