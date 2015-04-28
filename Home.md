# Welcome to the Yjs wiki!

Here, we gather all the information that relates to Yjs.

## Tutorials
We published a simple [tutorial](http://y-js.org/tutorial/) on our website. It should help you to get started with the concepts of Yjs.

## Data Types
You can perform shared editing on arbitrary shared data types. These types are implemented as structures on which Yjs can handle concurrency. Learn in [[this wiki page|Custom Types]] how to implement your own custom types. While Yjs itself only knows the JSON type, there are several custom types for different applications available:

| Name                                                 | Description                                  
| ---------------------------------------------------- | ---------------------------------------------
y-object | Add, update, and remove properties of an object. Circular references are supported. Included in Yjs
[y-list](https://github.com/y-js/y-list) | A shared linked list implementation. Circular references are supported    
[y-selections](https://github.com/y-js/y-selections) | Manages selections on types that use linear structures (e.g. the y-list type). You can select a range of elements and assign meaning to them.
[y-xml](https://github.com/y-js/y-xml) | An implementation of the DOM. You can create a two way binding to Browser DOM objects
[y-text](https://github.com/y-js/y-text) | Collaborate on text. You can create a two way binding to textareas, input elements, or HTML elements (e.g. *h1*, or *p*)
[y-richtext](https://github.com/y-js/y-richtext) | Collaborate on rich text. You can create a two way binding to several editors

## Connectors
A Connector is a interface that defines how your peers connect with each other. Since Yjs supports P2P message propagation, you can use arbitrary communication protocols to implement the Connector interface. Learn in [[this wiki page|Custom Connectors]] how to implement your own connector. We know of the following Connectors:

Name                                     | Description
---------------------------------------- | -------------------------------------------------------
[y-xmpp](https://github.com/y-js/y-xmpp) | Propagate updates in a XMPP multi-user-chat room ([XEP-0045](http://xmpp.org/extensions/xep-0045.html))
[y-webrtc](https://github.com/y-js/y-webrtc) | Propagate updates Browser2Browser via WebRTC
[y-test](https://github.com/y-js/y-test) | A Connector for testing purposes. It is designed to simulate delays that happen in worst case scenarios













