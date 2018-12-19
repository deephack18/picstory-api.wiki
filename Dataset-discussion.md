### Multiple copies of same pictures
Sometimes you can find almost identical pictures (with maybe different light). Whether it's 2 digital versions of 2 different almost identical pictures or the same picture, there is no way to understand just looking at the dataset in json format (or at least not obvious) that these photos are very similar/identical.
For now, we have spotted very few such examples, but it would be useful to have some strategy how to handle such cases if such situations occur when more photos are added to the dataset.

#### Examples:

[LAV003-C-00157-292](https://cert.provinz.bz.it/services/kksSearch/image?size=l&file=LAV003-C-00157-292.jpg&mus=LAV) and [LAV003-C-00158-292](https://cert.provinz.bz.it/services/kksSearch/image?size=l&file=LAV003-C-00158-292.jpg&mus=LAV). Click [here](https://jsoncompare.com/#!/diff/id=6766e99d69509184bcb02bd6222494da/) to see compared jsons in browser

[LAV003-BA-03909a-281](https://cert.provinz.bz.it/services/kksSearch/image?size=l&file=LAV003-BA-03909a-281.jpg&mus=LAV) and [LAV003-BA-03909b-281](https://cert.provinz.bz.it/services/kksSearch/image?size=l&file=LAV003-BA-03909b-281.jpg&mus=LAV). Click [here](https://jsoncompare.com/#!/diff/id=6f2396e630065d032712238a5fe40a84/) to see compared jsons in browser

### German language in Italian fields
We found some Italian fields (the ones which names end with '_it') containing german text. 

#### Addresses
```json
{
        "B1p":["LAV032-0805.jpg"],
        "CP_it":["Schloss Maretsch"]}

 {
        "B1p":["LAV003-C-00231-269.jpg"],
        "CP_it":["Bozen, Gerichtsplatz"]}
{
        "B1p":["LAV032-0818.jpg"],
        "CP_it":["Kirche St. Johann, Bozen"]}
```
#### Objektbezeichnung 
```json
{
        "B1p":["LAV003-C-00203-2001.jpg"],
        "OB_it":["fotografie"]}
l

```

#### Historisch kritische Angaben (Iscrizione sulla scatola)
```json
{"IN": "LAV003-BA-05066-24-292.jpg",
"B3_it":["Beschriftung auf Schachtel: Exponiert. Landschaften"]}
```
##### Beschreibung
```json
{
        "B1p":["LAV039-01265.jpg"],
        "BE_it":["Bergbauernhof in Tötschling"]},
      {
        "B1p":["LAV039-01266.jpg"],
        "BE_it":["Hof in St. Josef am See, Kaltern."]},
      {
        "B1p":["LAV039-01267.jpg"],
        "BE_it":["Sonnenuhr in Graun."]},
      {
        "B1p":["LAV039-01268.jpg"],
        "BE_it":["Hof in Felthurns."]},
      {
        "B1p":["LAV039-01269.jpg"],
        "BE_it":["Blick auf Oberonach im Gadertal"]}
...
```

### Some fields are not mentioned in API docs

[The API docs](http://dati.retecivica.bz.it/dataset/456f4b5f-b96e-45ec-ae23-d93c37a2d069/resource/8940bb40-c777-4a8d-9603-dcf08b1d7835/download/pbz-anwendungwebservicelichtbild.pdf) (Anleitung zur Verwendung des Webservice “Kulturschatz Lichtbild” Seite 8/8
Version: DE-1.00 - Datum: 30.01.2018 - Autor: Südtiroler Informatik AG)

don't describe the following fields:
* public
* external
* CL_de
* CL_it
* TI_de
* TI_it
* io_de
* io_it
* RI_de
* RI_it
* VV_de_syn
* VV_it_syn

errors:
* Priref -> priref

not found
* OC_de
* OC_it
* OC_de_syn
* OC_it_syn


*Some other points are not directly any deficiencies in the dataset but were mentioned by us.*

### Categories: (landscapes, portraits)

#### Can we make use of non-landscapes?

#### How to differentiate between landscapes and portraits?


### Location
#### Location of the town, not church or monument
#### Rosengarten view from Karersee with GPS coordinates of Rosengarten

### Description,  interesting facts about pictures


