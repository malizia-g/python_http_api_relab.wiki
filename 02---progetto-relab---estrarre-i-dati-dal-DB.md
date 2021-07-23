# progetto relab 
(vedi branch relab)

## TODO: scopo e descrizione del progetto

## Installazione delle dipendenze

```
pip install Flask-PyMongo
pip install Flask
pip install dnspython # per risolvere l'indirizzo del db
npm install -g --force nodemon
```


```python
# main.py

from flask import Flask
from flask import jsonify
from flask import request
from flask_pymongo import PyMongo
# pip install dnspython

app = Flask(__name__)

# Strinfa di connessione al DB
app.config["MONGO_URI"] = "mongodb+srv://studente:studente@relab.rytr6.mongodb.net/ReLab?retryWrites=true&w=majority"

mongo = PyMongo(app)

# Annotation that allows the function to be hit at the specific URL.
@app.route("/")
# Generic Python functino that returns "Hello world!"
def index():
    return "Hello world!"

# Questa route effettua una find() su tutto il DB (si limita ai primi 100 risultati)
@app.route('/addresses', methods=['GET'])
def get_all_addresses():
    mil4326WKT = mongo.db.MilWKT4326
    output = []
    for s in mil4326WKT.find().limit(100):
        output.append(s['INDIRIZZO'])
    return jsonify({'result': output})

# Checks to see if the name of the package is the run as the main package.
if __name__ == "__main__":
    # Runs the Flask application only if the main.py file is being run.
    app.run()

```

### Avvia il progetto con nodemon
nodemon è una libreria che riavvia il progetto ogni volta che effettui una modifica
`nodemon main.py`

### Rispondi alle seguenti domande 
1. Come si raggiunge uno specifica collection su MongoDB?
2. Che tipo di struttura dati ritorna una find? (nota che è un oggetto ciclabile)
3. La variabile s contiene ogni cella dell'iterazione del ciclo. Che tipo di struttura dati contiene la variabile s? (nota che può essere acceduta con la notazione []
4. Se dovessi ottenere altri dati oltre all'indirizzo come faresti?

## Esercizio

Modifica la route in modo che visualizzi l'indirizzo e il tipo di riscaldamento (CI_VETTORE)

es.
```javascript
{
"result": [
"NULL|NULL",
"viale monza 299|Gas naturale",
"Viale Monza 299|Gas naturale",
"Via Livraghi 6|Gas naturale",
"Via Privata Alfredo Soffredini 20|Gas naturale",
"Via Livraghi 6|Gas naturale",
"Via Giovanni Livraghi 6|Gas naturale",
"via Bolama 7|Gas naturale",
....
```

### Aggregazioni in MongoDB

## Esercizio 
Scrivi la query SQL per ottenere la media e il totale dei consumi (EP_H_ND) raggruppata per ogni zona catastale 

In MongoDb la stessa query si scrive attraverso le aggregazioni

![Immagine 2021-07-23 105140](https://user-images.githubusercontent.com/45386801/126758979-6351988f-dc2f-4196-bf2a-dac5a99144d7.jpg)

Crea dunque la seguente route

```python
@app.route('/avgs', methods=['GET'])
def get_all_stars():
    mil4326WKT = mongo.db.MilWKT4326
    output = []

    group = {
        '$group': {
            '_id': {
                'SEZ': '$SEZ',
                'WKT': '$WKT'
            },
            'AVG': {
                '$avg': '$EP_H_ND'
            },
            'SUM': {
                '$sum': '$EP_H_ND'
            }
        }
    }

    for s in mil4326WKT.aggregate([group]):
        output.append({'somma': s['SUM'], 'media': s['AVG'],
                      'WKT': s['_id']['WKT'], 'SEZ': s['_id']['SEZ']})
    return jsonify({'result': output})
```
Verifica che l'aggregazione funzioni

![results](https://user-images.githubusercontent.com/45386801/126760212-974a76c7-4417-4b41-9b5a-f3a37b2f85c2.jpg)

### Rispondi alle seguenti domande
5. Cosa contiene la variabile group? In che formato è rappresentata l'aggregazione?
6. Cosa contiene la variabile di ciclo s?
7. Con la notazione s['AVG'] otteniamo la media dei campi EP_H_ND, per quale motivo?


## Trasformare i dati in GeoJson
Dato che google maps legge il formato GeoJson, dobbiamo convertire i nostri dati nel formato richiesto

Installa e importa queste due librerie
```
import geojson
import shapely.wkt
```

modifica la route avgs come segue

```python
@app.route('/avgs', methods=['GET'])
def get_all_stars():
    mil4326WKT = mongo.db.MilWKT4326
    output = []

    match = {
        '$match': {
            'EP_H_ND': {
                '$gt': 0
            }
        }
    }
    group = {
        '$group': {
            '_id': {
                'SEZ': '$SEZ',
                'WKT': '$WKT'
            },
            'AVG': {
                '$avg': '$EP_H_ND'
            },
            'SUM': {
                '$sum': '$EP_H_ND'
            }
        }
    }
    limit = {
        '$limit' : 10
    }
    
    for s in mil4326WKT.aggregate([match, group, limit]):
        g1= shapely.wkt.loads(s['_id']['WKT'])
        g2 = geojson.Feature(geometry=g1, 
        properties={'id':s['_id']['SEZ'], 'media':s['AVG'], 'somma':s['SUM'], 'sezione':s['_id']['SEZ']}) 
        output.append(g2)                 
    return jsonify({'result': output})
```

Verifica che funzioni...dovresti ottenere una lista di geojson (vedi esempio qui sotto)
```json
{
    "result": [
        {
            "geometry": {
                "coordinates": [
                    [
                        [
                            9.150242,
                            45.470207
                        ],
                        [
                            9.15049,
                            45.470368
                        ],
                        [
                            9.150891,
                            45.470079
                        ],
                        [
                            9.150448,
                            45.469766
                        ],
                        [
                            9.14991,
                            45.469417
                        ],
                        [
                            9.148939,
                            45.470153
                        ],
                        [
                            9.149678,
                            45.470634
                        ],
                        [
                            9.150242,
                            45.470207
                        ]
                    ]
                ],
                "type": "Polygon"
            },
            "properties": {
                "id": "3892",
                "media": 131.6515,
                "sezione": "3892",
                "somma": 2633.0299999999997
            },
            "type": "Feature"
        },
        
        .... altri dieci risultati
    ]
}
```

#### Spiegone del codice
![spiegone](https://user-images.githubusercontent.com/45386801/126773251-5d9c4f42-a57a-45c8-b4a5-76ca1a12431e.jpg)


### Rispondi alle seguenti domande
8. Considerando la nuova aggregazione, sono state aggiunte le variabili match e limit a cosa servono secondo te?
9. Come si converte un dato da WKT a geometry?
10. Come si crea un nuovo oggetto GeoJson?
11. Cosa contiene il campo properties dell'oggetto GeoJson?


