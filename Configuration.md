# SNN
SNN stands for Spiking Neural Network (I know, probably not the best name...). This represents the state of the simulation (neurons, synapses, neuromodulator, etc.) without respects to time. 

**Hence, this is the place to declare the configuration of your experiment.**

Declaration can be done in the *SNN.cpp* and *SNN.hpp* files. To make things a little easier, the actual definition of the SNN can be done inside *main.cpp*.

# EventManager
EventManager encompasses the "event queue" (the data structure that allows extracting the next event) and timing logic . It can therefore be thought of as the timing unit of the simulation (yes I know, I'm terrible at naming stuff - please feel free to suggest more appropriate names).

The most useful function will be the ```void insert(Event *event)```, which thanks to polymorphism allows you to insert any type of event so long as it is a descendant of the Event class. 

# Polymorphism?

This framework makes excessive use of OOP polymorphism - sorry! It might be useful to read a little about it to get to grips: https://www.tutorialspoint.com/cplusplus/cpp_polymorphism.htm; call it bed time reading, maybe...