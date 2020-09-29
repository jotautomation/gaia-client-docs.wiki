# JOT Gaia Platform

## What it is?

Gaia platform is a standardized way to control JOT test machines. You need to learn a couple of [key concepts](#Key-Concepts) and you can control any JOT Gaia based machine. The API is based on HTTP and WebSocket but you don't need to go on that level if you don't like to as there are ready-made clients to make your integration work easier.

## Gaia Machines

We use the Gaia platform in multiple test boxes and test box families. Here are instructions for test box family specific instructions:

- [JOT G5 Final Tester](G5)
- [JOT M Test Box](JOT-M-Test-Box)

## Controlling options

The Gaia machines are controlled through HTTP API with WebSocket to enable a server to client communication. You can create your own client on top of the API or you can use one of the clients we maintain. Whichever option you choose the same [key concepts](#Key-Concepts) apply. I strongly recommend browsing the [HTTP API](HTTP-API#browse-the-api) even, if you use ready-made clients.

See further documentation:
- [HTTP API](HTTP-API)
- [.NET/C# client](https://github.com/jotautomation/gaiadotnetclient)
- [Python client](https://github.com/jotautomation/gaiapythonclient)

# Key Concepts

## States

Each machine using Gaia platform has a state machine to ensure that the devices (actuators, robots, etc.) on the machine are in a correct state. This ensures that all initializations are done before testing is started, but also that DUT is locked and released, slide or hatch closed and opened when DUT is replaced, etc.

As a test sequence integrator, you need to follow the state of the tester to know when the testing can be started. For a handler or feeder robot integration, you need to follow the state of the tester to know when it is safe to place DUT in and when the DUT can be picked from the tester.

## Applications

When the tester is ready for testing, you can start to use its devices to test the DUT. All devices (actuators, robots, robot tools, integrated measurement instruments, electronics, etc.) are controlled through the application interface on the API. See [HTTP API](HTTP-API#browse-the-api) to see how you can browse through the applications.

An application has the following features:
* Properties - Information of the application and its current state
* State - For Digital IO application True/False, for stateful application current state, for robot application running state of the robot
* Main State - Internal state of the application. Defines if the application is available, not present, or in error.
* Actions - List of actions that the application can perform and the definition of how the action is performed

## Self-describing API i.e. HATEOAS

If you look at the clients we have made you can see, that client actually doesn't know how to control the applications. Instead, the API defines it. This is convenient since you don't need to update the client when a new application type is introduced on the tester. Also, this keeps client-side implementation very thin so that it's easy to maintain.

## Configuration

But how tester knows which applications it has? All applications are defined on yaml configuration files. The configuration is prepared and delivered by JOT with the tester. PSP (Product Specific Part, i.e. the part that changes when DUT type changes) contains its own configuration. This way you need zero configuration steps when PSP is changed or new tester is taken into use.
