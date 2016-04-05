# DOM

WDOM is based on DOM level 4 and HTML living standard.

## Events

Note: Event propagation control has not been implemented yet.

Based on [DOM Standard](https://dom.spec.whatwg.org/)

- [x] Interface Event
    - [x] readonly attribute type
    - [x] readonly attribute target
    - [x] readonly attribute currentTarget
    - [ ] readonly attribute eventPhase
    - [ ] method stopPropagation
    - [ ] method stopImmediatePropagation
    - [ ] readonly attribute bubles
    - [ ] readonly attribute cancelable
    - [ ] method preventDeatult
    - [ ] readonly attribute defaultPrevented
    - [ ] readonly attribute isTrusted
    - [ ] readonly attribute timeStamp
    - [ ] method initEvent
- [ ] Interface CustomEvent
    - inherits Event
    - [ ] readonly attribute detail
    - [ ] method initCustomEvent
- [x] Interface EventTarget
    - [x] method addEventTarget
    - [x] method removeEventTarget
    - [x] method dispatchEvent
    - [x] Interface EventListener
        - [ ] method handleEvent

## Nodes

Note: Queries using CSS selectors have not been implemented yet.

Note: MutationObserver is not implemented yet. Please use `MutationEvent`s instead.

Note: NameSpace will not be supported in plan

Based on [DOM Standard](https://dom.spec.whatwg.org/), including extensions defined in [DOM Parsing and Serialization](https://w3c.github.io/DOM-Parsing/) and [HTML Standard](https://html.spec.whatwg.org/multipage/)

- Node tree
- [ ] Mixin NonElementParentNode
- [ ] Mixin DocumentOrShadowRoot
- [x] Mixin ParentNode
    - [x] readonly attribute children
    - [x] readonly attribute firstElementChild
    - [x] readonly attribute lastElementChild
    - [ ] readonly attribute childElementCount
    - [x] method prepend
    - [x] method append
    - [ ] method query
    - [ ] method queryAll
    - [ ] method querySelector
    - [ ] method querySelectorAll
- [x] Mixin NonDocumentTypeChildNode
    - [x] readonly attribute previousElementSibling
    - [x] readonly attribute nextElementSibling
- [x] Mixin ChildNode
    - [x] method before
    - [x] method after
    - [x] method replaceWith
    - [x] method remove
- [ ] Mixin: Slotable
- [ ] Collections: Elements
- [x] Old-style collections
    - [x] Interface NodeList
        - [x] method item
        - [x] readonly attribute leghth
        - [x] iterable (`__iter__`)
        - [x] `[index]` (`__getitem__`)
        - [x] `in` operation (`__contains__`)
    - [x] Interface HTMLCollection
        - [x] method item
        - [x] readonly attribute leghth
        - [x] `[index]` (`__getitem__`)
        - [x] method namedItem
        - [x] `[name]` (`__getitem__`)
        - [x] iterable (`__iter__`) [not standard]
        - [x] `in` operation (`__contains__`) [not standard?]
- Mutation observers
- [ ] Interface MutationObserver
- [ ] Interface MutationRecord

- [x] Interface Node
    - [x] readonly attribute nodeType
    - [x] readonly attribute nodeName
    - [ ] readonly attribute baseURI
    - [x] readonly attribute ownerDocument
    - [ ] readonly attribute rootNode
    - [x] readonly attribute parentNode
    - [ ] readonly attribute parentElement
    - [x] method hasChildNodes
    - [x] readonly attribute childNodes
    - [x] readonly attribute firstChild
    - [x] readonly attribute lastChild
    - [x] readonly attribute previousSibling
    - [x] readonly attribute nextSibling
    - [ ] attribute nodeValue
    - [x] attribute textContent
    - [ ] method normalize
    - [x] method cloneNode
    - [ ] method isEqualNode
    - [ ] method isSameNode
    - [ ] method compareDocumentPosition
    - [ ] method contains
    - [ ] method lookupPrefix
    - [ ] method lookupNamespaceURI
    - [ ] method isDefaultNamespace
    - [x] method insertBefore
    - [x] method appendChild
    - [x] method replaceChild
    - [x] method removeChild
    - [x] method index [not standard]
    - [x] method empty [not standard]
- [x] Interface Document
    - [ ] readonly attribute URL
    - [ ] readonly attribute documentURI
    - [ ] readonly attribute origin
    - [ ] readonly attribute compatMode
    - [x] readonly attribute characterSet
    - [x] readonly attribute charset
    - [ ] readonly attribute inputEncoding
    - [ ] readonly attribute contentType
    - [x] readonly attribute doctype
    - [ ] method getElementsByTagName
    - [ ] method getElementsByTagNameNS
    - [ ] method getElementsByClassName
    - [x] method createElement
    - [ ] method createElementNS
    - [x] method createDocumentFragment
    - [x] method createTextNode
    - [x] method createComment
    - [ ] method createProcessingInstruction
    - [ ] method importNode
    - [x] method createAttribute
    - [ ] method createAttributeNS
    - [x] method createEvent
    - [ ] method createRange
    - [ ] method createNodeIterator
    - [ ] method createTreeWalker
    - [ ] Interface DOMImplementation
    - HTML extention
        - [ ] readonly attribute location
        - [ ] attribute domain
        - [ ] readonly attribute domain
        - [ ] attribute cookie
        - [ ] readonly attribute lastModified
        - [ ] readonly attribute readyState
        - [x] attribute title
        - [ ] attribute dir
        - [x] attribute body
        - [x] readonly attribute head
        - [ ] readonly attribute images
        - [ ] readonly attribute embeds
        - [ ] readonly attribute links
        - [ ] readonly attribute forms
        - [ ] readonly attribute scripts
        - [ ] method getElementsByName
        - [ ] readonly attribute currentScript
        - [ ] method close
        - [ ] method write
        - [ ] method writeln
        - [x] readonly attribute defaultView
        - [ ] readonly attribute activeElement
        - [ ] method hasFocus
        - [ ] attribute designMode
        - [ ] method execCommand
        - [ ] method queryCommandEnabled
        - [ ] method queryCommandIndeterm
        - [ ] method queryCommandState
        - [ ] method queryCommandValue
- [x] Interface DocumentType
- [x] Interface DocumentFragment
    - inherit Node
- [ ] Interface ShadowRoot
- [x] Interface Element
    - inherit Node
    - [ ] readonly attribute namespaceURI
    - [ ] readonly attribute prefix
    - [x] readonly attribute localName
    - [x] readonly attribute tagName
    - [x] attribute id
    - [ ] attribute className
    - [x] readonly attribute classList
    - [ ] attribute slot
    - [x] readonly attribute attributes
    - [ ] method getAttributeNames
    - [x] method getAttribute
    - [ ] method getAttributeNS
    - [x] method setAttribute
    - [ ] method setAttributeNS
    - [x] method removeAttribute
    - [ ] method removeAttributeNS
    - [x] method hasAttribute
    - [ ] method hasAttributeNS
    - [x] method getAttributeNode
    - [ ] method getAttributeNodeNS
    - [x] method setAttributeNode
    - [ ] method setAttributeNodeNS
    - [x] method removeAttributeNode

    - [x] Interface NamedNodeMap
        - [x] readonly attribute length
        - [x] method item
        - [x] method getNamedItem
        - [ ] method getNamedItemNS
        - [x] method setNamedItem
        - [ ] method setNamedItemNS
        - [x] method removeNamedItem
        - [ ] method removeNamedItemNS
        - [x] iterate (`__iter__`)
        - [x] `[index]`
        - [x] `[name]`
        - [x] `in` operation
    - [x] Interface Attr
        - [x] readonly attribute length
        - [ ] readonly attribute prefix
        - [ ] readonly attribute localName
        - [x] readonly attribute name
        - [ ] readonly attribute nodeName
        - [x] readonly attribute value
        - [ ] readonly attribute nodeValue
        - [ ] readonly attribute textContent
        - [ ] readonly attribute ownerElement

    - HTML extention
        - [ ] attribute title
        - [ ] attribute lang
        - [ ] attribute translate
        - [ ] attribute dir
        - [ ] readonly attribute dataset
        - [x] attribute hidden
        - [x] method click
        - [ ] attribute tagIndex
        - [ ] method focus
        - [ ] method blur
        - [ ] attribute accessKey
        - [ ] readonly attribute accessKeyLabel
        - [x] attribute draggable
        - [ ] attribute dropzone
        - [ ] attribute contextMenu
        - [ ] attribute spellcheck
        - [ ] method forceSleppCheck

        - [ ] interface HTMLInputElement

    - DOM Parsing extention
        - [x] attribute innerHTML
        - [ ] attribute outerHTML
        - [x] method insertAdjacentHTML
- [x] Interface CharacterData
    - inherit Node ChildNode
    - [x] attribute data
    - [x] readonly attribute length
    - [ ] method substringData
    - [x] method appendData
    - [x] method insertData
    - [x] method deleteData
    - [x] method replaceData
- [x] Interface Text
    - inherit CharacterData
    - [ ] method splitText
    - [ ] readonly attribute wholeText
- [x] Interface RawHTML [not standard]
    - inherit CharacterData
- [ ] Interface ProcessingInstruction
- [x] Interface Comment
    - inherit CharacterData

## Ranges

- [ ] Interface Range

## Traversal

- [ ] Interface NodeIterator
- [ ] Interface TreeWalker
- [ ] Interface NodeFilter

## Sets

- [x] Interface DOMTokenList
    - [x] readonly attribute length
    - [x] method item
    - [x] method contains
    - [x] method add
    - [x] method remove
    - [x] method toggle
    - [ ] method replace
    - [ ] method supports
    - [x] method toString
    - [x] `for ... in ...` operation (`__iter__`)


# CSS

https://drafts.csswg.org/cssom/

- [ ] interface StyleSheet
- [ ] interface CSSStyleSheet
- [ ] interface StyleSheetList
- [ ] interface LinkStyle
- [x] interface CSSRuleList
- [ ] interface CSSRule
- [x] interface CSSStyleRule
- [ ] interface CSSImportRule
- [ ] interface CSSGroupingRule
- [ ] interface CSSMediaRule
- [ ] interface CSSMarginRule
- [ ] interface CSSNamespaceRule
- [x] interface CSSStyleDeclaration
- [ ] interface ElementSCCInlineStyle

# WebComponents

- Templates [in plan]
- HTML Imports [will not support]
- Custom Elements [in plan]
- Shadow DOM [will not support]
