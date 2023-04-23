
## Installing
In your terminal install the nitrado package with pip.

```shell
pip install nitrado
```
<br />

# Interface

## 1. Connecting to Nitrado
To begin using the API you must first register your API key with the program.
Save your API key as an environment variable labeled as `NITRADO_API_KEY`.

```shell
NITRADO_API_KEY=123456789abcdefghijklmnop
```


## 2. Alternative way to save API key

Running the `initialize` method will create a `.env` file for you and append the
API key to the file. If you already have a `.env` file, it will append it to the
file for you.

```python
from nitrado import initialize

initialize('your-api-key')
```

