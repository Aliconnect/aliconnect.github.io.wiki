# Schema Item

<!-- DOCGEN START --><nav class='doctop'><a href='Learn-Config-Schema-Basics' class='prev'><span>←</span> <small>Learn Config Schema Basics</small></a><span> | </span><a href='Learn-Config-Schema-Folder' class='next'><small>Learn Config Schema Folder</small> <span>→</span></a></nav><!-- DOCGEN END -->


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


<!-- DOCGEN START --><nav class='doctop'><a href='Learn-Config-Schema-Basics' class='prev'><span>←</span> <small>Learn Config Schema Basics</small></a><span> | </span><a href='Learn-Config-Schema-Folder' class='next'><small>Learn Config Schema Folder</small> <span>→</span></a></nav><!-- DOCGEN END -->

