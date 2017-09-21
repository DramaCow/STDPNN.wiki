# The Event class

Events have to have a a time of occurrence. In this framework, we assume the time at which events occur does not change. The only function that has to be defined is ``virtual void process(EventManager &EM, SNN &snn)```. This defines what happens during the event, hence why it receives references for the EventManager (e.g. so any new events spawned can be added to the event queue) and the SNN (so the event can make changes to the state of the simulation).

# Creating new event types

Events can be anything, and many times will quite involved, so there won't be an example posted on this wiki. Instead, for the simplest example see "progressevent.hpp". 

An important thing to note is that the EventManager and SNN passed into the process function are references. This means that they refer to the same instances being passed into the functions, and are NOT copies. Thus, any changes to them inside process will also change them globally.