Representation:
* Cards are represented as PandasDF with subset of columns from Scryfall. Images explicitly in one column. Store in HDF5
* Decks are dictionaries with pre-defined fields. Store in JSON

Core Functionality
* Function: dictionary -> GET query for Scryfall
* Function: Card name -> Unique GET query for Scryfall. Hardcode that only one card is returned
* Function: Card name -> GET image from Scryfall.
* Store all query results into local h5 file; Update existing
* Function: dictionary -> Mimic GET query onto Local
* Function: Card name list -> update all cards from Scryfall onto Local
* Function: Deck -> save to json file
* Function: Deck filename -> load from json file

UI Functionality
* Display query as QTable. Allow switch columns on/off. Store preferences in a file
* 