---
id: 79fddf45-2ac3-4b1e-a0d0-232891567ca6
blueprint: nested
title: Nested
summary: 'Pins in a Bard nested in a Replicator set, a Grid row and a Bard set, for checking pin labels and field paths when the parent rows move.'
template: tests/nested
replicator:
  -
    id: replicator-a
    type: text
    enabled: true
    body:
      -
        type: paragraph
        content:
          -
            type: text
            text: 'Replicator A icon '
          -
            type: btsPin
            attrs:
              id: 9106108c-0043-4453-89ea-05326fd6d542
              values:
                type: icon
                src: icon.svg
          -
            type: text
            text: ' and footnote'
          -
            type: btsPin
            attrs:
              id: db78a65e-492c-4b2e-9974-8b1d45de73a1
              values:
                type: footnote
                text: 'Replicator A footnote.'
          -
            type: text
            text: .
  -
    id: replicator-b
    type: text
    enabled: true
    body:
      -
        type: paragraph
        content:
          -
            type: text
            text: 'Replicator B icon '
          -
            type: btsPin
            attrs:
              id: 9761361b-d351-4334-b169-e995e6a38a0a
              values:
                type: icon
                src: demo-sun.svg
          -
            type: text
            text: ' and footnote'
          -
            type: btsPin
            attrs:
              id: f01037a2-6cad-43b5-9d82-2b64e5d59a59
              values:
                type: footnote
                text: 'Replicator B footnote.'
          -
            type: text
            text: .
grid:
  -
    id: grid-a
    body:
      -
        type: paragraph
        content:
          -
            type: text
            text: 'Grid A icon '
          -
            type: btsPin
            attrs:
              id: 5dfe4b57-4a37-404e-acd7-997e3d240be1
              values:
                type: icon
                src: icon.svg
          -
            type: text
            text: ' and footnote'
          -
            type: btsPin
            attrs:
              id: 45c1d5c3-1350-4fec-9f9e-0282a08bebb7
              values:
                type: footnote
                text: 'Grid A footnote.'
          -
            type: text
            text: .
  -
    id: grid-b
    body:
      -
        type: paragraph
        content:
          -
            type: text
            text: 'Grid B icon '
          -
            type: btsPin
            attrs:
              id: 9a414a6c-13d9-48a4-b230-b1e59f62b231
              values:
                type: icon
                src: demo-sun.svg
          -
            type: text
            text: ' and footnote'
          -
            type: btsPin
            attrs:
              id: 26c1dcdb-d193-4aac-ab66-8e4bd49b0418
              values:
                type: footnote
                text: 'Grid B footnote.'
          -
            type: text
            text: .
content:
  -
    type: set
    attrs:
      id: bard-a
      values:
        type: text
        body:
          -
            type: paragraph
            content:
              -
                type: text
                text: 'Bard set A icon '
              -
                type: btsPin
                attrs:
                  id: aea33677-f78b-450f-a8f2-654a6123564e
                  values:
                    type: icon
                    src: icon.svg
              -
                type: text
                text: ' and footnote'
              -
                type: btsPin
                attrs:
                  id: 27be633d-5e97-4daf-9f4b-ee2cfc4a6953
                  values:
                    type: footnote
                    text: 'Bard set A footnote.'
              -
                type: text
                text: .
  -
    type: set
    attrs:
      id: bard-b
      values:
        type: text
        body:
          -
            type: paragraph
            content:
              -
                type: text
                text: 'Bard set B icon '
              -
                type: btsPin
                attrs:
                  id: 122b7e9c-2e34-4c33-8824-b07bdd4700f4
                  values:
                    type: icon
                    src: demo-sun.svg
              -
                type: text
                text: ' and footnote'
              -
                type: btsPin
                attrs:
                  id: e3f1cf5e-d13f-48bb-a18c-92b3a189b3e4
                  values:
                    type: footnote
                    text: 'Bard set B footnote.'
              -
                type: text
                text: .
---
