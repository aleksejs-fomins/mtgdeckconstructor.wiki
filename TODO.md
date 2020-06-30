Representation:
* Cards are represented as PandasDF with subset of columns from Scryfall. Images explicitly in one column. Store in HDF5
* Decks are dictionaries with pre-defined fields. Store in JSON

Core Functionality
* Function: dictionary -> GET query for Scryfall. Provide cap nCards parameter. Return None if cap exceeded. Set loop to extract all cards in a query. If Scryfall only provides 100 cards per query, use follow-up link for next query, then merge
* Function: Card name -> Unique GET query for Scryfall. Hardcode that only one card is returned
* Function: Card name -> GET image from Scryfall.
* Store all query results into local h5 file; Update existing
* Function: dictionary -> Mimic GET query onto Local
* Function: Card name list -> update all cards from Scryfall onto Local
* Function: Deck -> save to json file
* Function: Deck filename -> load from json file

Core UI Functionality
* Display query as QTable. Allow switch columns on/off. Display mana cost as images. Store preferences in a file
* Display card image on click in side panel
* Multiselect -> Right Click
    - Update from Scryfall
    - Add to current deck

Deck UI Functionality
* Deck list by parsing deck directory. Load deck on click. Disable if deck has unsaved edits.
* Multiple categories (Deck/Sideboard/Commander/Companion/Ideas... e.g. as ComboBox)
* Multiselect - react
    - delete
    - move to - category
* Sorting: CMC/Card Type. Produce columns for each category accordingly
* Deck statistics
* Proxy printer - 