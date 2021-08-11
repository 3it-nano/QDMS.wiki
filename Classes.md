## Memristor Model

The simulator need a memristor model to work. A memristor model is a class that inherited from Memristor class in MemristorModel directory. Therefore, it needs to have at least three parameters:
| Parameter | Type | Description |
| ----------- | ----------- | ----------- |
| r_on | float | On (minimum) resistance of the device (ohms). |
| r_off | float | Off (maximum) resistance of the device (ohms). |
| time_series_resolution | float | Time series resolution (s).<sup>1</sup> |

<sup>1</sup> The time series resolution has an impact on the precision of the simulation.
It needs to implement at least one method from Memristor, which is `simulate(self, voltage_signal)`, where `voltage_signal` is the signal applied on the memristor. In this simulator, when writing and using a time_series_resolution of 1e-9, it's an array of 200 constant values. Therefore, a signal of 200e-9 second.

### Data_Driven

Data driven is a model based on [*A Data-Driven Verilog-A ReRAM Model*](https://eprints.soton.ac.uk/411693/). It has the advantage to be relatively easy to be implemented on your memristors following the given method. The only parameters other than the one above that isn't a fitting parameter are:
| Parameter | Type | Description |
| ----------- | ----------- | ----------- |
| g | float | Current conductance (S) |
| is_variability_on<sup>1</sup> | bool | Activate the variability on the memristor. |
| variability_a<sup>1</sup> | float | Slope of the variability function |
| variability_b<sup>1</sup> | float | Where the function intercept the y axis |

<sup>1</sup> The variability function is consider in percentage.

To get the resistance (Ohm), use read() method.

To simulate a pulse use simulate() method.

Here an exemple of variability values: 

<img src="https://github.com/3it-nano/QDMS/blob/main/RessourceWiki/variability.png" alt="variability" width="400"/>

## Circuit
| Parameter | Type | Description |
| ----------- | ----------- | ----------- |
| memristor_model | Memristor | The memristor object needs to inherit from the Memristor class.|
| number_of_memristor<sup>1</sup> | int | The number of memristor contained in the circuit.|
| gain_resistance<sup>2</sup> | float | Gain of the circuit.|
| v_in<sup>2</sup>| float | v_in is the voltage in input of the circuit. (V)|
| R_L<sup>2</sup>| float | Represents the resistance load (Ohm) of the wires.|
| is_new_architecture<sup>1</sup> | bool |  The simulator accept two types of architecture. If false, the old architecture is used, which is based on a voltage divider. The new architecture moves the memristor in the feedback loop of an op-amp.|

<sup>1</sup> number_of_memristor and is_new_architecture have and impact on the maximum and minimum voltage and on the resolution.
<sup>2</sup> v_in, R_L, and gain_resistance have a similar impact: it multiply the maximum and minimum voltage output of the memristor simulation.

### Architectures

The new architecture, based on an op-amp.

<img src="https://github.com/3it-nano/QDMS/blob/main/RessourceWiki/new_circuit.png" alt="old architecture" width="400"/>

The old architecture, based on a voltage divider.

<img src="https://github.com/3it-nano/QDMS/blob/main/RessourceWiki/old_circuit.png" alt="old architecture" width="400"/>

### Classic perfect values

Parameters depending on the architecture.
| Parameter | New | Old |
| ----------- | ----------- | ----------- |
| gain_resistance | 0 | 1 |
| R_L | 1 | 0 |
| v_in | 1e-3 | 1 |

## MemristorSimulation

| Parameter | Type | Description |
| ----------- | ----------- | ----------- |
| circuit | Circuit | The circuit object. |
| nb_states | int | The number of states. |
| distribution_type<sup>1</sup> | string | The distribution type changes the target resistance for each memristor. It's a really efficient way to get a better resolution with fewer states, but it's much slower than linear. |
| is_using_conductance | bool | If true, the distribution of the resistance used will be found with conductance instead of resistance. Linear distribution will therefore be non-linear. |
| verbose | bool | If true, the simulation will output parameter description and timer on how much time is left to the simulation.|


| Output | Type | Description |
| ----------- | ----------- | ----------- |
| voltages_memristor | dict | Dictionary where the key is the voltage output and the package is the resistance value of each memristor |
| list_resistance | list of list of float | Contains the targeted resistances (Ohm). |

<sup>1</sup>&nbsp;'linear' : Every memristor has the same target value.

<img src="https://github.com/3it-nano/QDMS/blob/main/RessourceWiki/linear.png" alt="Linear" width="400"/>

&nbsp;&nbsp;&nbsp;'full_spread' : Every memristor has different target values.

<img src="https://github.com/3it-nano/QDMS/blob/main/RessourceWiki/full_spread.png" alt="Full spread" width="400" />

### simulate()
Once the object is created and parameters are set, use the ```simulate``` class method to launch the simulation. The output will be in ```self.voltages_memristor```.

## PulsedProgramming

| Parameter | Type | Description |
| ----------- | ----------- | ----------- |
| memristor_simulation | MemristorSimulation | The memristor simulation object. |
| max_voltage | float | The max voltage (V) of a pulse. If 0, no limit is applied.|
| pulse_algorithm<sup>1</sup> | string | The pulse algorithm use. Those are the available choices. Default is 'fabien'.|
| tolerance | float | The value around the target resistance accepted as the resistance. The smaller the value is, the slower the pulsed programming is, but the more precise it is. |
| is_relative_tolerance | bool | If true, the value of tolerance is in percentage. If false, it is absolute in *Ohm*. |
| variance_write | float | Add variability on the writing pulses. The value input is the variance of a normal curve. Values are taken from it and apply as a percentage on each writing. E.g. 0.01 will create a normal curve between about ±3%. |
| number_of_reading | int | The number of correct values read before passing to the next state. |
| max_pulse | int | The maximum number of pulses. Default is 20'000.|
| plot_memristor | int | The memristor monitored for the plot. |

| Output | Type | Description |
| ----------- | ----------- | ----------- |
| voltage_output | dict | Dictionary where the key is the voltage output and the package is the resistance value of each memristor |

<sup>1</sup>&nbsp;'fabien' : Use fabien_convergence() from [High precision tuning of state for memristive devices by adaptable variation-tolerant algorithm](https://iopscience.iop.org/article/10.1088/0957-4484/23/7/075201)

&nbsp;&nbsp;&nbsp;'log' : Use a log_convergence() from [Multi-level resistance switching and random telegraph noise analysis of nitride based memristors](https://arxiv.org/abs/2103.09931)

### simulate()
Once the object is created and parameters are set, use the ```simulate``` class method to do the simulation. Some values will be output in ```self.graph_resistance``` and ```self.graph_voltages``` for the plots. 

| Parameter | Type | Description |
| ----------- | ----------- | ----------- |
| voltages_target | dict | dict with keys as voltage and package as a list of target resistance |
| precision| list of list| To get a good precision on the target voltage, tuning is required. These parameters will tune two times, once with a 'fabien' algorithm and once with a much slower version of fabien_convergence(). It follows this pattern, where macro_tune and fine_tune represents the tolerance: ```[[macro_tune, is_relative_variability], [fine_tune, is_relative_variability]]```. If None, then it won't tune. If the value is 0 then it won't tune. |

## QDSimulation

For now, the only number of dots supported is 2.

| Parameter | Type | Description |
| ----------- | ----------- | ----------- |
| voltages_x| list of float | Contains the voltages (V) for the x axis. |
| voltages_y| list of float | Contains the voltages (V) for the y axis. |
| T | float | Temperature (K). |
| Cm | float | Ratio of the cross capacitance. |
| parameter_model<sup>1</sup> | string | Parameter model set Cg1, Cg2, CL and CR according to existing quantum dots. UNSW is the default. |
| verbose | bool | If true, output in console of time. |

<sup>1</sup>&nbsp; '[UNSW](http://unsworks.unsw.edu.au/fapi/datastream/unsworks:42863/SOURCE02?view=true#page=172&zoom=100,160,768)' : x = y = (0, 0.05) V

&nbsp;&nbsp;&nbsp;'[QuTech](https://www.nature.com/articles/s41586-021-03469-4)' : x = y = (0, 0.15) V 

&nbsp;&nbsp;&nbsp;'[Princeton](https://dataspace.princeton.edu/bitstream/88435/dsp01f4752k519/1/Zajac_princeton_0181D_12764.pdf)' : x = y = (0, 0.035) V

&nbsp;&nbsp;&nbsp;'[Sandia_national_lab](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=7838537)' : x = y = (0, 0.4) V

&nbsp;&nbsp;&nbsp;'[CEA_LETI](https://journals.aps.org/prapplied/abstract/10.1103/PhysRevApplied.14.024066)' : x = (0, 0.09) V ; y = (0, 0.045) V

&nbsp;&nbsp;&nbsp;'[UCL](https://journals.aps.org/prxquantum/abstract/10.1103/PRXQuantum.2.010353)' : x = y = (0, 0.95) V

### simulate()

Once the object is created and parameters are set, use the ```simulate``` class method to do the simulation. The output will be in ```self.stability_diagram```.

## Algorithm

The algorithm is not a class, but a really useful function. This algorithm finds the closest values from the output memristor simulation to form a vector close to be linear with a specific resolution, a minimum, and maximum voltages. It allows something similar to a DC sweep for the quantum dot stability diagram.

| Parameter | Type | Description |
| ----------- | ----------- | ----------- |
| resolution | float | The target resolution |
| memristor_simulation | MemristorSimulation | The memristor simulation object.|

| Output | Type | Description |
| ----------- | ----------- | ----------- |
| voltage_output | dict | Dictionary where the key is the voltage output and the package is the resistance value of each memristor |