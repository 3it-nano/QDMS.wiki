# Save files
The file system use is CPickle which is fast, small and support natively python dictionnary.

## Save

```python
qdms.Log.compressed_pickle(path, data)
```

| Parameter | Type | Description |
| ----------- | ----------- | ----------- |
| path | string | The path to the file. |
| directory_name | string | The save folder mention above where all the files will be save. |

Here is an example of this function.
```python
memristor = qdms.Data_Driven()
qdms.Log.compressed_pickle('.//Simulation//memristor', memristor)
```


## Load

```python
data = qdms.Log.decompress_pickle(path)
```

| Parameter | Type | Description |
| ----------- | ----------- | ----------- |
| path | string | The path to the file. |

Here is an example of this function.
```python
path = './/Simulation//pulsed_programming.pbz2'
pulsed_programming = qdms.Log.decompress_pickle(path)
qdms.Plot.create_pulsed_programming_plot(pulsed_programming)
```
