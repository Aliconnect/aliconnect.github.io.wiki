# Schema Webpage

```yaml
components:
  schemas:
    Webpage:
      allOf:
      - Item
      header:
      - - Title
      - - Description
      - - BodyHTML
      properties:
        State:
          legend: State
          format: radio
          title: Status
          options:
            draft:
              title: In ontwikkeling
              color: orange
            concept:
              title: Concept
              color: yellow
            published:
              title: Zichtbaar
              color: green
        News:
          title: Nieuws
          format: checkbox
        IsSelected:
          title: Selected
          format: checkbox
        Title:
          legend: Content
          title: Title
          type: string
          format: text
        Description:
          format: textarea
          title: Inleiding
        BodyHTML:
          format: div
          title: Hoofdtekst
        Keywords:
          title: Zoekwoorden
        Chapter:
          format: hidden
          type: array
          schema: Chapter
        Webpage:
          format: hidden
          type: array
          schema: Webpage
```
