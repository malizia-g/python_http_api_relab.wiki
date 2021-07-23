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

### Esercizio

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

## Passare parametri tramite URL
A questo punto vogliamo creare una route che restituisca tutti vettori energetici di un particolare foglio per poi visualizzarli sulla mappa

![pasted image 0](https://user-images.githubusercontent.com/45386801/126801248-e0a61a6b-b3bd-41f5-9baf-204bba993c91.png)

Aggiugi una route che visualizzi tutti i vettori energetici
```python
@app.route('/ci_vettore', methods=['GET'])
def get_vettore():
    mil4326WKT = mongo.db.MilWKT4326
    output = []
    for s in mil4326WKT.find().limit(100):
        output.append(s['CI_VETTORE'])
    return jsonify({'result': output})
```

Testa che tutto funzioni (dovresti ottenere una lista tipo quella sotto)

```json
{
    "result": [
    "Gas naturale",
    "Gas naturale",
    "Gas naturale",
    "Gas naturale",
    "Gasolio e olio combustibile",
    "..."
    ]
}
```

A questo punto vogliamo ottenere solo i vettori energetici di una particolare foglio. In MongoDb è possibile passare alla funzione find il valore da cercare
![immagine_2021-07-23_174306](https://user-images.githubusercontent.com/45386801/126807266-94b181ef-7530-4025-aa61-dbc9fd24e591.png)

Useremo le route di flask per ricercare una particolare sezione specificata nell'URL. 
![table](https://user-images.githubusercontent.com/45386801/126806929-e673995b-952d-48c5-b4c6-0a37533f9f4c.gif)

Modifica la route ci_vettore come segue

```python
@app.route('/ci_vettore/<foglio>', methods=['GET'])
def get_vettore(foglio):
    mil4326WKT = mongo.db.MilWKT4326
    output = []
    query = {
        "FOGLIO" : foglio
    }
    for s in mil4326WKT.find(query).limit(100):
        output.append(s['CI_VETTORE'])
    return jsonify({'result': output})
```
![immagine_2021-07-23_180547](https://user-images.githubusercontent.com/45386801/126810235-f8580c3e-b9c1-424c-8315-608b5573ff87.png)

### Rispondi alle seguenti domande
5. A cosa corrisponde il codice `find({"FOGLIO":foglio})` in SQL?
6. Come si crea una variabile che conterrà il valore specificato nell'URL del browser?

## Formattare e ottenere tutti i dati del DB

A questo punto è sufficiente recuperare tutti i dati risultati dalla query e formattarli in JSON

```python
@app.route('/ci_vettore/<foglio>', methods=['GET'])
def get_vettore(foglio):
    mil4326WKT = mongo.db.MilWKT4326
    output = []
    query = {
        "FOGLIO" : foglio
    }
    for s in mil4326WKT.find(query):
        output.append({
            "INDIRIZZO":s['INDIRIZZO'],
            "WGS84_X":s["WGS84_X"],
            "WGS84_Y":s["WGS84_Y"],
            "CLASSE_ENE":s["CLASSE_ENE"],
            "EP_H_ND":s["EP_H_ND"],
            "FOGLIO":s["FOGLIO"],
            "CI_VETTORE":s['CI_VETTORE']
        }
        )
    return jsonify({'result': output})
```

### Esercizio
Crea una route "ci_vettore/sezione/<sezione>" che visualizzi i dati in base alla sezione
