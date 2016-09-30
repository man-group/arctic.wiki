# [Write](https://github.com/manahl/arctic/blob/master/arctic/chunkstore/chunkstore.py#L230)
```

write(self, symbol, item, chunker=DateChunker(), **kwargs)
    Writes data from item to symbol in the database
  
    Parameters
    ----------
    symbol: str
        the symbol that will be used to reference the written data
    item: Dataframe or Series
        the data to write the database
    chunker: Object of type Chunker
        A chunker that chunks the data in item
    kwargs:
        optional keyword args that are passed to the chunker. Includes:
        chunk_size:
            used by chunker to break data into discrete chunks.
            see specific chunkers for more information about this param.
```

Example usage:

```
df = DataFrame(data={'data': np.random.randint(0, 100, size=1000), 
                     'date': [dt(2015, 1, 1)] * 1000
                    })

lib.write('symbol_name', df)

```
