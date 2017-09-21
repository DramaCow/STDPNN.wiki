# The Neuron class

New neuron types should extend the Neuron abstract class (can't be instantiated) so the program can make use of C++ polymorphism. The pure virtual functions that need to be defined are:
- ```virtual void step(double dt)``` - modify the dynamics of the neuron by timestep ```dt```
- ```virtual void receive_spike(Synapse *sy)``` - receive spike along synapse ```sy```
- ```virtual bool is_spiking()``` - returns whether the neuron is spiking or not
- ```virtual double next_spike_time(double t)``` - returns the next expected spike time after time ```t```
- ```virtual void write(std::string fig)``` - write the dynamics against time of the neuron to a binary file (define it blank ({}) if you don't need it)

To redefine how a neuron reacts when spiking, override ```virtual void spike()```.

# Creating new neuron types

As an example, we will implement a simple integrate-and-fire neuron as described in (Cortical Development and Remapping through Spike Timing-Dependent Plasticity - Sen Song, L.F.Abbott).

In the header "ifneuron.hpp" (which defines the class prototype), we extend the abstract Neuron class and define the pure virtual functions so that the new class is concrete (can be instantiated):
```
class IFNeuron : public Neuron
{
  public:
    // class constructor
    IFNeuron(int id, int type, double t_limit);

    // (optionally) overriding spike behavior
    virtual void spike();  

    // pure virtual functions to define
    virtual void step(double dt);
    virtual void receive_spike(Synapse *sy);
    virtual bool is_spiking();
    virtual double next_spike_time(double t);
    virtual void write(std::string fig);

    // containers that store the neuron's voltage over time - used by write function
    std::vector<double> t_record;
    std::vector<double> V_record;

  private:
    // constants
    const double V_rest;
    const double V_thresh;
    const double V_reset;
    const double tau_m;
    const double E_ex;
    const double tau_ex;
    const double E_in;
    const double tau_in;

    // variables describing neuron's state
    double V;
    double g_ex;
    double g_in;

    // ODEs
    double dVdt(double V, double g_ex, double g_in);
    double dg_exdt(double g_ex);
    double dg_indt(double g_in);
};
```

Now the prototype has been defined, we need to provide a definition (implementation) for each function in the prototype. To see the full implementation, see "ifneuron.cpp":

```
void IFNeuron::spike()
{
  Neuron::spike();
  V = V_reset;

  t_record.push_back(t_record.back());
  V_record.push_back(V);
}
```

The scope resolution operator (::) is used to state which class the function spike() is referring to. The signature uses IFNeuron such that we are defining spike for our new class. Inside the function body (everything between the curly braces { }) we want to call the original spike(), hence we explicitly state the spike() we are calling belongs to the Neuron class using (::). The remainder of the code is specific to the IFNeuron.






