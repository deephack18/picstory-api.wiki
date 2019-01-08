Below we provide a list of things which drew our attention and which we would like to discuss (from more objective and general to more subjective and PicStory specific)

### German language in Italian fields
There are some Italian fields (the ones whose names end with '\_it') containing german text. Below are some examples which we came across.

##### Addresses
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
##### Objektbezeichnung 
```json
{
        "B1p":["LAV003-C-00203-2001.jpg"],
        "OB_it":["fotografie"]
}
```

##### Historisch kritische Angaben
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
Version: DE-1.00 - Datum: 30.01.2018 - Autor: Südtiroler Informatik AG) **don't describe the following fields** which we came across in the dataset:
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

**Different spelling** in the API docs and the dataset:
* Priref -> priref

The fields below are described in the API docs, but **not found in the dataset**:
* OC_de
* OC_it
* OC_de_syn
* OC_it_syn


### Multiple copies of same pictures
One can find almost identical images (with maybe different lighting) in the dataset. Whether they are two digital versions of two different almost identical pictures or the same picture, we did not find a way (at least an obvious way) to understand if these photos are similar/identical by just looking at the dataset in JSON format.

For now, we have spotted very few such examples. However, it would be useful to have some strategy on how to handle such cases if such situations occur in case more photos are added to the dataset.

##### Examples:

[LAV003-C-00157-292](https://cert.provinz.bz.it/services/kksSearch/image?size=l&file=LAV003-C-00157-292.jpg&mus=LAV) and [LAV003-C-00158-292](https://cert.provinz.bz.it/services/kksSearch/image?size=l&file=LAV003-C-00158-292.jpg&mus=LAV). Click [here](https://jsoncompare.com/#!/diff/id=6766e99d69509184bcb02bd6222494da/) to see compared jsons in browser.

[LAV003-BA-03909a-281](https://cert.provinz.bz.it/services/kksSearch/image?size=l&file=LAV003-BA-03909a-281.jpg&mus=LAV) and [LAV003-BA-03909b-281](https://cert.provinz.bz.it/services/kksSearch/image?size=l&file=LAV003-BA-03909b-281.jpg&mus=LAV). Click [here](https://jsoncompare.com/#!/diff/id=6f2396e630065d032712238a5fe40a84/) to see compared jsons in browser.

### Differentiation between landscapes and portraits

We did not find how we could determine in an automated way whether a picture is a portrait or a landscape. For now, we can infer this information from some fields like title and GPS coordinates (portraits usually have some fixed coordinates). It would be easier and more robust to have a separate field which would clearly state to which category the picture belongs. 

### Location

Sometimes, it would be good to have more precise GPS coordinates of a depicted object. We picked out 2 cases which drew our attention:

- Coordinates of an object in a small town. In bigger cities (like Bolzano), the GPS coordinates of objects/buildings/etc. are precise. However, all the photos from smaller towns have the coordinates of the town, not of particular objects;

- The coordinates are the ones of the place depicted, not of the area from where the picture was taken (This point is somewhat specific to the task of PicStory). For example, the photo of Rosengarten view from Karersee has the GPS coordinates of Rosengarten

### Useful and interesting information about photo

PicStory needs some information to be shown to the user along with the photo. This should be more than just a title but not too much information.

Currently, there are multiple fields (title, description, historically critical data) from which such information can be extracted. However, for different pictures, the same field can contain data that looks completely different. Moreover, these fields are often empty. So, it is not clear how this data can be automatically combined to make a good description.