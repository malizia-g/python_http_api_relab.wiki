# progetto relab 
(vedi branch relab)

## TODO: scopo e descrizione del progetto

## Installazione delle dipendenze

```
pip install Flask-PyMongo
pip install Flask
?pip install dnspython <- da controllare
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
    mil4326WKT = mongo.db.Mil4326WKT
    output = []
    for s in mil4326WKT.find().limit(100):
        output.append(s['INDIRIZZO'])
    return jsonify({'result': output})

# Checks to see if the name of the package is the run as the main package.
if __name__ == "__main__":
    # Runs the Flask application only if the main.py file is being run.
    app.run()

```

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

###Aggregazioni in MongoDB

##Esercizio 
Scrivi la query SQL per ottenere la media e il totale dei consumi raggruppata per ogni zona catastale 

In MongoDb la stessa query si scrive attraverso le aggregazioni

![Immagine 2021-07-23 105140](https://user-images.githubusercontent.com/45386801/126758979-6351988f-dc2f-4196-bf2a-dac5a99144d7.jpg)