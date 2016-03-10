#The page DTO specification
This article contains the specification of the `page data transfer object`.

###page
* id :uuid
* route :route
* title :string
* navigation :**contents**
* content :**contents**
* footer :**contents**

###content
* position :int
* layer :int
* title :string
* text :string
* media :**media**
* links :**link**
* children :**content**

###link
* position: int
* url: string
* text: string

###media
* position: int
* type :string [img / video / audio / ...]
* source :string
* settings :**settings**

###settings:video
* showControls :bool

###settings:audio
* showControls :bool