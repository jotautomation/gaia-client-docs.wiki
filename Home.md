# JOT Gaia platform

## What it is?

It is a control platform designed to make things easier for us and for you, our dear client. You need to learn a couple of [key concepts](Key-Concepts) and you can control any JOT Gaia based machine. The API is based on HTTP and WebSocket but you don't need to go on that level if you don't like to as there are ready-made clients to make your integration work easier.

## Gaia Machines

We use the Gaia platform in multiple test boxes and test box families. Here are instructions for test box family specific instructions:

- [JOT G5 Final Tester](G5)
- [JOT M Test Box](M-box)

## Controlling options

The Gaia machines are controlled through HTTP API with WebSocket to enable a server to client communication. You can create your own client on top of the API or you can use one of the clients we maintain. Whichever option you choose the same [key concepts](Key-Concepts) apply. I strongly recommend browsing the [HTTP API](HTTP-API#browse-the-api) even, if you use ready-made clients.

See further documentation:
- [HTTP API](HTTP-API)
- [.NET/C# client](https://github.com/jotautomation/gaiadotnetclient)
- [Python client](https://github.com/jotautomation/gaiapythonclient)
