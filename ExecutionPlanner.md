## Introduction

The Execution Planner Service (EPS) interface aims to provide a simple way to discover and access computing services.

The design of the EPS interface is based around two key classes of objects, computing `Tasks` and computing `Services`.

The primary question the EPS interface is designed to answer is _"where can I run this Task ?"_ More specifically, _"which computing Services are able (and willing) to run this Task?"_

The simplest solution would be for a central agency to maintain enough metadata about all the available computing `Services` to be able to answer that question using a simple database query.

The simplest case is just to match the type of task with the type of service, using a simple string match.

    SELECT * FROM services WHERE servicetype = 'binder'

This works for a small set of fixed task types a simple set of criteria for accepting a task.
However as the range and complexity of task types begins to grow this centralised solution becomes harder to maintain.

Different types of Tasks will have different metadata to describe them and different Service instances will have different criteria for accepting or rejecting Tasks.

Each time a new type of Service or Task becomes available, even if it is just a version increment of an existing type, the software for evaluating an execution request will need to be updated.

As the system evolves, we can see the criteria or rules for accepting a Task growing in complexity over time.

If we imagine a system capable of deploying and executing a complex chain of interconnected software components, the criteria for accepting a Task like this will also also grow in complexity.

The design of the EPS aims to address this complexity using the Separation of Concerns pattern to delegate as much as possible to the Service instances

## /accepts interface

The the EPS interface defines a simple stateless HTTP interface for checking if a Service will accept a Task. Delegating all of the complexity of handling the type specific criteria to the Services themselves.

The specification for the interface is based on a simple HTTP endpoint that supports either GET or POST requests.

Replicating the simplest use case outlined above, where the name of the Task type matches the type that the Service implements, the client can call the EPS interface with one parameter, the task type.

    HTTP GET /accepts?tasktype=binder

If the service does not accept `binder` Tasks, then it replies with a simple JSON response containing a `reponsecode` of `NO`.

    {
    "reponsecode": "NO"
    }

If the service does accept `binder` Tasks then it replies with a simple JSON response containing a `reponsecode` of `YES` along with details of how to execute the Task.

    {
    "reponsecode": "YES",
    "servicetype": "binder",
    "serviceinfo": {
        "endpoint": "http://binder.example.org/"
        }
    }

That the contents of the `serviceinfo` element are not defined by the EPS interface.
The `serviceinfo` element is an optional block that may contain Service specific details. The content of the `serviceinfo` element depends entirely on the definition of the Task type.

In this example, we are assuming that to execute a `binder` Task the client would need to know the endpoint of the Binder service.
The details of what kind of service is located at that endpoint and how to use it are all part of the specification of the `binder` Task type.

This is the possibly the simplest version of the EPS interface, but there is already scope for improving it.

In this example the term `binder` refers to the Binder service provided by the [https://mybinder.org/](https://mybinder.org/) organization.



 






