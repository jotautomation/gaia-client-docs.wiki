# Test Sequencer integration

A M Test Box can be fed by an operator or by a handler. The test sequence integration is the same in both cases. Still, we describe here both state diagrams and sequences to make it easier to understand.


## State Diagram for Test Sequencer Integration

JOT M Test Box has a rather complex internal state machine that controls the behavior of the tester. This ensures that everything is initialized on startup and the tester is ready for action on other states. Luckily you don't need to care about the internal state machine. Instead, you need to know when the JOT M Test Box is ready for testing. For that, you just make a GET request to URL/api or use ready-made client ([.NET/C# client](https://github.com/jotautomation/gaiadotnetclient), [Python client](https://github.com/jotautomation/gaiapythonclient)) to wait that the tester is ready.

See example programs ([.NET/C# client](https://github.com/jotautomation/gaiadotnetclient), [Python client](https://github.com/jotautomation/gaiapythonclient)) for handling states and sending release command.

A test sequencer follows states on this state diagram:

![M Box state machine](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/jotautomation/gaia-client-docs/master/pumls/M_box_states.puml)


### Test Sequence With a Human Operator


![G5 control sequence with operator](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/jotautomation/G5-Test-Sequencer-Docs/master/pumls/M_box_operator_sequence.puml)


### Test Sequence With a Handler or Feeder Robot

![G5 control sequence with handler](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/jotautomation/G5-Test-Sequencer-Docs/master/pumls/M_box_handler_sequence.puml)

# Handler Integration


## State Diagram for Handler Integration

When JOT M Test Box is integrated with a handler, the handler follows this state diagram:

![G5 control sequence with handler](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/jotautomation/G5-Test-Sequencer-Docs/master/pumls/M_box_handler_state_machine.puml)
