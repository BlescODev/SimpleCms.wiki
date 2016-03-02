#The page DTO specification
This article contains the specification of the `page data transfer object`.

###page
* id :uuid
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
* links :strings
* children :**contents**

###media
* type :string [img / video / audio / ...]
* source :string
* setting :**setting**

###settings:video
* showControls :bool

:settings:audio
    -showControls :bool