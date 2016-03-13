#The page DTO specification
This article contains the specification of the `page data transfer object`.

###page
* id :uuid
* route :route
* title :string
* navigation : [int, **contents**]
* content : [int, **contents**]
* footer : [int, **contents**]

###content
* layer :int
* title :string
* text :string
* media : [int, **media**]
* links : [int, **link**]
* children : [int, **content**]

###link
* url: string
* text: string

###media
* type :string [img / video / audio / ...]
* source :string
* settings :**settings**

###settings:video
* showControls :bool

###settings:audio
* showControls :bool