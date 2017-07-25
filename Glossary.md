**Action**: JavaScript functions that only accept or return Elements. Since the input of one action (an Element) is the output of another action (Element) they are easily composed. 

**API specification**: An [OpenAPI](https://www.openapis.org) document containing metadata (verbs, paths, headers, etc) a client needs to make a valid request to the API. For more information, see [[API specification]].

**Application**: A container of components. For more information, see [[Application]].

**Component**: A reusable bundle of Bindings, [Controllers](Controller), [Services](Service), [Repositories](Repository), and [Models](Model).  For more information, see [[Component]].

**Connector**: An interface that abstracts underlying backend systems (ie. database, web service, etc). For more information, see [[Connector]].

**Context**: An encapsulation of request and response objects provides useful values for writing web applications and APIs. For more information, see [[Context]].

**Controller**: The implementation of API endpoints. For more information, see [[Controller]].

**DataSource**: A named configuration for data that exists in an external system. For more information, see [[DataSource]].

**Element:**  The building blocks of a Sequence, such as route, params, and result.  For more information, see [[Sequence#elements]].

**Model**: Defines application data and how it is connected to other data. For more information, see [[Model]].

**Sequence**: A stateless grouping of actions that control how an Application responds to requests.

**Service**: Operations implemented in an external system. For more information, see [[Service]].

**Repository**: A type of [[Service]] representing a collection of data within a DataSource. For more information, see [[Repository]]
