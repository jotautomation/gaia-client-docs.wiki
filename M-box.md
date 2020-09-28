# JOT M Test Box

See more information [JOT G5 Final Tester](https://www.jotautomation.com/products/jot-g5-final-tester.html)

## JOT M Test Box States

JOT M Test Box has a rather complex internal state machine that controls the behavior of tester. This ensures that everything is initialized on startup and tester is ready for action on other states. Luckily you don't need to care about the internal state machine. Instead, you need to know when the JOT M Test Box is ready for testing. For that, you just make a GET request to URL/api or use ready made client ([.NET/C# client](https://github.com/jotautomation/gaiadotnetclient), [Python client](https://github.com/jotautomation/gaiapythonclient)) to wait that the tester is ready.



Client software must check whether G5 Tester is ready for testing. Testing can be started already when G5 Tester is closing but there is some limitation for tests. Limitations depend on your HW setup but at least there is no RF, audio, or other shielding. When testing is ready client software must send a release command.

See example programs ([.NET/C# client](https://github.com/jotautomation/gaiadotnetclient), [Python client](https://github.com/jotautomation/gaiapythonclient)) for handling states and sending release command.

### Test sequence with human operator

States are:

![M Box state machine](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/jotautomation/gaia-client-docs/master/pumls/M_box_states.puml)


![G5 control sequence with operator](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/jotautomation/G5-Test-Sequencer-Docs/master/pumls/M_box_operator_sequence.puml)


### Test sequence with handler or feeder robot

![G5 control sequence with handler](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/jotautomation/G5-Test-Sequencer-Docs/master/pumls/M_box_handler_sequence.puml)

#### M Test Box vs Handler State diagram

![G5 control sequence with handler](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/jotautomation/G5-Test-Sequencer-Docs/master/pumls/M_box_handler_state_machine.puml)
