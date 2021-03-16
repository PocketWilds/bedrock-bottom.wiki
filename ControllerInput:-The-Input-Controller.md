# ControllerInput
ControllerInput is a node that's intended to be used as a universal input manager.  It reads, interprets, configures, etc. all things input related.

Using ControllerInput should not restrict any usage of reading from the Input singleton elsewhere.  If you'd like specialized or simplified functionality, ControllerInput can simplify the process.  As a matter of principle, it is my intent to route all references to controls through this node.

## Major Components of ControllerInput
* BufferInput
* Interpreter

## Important Relevant Stuff to ControllerInput
* InputMap