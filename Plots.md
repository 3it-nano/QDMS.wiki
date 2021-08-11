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
Use ```create_result_plot()```.

![result](https://github.com/Talgarr/TestOfficial/blob/main/RessourceWiki/result.jpg)

## resist
Use ```create_resist_plot()```.

![result](https://github.com/Talgarr/TestOfficial/blob/main/RessourceWiki/resist.jpg)

## pulsed_programming
Use ```create_pulsed_programming_plot()```.

![pulsed_programming](https://github.com/Talgarr/TestOfficial/blob/main/RessourceWiki/pulsed_programming.jpg)

## amplitude
Use ```create_amplitude_plot()```.

![amplitude](https://github.com/Talgarr/TestOfficial/blob/main/RessourceWiki/amplitude.jpg)

## gaussian
Use ```create_gaussian_distribution()```.

![gaussian](https://github.com/Talgarr/TestOfficial/blob/main/RessourceWiki/gaussian.jpg)

## stability
Use ```create_stability_diagram()```.

![stability](https://github.com/Talgarr/TestOfficial/blob/main/RessourceWiki/stability.jpg)

## honeycomb
Use ```create_honeycomb_diagram()```.

![honeycomb](https://github.com/Talgarr/TestOfficial/blob/main/RessourceWiki/honeycomb.jpg)
