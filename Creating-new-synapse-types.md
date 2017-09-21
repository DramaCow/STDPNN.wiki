# The Synapse class

A generic synapse simply stores a pointer to the input and output (pre and post-synaptic) neurons, as well as a weight value (w). Pure virtual functions to define are:
- ```virtual void pre_spike(double t)``` - what happens when the synapse receives a presynaptic spike
- ```virtual void post_spike(double t)``` - whats happens when the synapse receives a postsynaptic spike
- ```virtual void write(std::string fig) ``` - outputs the delta_w against delta_t function to a binary file (for visualizing STDP rules) 

# Creating new synapse types

Suppose we want to implement a simple fixed STDP synapse (see. "fixedsynapse.hpp"):
```
class FixedSynapse : public Synapse
{
  public:
    FixedSynapse(Neuron *pre, Neuron *post, double w);

    virtual void pre_spike(double t);
    virtual void post_spike(double t);
    virtual void write(std::string fig);
};
```
Definitions for the functions are provided in "fixedsynapse.cpp". For example:
```
void FixedSynapse::pre_spike(double t)
{
  // decay pre and post-synaptic traces
  x *= exp(-(t - t_x)/tau_p);
  y *= exp(-(t - t_y)/tau_n);

  // modify synaptic weight and clamp between W_MIN and W_MAX
  w += y * W_MAX;
  w = w < W_MIN ? W_MIN : w > W_MAX ? W_MAX : w;

  // modify traces and last update times
  x += A_p;
  t_x = t_y = t;
}
```

# Synaptic rules that depend of the state of the simulation

To create synapses that rely on some attribute in the snn (e.g. levels of dopamine), you can pass the state variable as a reference into the class constructor. For an example, see "dopaminergicsynapse.hpp". [Note, doing so will mean you are responsible for the lifetime of this state variable, which shouldn't be a problem if the synapse exists within the life of this state variable.]
