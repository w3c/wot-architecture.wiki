This page serves for faster iterations and discussions of our terminology.

## TD
#### See Thing Description

## Thing Description (TD)
#### Structured data describing a physical device or software service (WoT Thing) that includes metadata, links to domain-specific vocabulary, a list of offered interactions, the supported protocol bindings for each interaction, and links to related Things.

## Interaction Model
#### A formal model to semantically and syntactically describe network application interfaces. The Thing Description is built around this model.

## Interaction
#### A functionality exposed over the network that is described by the TD Interaction Model.

## Interaction Pattern
#### A default solution to describe common interactions: Property, Action, Event.

## Property
#### An Interaction to read a specific value of a Thing and optionally to write it.

## Action
#### An Interaction to invoke procedure on a Thing, potentially a long running physical process (e.g., lowering of window blinds).

## Event
#### An Interaction to subscribe to data pushed by a WoT Server. These can be stand-alone events such as an alarm, change-of-value notifications, or time series of data.

## JSON-LD
#### A JSON document that is augmented with support for Linked Data by providing an `@context` property with a defining URI [JSON-LD](https://www.w3.org/TR/json-ld/).

## RDF
#### The Resource Description Framework (RDF) of the Semantic Web [rdf11-concepts](https://www.w3.org/TR/rdf11-concepts/)

## Thing
#### An entity (either a physical device or a software service) whose metadata and interfaces are described by a WoT Thing Description.

## Servient
#### An entity that can act either as a WoT Client or as a WoT Server (or both), eg that can both expose and consume Thing Descriptions. Since a WoT Servient is also a WoT Server, it is also a WoT Thing.

## WoT Server
#### An entity that exposes a network interface consistent with a WoT Thing Description. A WoT Server is a type of WoT Thing.

## WoT Client
#### An entity that can connect with ("consume") a network interface described by a WoT Thing Description.

## Binding Templates
T.B.D.

> Test

> > more

## Protocol Binding
#### A mapping from operations on the WoT resource model to specific operations of a protocol (see 3.1.2 Protocol Bindings)

## Scripting API
#### The application-facing programming interface provided by a Servient; comparable to the Web browser APIs.

## Execution Environment
#### A sandbox that isolates scripts running on the same Servient.

## Client API
#### Programming interface that allows scripts to access remote Things over the network, local Things in a different execution environment, or directly attached hardware (which as abstracted as Things).

## Server API
#### Programming interface that allows scripts to expose local functionality as Things to WoT Clients.

## Exposed Thing
#### A software object instance created through the Server API that is implemented locally and can be accessed over the network by remote WoT Clients.

## Consumed Thing
#### A software object instance created through the Client API that represents a remote Thing that is used by the local application.

## Discovery API
#### Programming interface that allows scripts to discover other Things (local, nearby, or remote).

## Manual Discovery
#### A discovery method where the URI of the used consumed Thing Descriptions is provided manually (e.g., through user configuration or hard-coding in a script).

## Local Discovery
#### A discovery method which can discover Things in local networks (e.g. SSDP, mDNS/DNS-SD, ...).

> Matthias: I think we need to distinguish between "local" (i.e., local hardware, same Servient) and "network" (i.e., what is described here)

## Nearby Discovery
#### A discovery method where the physical location is considered (e.g., BLE, Audio Watermarking, ...).

## Remote Discovery
#### A discovery method which supports lookup of remote Things also beyond network boundaries, for instance by using a directory service. The endpoint of the directory must be supported.

## TD Repository
#### A directory service for TDs that provides a Web interface to register TDs (see [draft-ietf-core-resource-directory](https://tools.ietf.org/html/draft-ietf-core-resource-directory)) and look them up (e.g., using SPARQL queries).

## CoAP
#### Acronym for Constrained Application Protocol [RFC7252]

## JWT
#### JSON Web Token [RFC7519]

## CWT
#### CBOR Web Token [draft-ietf-ace-cbor-web-token](https://tools.ietf.org/html/draft-ietf-ace-cbor-web-token)


