# Schema Item

<!-- DOCGEN START -->
<nav class='doctop'>
<a class='up' href='Learn-Config-Schema' title='Learn Config Schema'></a>
<a class='prev' href='Learn-Config-Schema-Basics' title='Learn Config Schema Basics'></a>
<a class='next' href='Learn-Config-Schema-Folder' title='Learn Config Schema Folder'></a>
</nav>
<!-- DOCGEN END -->

Toelichting

# Configuration

```yaml
components:
  schemas:
    Item:
      security:
        read:
        - aim_auth:
          - website.read
          - admin.read
        write:
        - aim_auth:
          - website.readwrite
          - admin.readwrite
      header:
      - - Prefix
        - Tag
        - Title
      - - Description
      - - BodyHTML
      properties:
        State:
          legend: Item
          title: State
          format: radio
          filter: 1
          options:
            run:
              title: Stopping
              color: green
            stopped:
              title: Clearing
              color: red
        CreatedDateTime:
          type: datetime
          format: hidden
        LastModifiedDateTime:
          type: datetime
          format: hidden
        LastVisitDateTime:
          type: datetime
          format: hidden
        StartDateTime:
          type: datetime
          format: hidden
        EndDateTime:
          type: datetime
          format: hidden
        FinishDateTime:
          type: datetime
          format: hidden
        Master:
          filter: true
          title: Onderdeel van
          schema: '*'
        Src:
          filter: true
          title: Kopie van
          schema: '*'
        Class:
          filter: true
          title: Class
          schema: '*'
        Children:
          format: hidden
          type: array
        Message:
          format: hidden
          type: array
        File:
          format: files
        Prefix:
          filter: true
        Tag:
          type: text
        Title:
          type: text
        Name:
          type: text
        Tagname:
          format: hidden
          type: array
        ID:
          readOnly: true
```
