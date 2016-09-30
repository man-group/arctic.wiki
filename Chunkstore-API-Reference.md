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


# [Read](https://github.com/manahl/arctic/blob/master/arctic/chunkstore/chunkstore.py#L176)

```
     read(self, symbol, chunk_range=None, filter_data=True, **kwargs):
        Reads data for a given symbol from the database.
        Parameters
        ----------
        symbol: str
            the symbol to retrieve
        chunk_range: object
            corresponding range object for the specified chunker (for
            DateChunker it is a DateRange object or a DatetimeIndex, 
            as returned by pandas.date_range
        filter_data: boolean
            perform chunk level filtering on the data (see filter in _chunker)
            only applicable when chunk_range is specified
        kwargs: ?
            values passed to the serializer. Varies by serializer
        Returns
        -------
        DataFrame or Series
```