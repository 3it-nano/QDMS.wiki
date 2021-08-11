## Import
Once installed, see [Installation](https://github.com/3it-nano/QDMS#Installation), you can import it to your code. qdms is the main module.

```python
import qdms
```

## Memristor
You need a memristor model. The code comes with a few of them and a method to get the parameters for your memristors can be found [here](https://eprints.soton.ac.uk/411693/). In this example, we will use Data_Driven, see [Data_Driven](Classes#Data_Driven).

```python
memristor = qdms.Data_Driven()
```

## Circuit
We create a circuit object. It is composed from a number of memristor object. The architecture of the circuit, the resistance load, the gain resistance and the input voltage of the circuit can be set, see [Circuit](Classes#Circuit).

```python
circuit = qdms.Circuit(memristor_model=memristor, number_of_memristor=9, is_new_architecture=True, v_in=1e-3, gain_resistance=0, R_L=1)
```

## Memristor simulation
We create a memristor simulation object from a pulsed programming object, see [Memristor simulation](Classes#MemristorSimulation). Then, call the simulate() method to output all possible voltages from the configuration.

```python
memristor_sim = qdms.MemristorSimulation(circuit, 5, distribution_type='full_spread', verbose=True)
memristor_sim.simulate()
```

## Algorithm
From the memristor simulation, this algorithm will find the closest values to the one entered which is a resolution, a minimum and maximum voltage ask when launched. See [Algorithm](https://github.com/3it-nano/QDMS/wiki/Classes#algorithm).

```python
algorithm = qdms.algorithm(0.0001, memristor_sim, verbose=False)
```

![algorithm](https://github.com/3it-nano/QDMS/blob/main/RessourceWiki/algorithm.png)

## Pulsed programming
We create a pulsed programming object from the memristor simulation. There are many parameters to set, see [Pulsed programming](Classes#PulsedProgramming). Then, call the simulate() method which finds the different levels from the values in the algorithm with pulsed programming.

```python
pulsed_programming = qdms.PulsedProgramming(memristor_sim, tolerance=2, is_relative_tolerance=True)
voltages_target = pulsed_programming.simulate(algorithm, [[50, False], [20, False]])
```

## Quantum dot simulation
We create a quantum dot simulation object, see [Quantum dot simulation](Classes#QDSimulation) from a list of the voltages simulated. Then, call the simulate() method to generate the electron occupation in the quantum dot and output the result in self.stability_diagram. Since it's a double quantum dot, we can put two different voltages.

```python
qd_sim = qdms.QDSimulation(list(voltages_target.keys()), list(voltages_target.keys()))
qd_sim.simulate()
```

## Save
Save everything, see [[Save files]]. In the directory where you’re running this script, create a folder name Simulation. By default, the path is a folder based on the time and date in the Simulation directory.

```python
qdms.Log.compressed_pickle(qdms.HelperFunction.path, memristor_sim)
```

## Plot
Many plots exist and can all be called at once with plot_everything(). See [[Plots]]. qdms.HelperFunction.path is a path based on the date and time.

```python
qdms.Plot.plot_everything(memristor_sim, qd_sim, pulsed_programming, directory_name=qdms.HelperFunction.path)
```

## Full script example
```python
import qdms

memristor = qdms.Data_Driven()

circuit = qdms.Circuit(memristor_model=memristor, number_of_memristor=9, is_new_architecture=True, v_in=1e-3, gain_resistance=0, R_L=1)

memristor_sim = qdms.MemristorSimulation(circuit, 5, distribution_type='full_spread', verbose=True)
memristor_sim.simulate()

algorithm = qdms.algorithm(0.0001, memristor_sim, verbose=False)

pulsed_programming = qdms.PulsedProgramming(memristor_sim, tolerance=2, is_relative_tolerance=True)
voltages_target = pulsed_programming.simulate(algorithm, [[50, False], [20, False]])

qd_sim = qdms.QDSimulation(list(voltages_target.keys()), list(voltages_target.keys()))
qd_sim.simulate()

qdms.Log.compressed_pickle(qdms.HelperFunction.path, memristor_sim)

qdms.Plot.plot_everything(memristor_sim, qd_sim, pulsed_programming, directory_name=qdms.HelperFunction.path)
```