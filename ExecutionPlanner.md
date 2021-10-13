## Execution planner

The Execution Planner Service (EPS) interface aims to provide a simple way to discover and access computing services.

The design of the EPS interface is based around two key classes of objects, computing `Tasks` and computing `Services`.

The primary question the EPS interface is designed to answer is _"where can I run this Task ?"_ More specifically, _"which computing Services are able (and willing) to run this Task?"_

The simplest solution would be for a central agency to maintain enough metadata about all the available computing `Services` to be able to answer that question using a simple database query.

    SELECT ident FROM services WHERE capabilities CONTAINS 'task-type'

This works for a small set of fixed task types a simple set of criteria for accepting a task.
The simplest case is just to match the type of task with the type of service, using a simple string match.

    SELECT ident FROM services WHERE service-type = 'binder'

However as the range and complexity of task types begins to grow this centralised solution becomes harder to maintain.

In order to decide whether a Service is able to execute a given Task, the central database needs to match the details of the Task with the details of each Service instance.

Different types of Tasks will have different metadata to describe them and different Service instances will have different criteria for accepting or rejecting Tasks.

Each time a new type of Service or Task becomes available, even if it is just a version increment of an existing type, the software for evaluating an execution request will need to be updated.
As the complexity evolves, we could develop a plug-in architecture, making it easier to add new code to evaluate the acceptance criteria for each new type of Task or Service.

As the system evolves, we can see the criteria or rules for accepting a Task growing in complexity over time.

















