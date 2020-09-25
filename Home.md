# JOT Gaia platform

## What it is?

It is a control platform designed to make things easier for us and for you, our dear client. You need to learn a couple of [key concepts](Key-Concepts) and you can control any JOT Gaia based machine. The API is based on HTTP and WebSocket but you don't need to go on that level if you don't like to as there are ready-made clients to make your integration work easier.

## Gaia Machines

We use the Gaia platform in multiple test boxes and test box families. Here are instructions for test box family specific instructions:

- [G5](G5)
- [M Box](M-box)

## Controlling options

The Gaia machines are controlled through HTTP API with WebSocket to enable a server to client communication. You can create your own client on top of the API or you can use one of the clients we maintain. Whichever option you choose the same [[key concepts]] apply. I strongly recommend browsing the [HTTP API](HTTP-API#browse-the-api) even, if you use ready-made clients.

See further documentation:
- [HTTP API](HTTP-API)
- [.NET/C# client](https://github.com/jotautomation/gaiadotnetclient)
- [Python client](https://github.com/jotautomation/gaiapythonclient)

### Browse the API

Use any web browser to browse through the API. Responses are in a JSON format so if your browser doesn't pretty print JSON automatically, you may want to install an extension that will do it for you. And yes everything you can do with the API is readable from the API itself.

Gaia API follows [Siren](https://github.com/kevinswiber/siren) with some additions.

API is found from address [URL]/api, where the URL is the URL to your Gaia machine or virtual Gaia instance.


## Applications

Every piece of hardware you want to control is an application. To list applications make GET request to URL/api/applications. You will get a list of entities i.e. applications. To get more information about the application make GET request to "href". Now you will get all information about the application. To control the application see a list of actions on response.

When you need to change the state of an entity (remember action is an entity), run robot movement, or execute any other action, you need to find the action field of the entity. Every action has the same structure.

Action defines always:
 - name (name is unique in the context of the gaia machine)
 - href (URL of the action)
 - fields (see bellow)
 - type (content type, almost always application/json)
 - method (POST or GET)
 - title (Description of what the action does)

 If there is a limited amount of options on fields they all are listed.

Here I will list some application types. This is not a comprehensive list of applications. The API itself will guide you to control any type of application and if you need assistance we are happy to help you.

### Stateful applications

A stateful application is a type of application that defines a limited number of states. In most cases, there are two states: work/home, open/close, etc.

### CNC robot

CNC robot application is a type of application that is able to execute robot movements defined as G-code.




#### Stateful application action example

Here is an example of a stateful application action (Snip from GET http://URL/api/applications/BatteryConnector response)

    {
      "type": "application/json",
      "href": "http://URL/api/applications/BatteryConnector/state",
      "requiredActions": {},
      "method": "POST",
      "stateConditions": {},
      "title": "Trigger state change to Home",
      "name": "set-Home",
      "fields": [
                  {
                    "type": "text",
                    "name": "value",
                    "value": "Home"
                   }
                ]
    }

As you see there are some additional fields compared to standard action response. Those are used mainly for UI and can be omitted now. We are mainly interested in fields. To "trigger state change to Home"(title) you need to POST(method) to URL(href) with JSON(type) body containing field (fields) that has the name "value" with value "Home". The whole command with cURL tool:

    curl -X POST -H "Content-Type: application/json" -d '{"value":"Work"}' http://URL/api/applications/BatteryConnector/state

#### CNC robot application

Here is an example of a CNC application action (Snip from GET http://URL/api/applications/MainRobot response)

    {
      "title": "Execute CNC/G-code run",
      "href": "http://URL/api/applications/MainRobot/cnc_run",
      "type": "text/plain",
      "method": "POST",
      "name": "cnc_run",
      "fields": [
                  {
                  "type": "text",
                  "name": "G-code"
                  }
                ]
    }

To "execute CNC/G-code run"(title) you need to POST(method) to URL(href) with text/plain(type) body containing G-code. The whole command with cURL tool:

    curl -X POST -H "Content-Type: text/plain" -d 'N010 G01 X133.964 Y41.984 Z73.5' http://URL/api/applications/MainRobot/cnc_run

This example contains only one line of G-code. Real G-codes are of course longer. The whole G-code is sent as-is with Linux line endings.

The tool to use with G-code can be set with a comment line before real G-code starts. Syntax is "(ToolToUse:Finger1)" without quotes.

#### State actions

State actions do change the state of the main state machine. State actions are found from http://URL/api.


#### Blocked actions vs actions

If it is not allowed to execute the action, the action is listed under blocked actions instead of actions.


## Client examples

We have created free open-source clients to help the integration work. Find clients with example code here:

 - [.NET/C#](https://github.com/jotautomation/gaiadotnetclient)
 - [Python](https://github.com/jotautomation/gaiapythonclient)


## Tips to create your own client

Keep it simple. As you can see from our examples we don't define application or action types on the client-side. Instead, we call applications and actions by name. This way client-side is super thin and still capable of controlling any application. Thus you don't need to introduce a new application type on the client-side when a new application type is introduced on the server-side.


