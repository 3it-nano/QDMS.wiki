## plot_everything

This function plots everything in ```plots```. It creates the folders and saves the plots accordingly.

| Parameter | Type | Description |
| ----------- | ----------- | ----------- |
| memristor_sim | MemristorSimulation | The memristor simulation. |
| qd_sim | QDSimulation | The quantum dot simulation. |
| pulsed_programming | PulsedProgramming | The pulsed programming. |
| directory_name | string | The directory name where the plots will be saved. If None will show the plots instead. |
| plots<sup>1<sup> | list of string | This list contains the plots to output. By default, it contains all the plots. |
| number_iteration| int | The number of iteration consider in the pulsed programming plot. |
| verbose | bool | Output in the console the timer of the plots. |
| dpi| int | Number of dpi when saving plot. |

<sup>1</sup>&nbsp;'result' : Plot the voltage as a function of resistance.

&nbsp;&nbsp;&nbsp;'resist' : Plot the resistance distribution.

&nbsp;&nbsp;&nbsp;'pulsed_programming' : Plot the resistance in function of the pulses

&nbsp;&nbsp;&nbsp;'amplitude' : Plot the amplitude of the pulses as a function of time.

&nbsp;&nbsp;&nbsp;'gaussian' : Plot the gaussian distribution used for the variability read and the one for the variability write.

&nbsp;&nbsp;&nbsp;'stability' : Plot the stability diagram, the number of electron as a function of the gate voltage.

&nbsp;&nbsp;&nbsp;'honeycomb' : Plot the current as a function of the gate voltage.

If ```memristor_sim```, ```qd_sim``` or ```pulsed_programming``` are not needed, enter ```None```.

## result
Use ```qdms.Plot.create_result_plot()```.

| Parameter | Type | Description |
| ----------- | ----------- | ----------- |
| memristor_sim | MemristorSimulation | The memristor simulation. |
| path| string | The path where it will be saved. If None, the plot will be shown. |
| dpi| int | Number of dpi when saving plot. |

<img src="https://github.com/3it-nano/QDMS/blob/main/RessourceWiki/result.jpg" alt="result" width="400"/>

## resist
Use ```qdms.Plot.create_resist_plot()```.

| Parameter | Type | Description |
| ----------- | ----------- | ----------- |
| memristor_sim | MemristorSimulation | The memristor simulation. |
| path| string | The path where it will be saved. If None, the plot will be shown. |
| dpi| int | Number of dpi when saving plot. |

<img src="https://github.com/3it-nano/QDMS/blob/main/RessourceWiki/resist.jpg" alt="resist" width="400"/>

## pulsed_programming
Use ```qdms.Plot.create_pulsed_programming_plot()```.

| Parameter | Type | Description |
| ----------- | ----------- | ----------- |
| pulsed_programming | PulsedProgramming | The pulsed programming object. |
| path | string | The path where it will be saved. If None, the plot will be shown. |
| dpi | int | Number of dpi when saving plot. |
| number_iteration | int | The number of iteration consider in the pulsed programming plot. |
| is_annotation | int | If True, add resistance state in red |

<img src="https://github.com/3it-nano/QDMS/blob/main/RessourceWiki/pulsed_programming.jpg" alt="pulsed_programming" width="400"/>

## amplitude
Use ```qdms.Plot.create_amplitude_plot()```.

| Parameter | Type | Description |
| ----------- | ----------- | ----------- |
| pulsed_programming | PulsedProgramming | The pulsed programming object. |
| path | string | The path where it will be saved. If None, the plot will be shown. |
| dpi | int | Number of dpi when saving plot. |
| number_iteration | int | The number of iteration consider in the pulsed programming plot. |

<img src="https://github.com/3it-nano/QDMS/blob/main/RessourceWiki/amplitude.jpg" alt="amplitude" width="400"/>

## gaussian
Use ```qdms.Plot.create_gaussian_distribution()```.

| Parameter | Type | Description |
| ----------- | ----------- | ----------- |
| pulsed_programming | PulsedProgramming | The pulsed programming object. |
| path | string | The path where it will be saved. If None, the plot will be shown. |
| dpi | int | Number of dpi when saving plot. |

<img src="https://github.com/3it-nano/QDMS/blob/main/RessourceWiki/gaussian.jpg" alt="gaussian" width="400"/>

## stability
Use ```qdms.Plot.create_stability_diagram()```.

| Parameter | Type | Description |
| ----------- | ----------- | ----------- |
| qd_simulation| QDSimulation | The quantum dot object. |
| path | string | The path where it will be saved. If None, the plot will be shown. |
| dpi | int | Number of dpi when saving plot. |

<img src="https://github.com/3it-nano/QDMS/blob/main/RessourceWiki/stability.jpg" alt="stability" width="400"/>

## honeycomb
Use ```qdms.Plot.create_honeycomb_diagram()```.

| Parameter | Type | Description |
| ----------- | ----------- | ----------- |
| qd_simulation| QDSimulation | The quantum dot object. |
| path | string | The path where it will be saved. If None, the plot will be shown. |
| dpi | int | Number of dpi when saving plot. |

<img src="https://github.com/3it-nano/QDMS/blob/main/RessourceWiki/honeycomb.jpg" alt="honeycomb" width="400"/>
