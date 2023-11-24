
## Installing
In your terminal install the nitrado package with pip.

```shell
pip install nitrado
```
<br />


## Registering your API Key

### Single use
Running this method will allow you to use the package until the program quits. When your program terminates, the API key is then discarded.

```python
from nitrado import initialize

initialize('nitrado-api-key')
```


### Multi Uses
To run the package multiple times without initializing it, save the API key as an environment variable labeled as `NITRADO_API_KEY`.

```shell
NITRADO_API_KEY=123456789abcdefghijklmnop
```

<br />

### Alternative Save

If you don't know how to save an environment variable, the package has the option to save it for you.
It will create a `.env` file locally and store the key there. 

NOTE: It is not recommended to have this file public. Add it to `.gitignore` to prevent it from being shared.

```python
from nitrado import initialize

initialize('your-api-key', save=True)
```

