# Codificare una HTTP API con Python

![img](https://user-images.githubusercontent.com/45386801/125647715-50cb6899-cee3-4421-8893-a0e0ef498677.png)

Flask è un micro framework web che ci permette di creare endpoint all'interno di Python
Il primo passo per far funzionare questa applicazione è installare Flask
`pip install flask`

Ora per ricontrollare per vedere se abbiamo Flask installato sulle nostre macchine, eseguiremo il comando:

`flask --version`  -->
![flask](https://user-images.githubusercontent.com/45386801/125648461-0e415ffc-ebc7-470a-a359-1fcfedc393da.png)

creiamo un nuovo file chiamato main.py

```python
#main.py
# Import the Flask module that has been installed.
from flask import Flask
from flask import send_file

# Creating a new "app" by using the Flask constructor. Passes __name__ as a parameter.
app = Flask(__name__)

# Annotation that allows the function to be hit at the specific URL.
@app.route("/")
# Generic Python functino that returns "Hello world!"
def index():
    return "Hello world!"

# Checks to see if the name of the package is the run as the main package.
if __name__ == "__main__":
    # Runs the Flask application only if the main.py file is being run.
    app.run()
```

### Verifica che l'applicazione funzioni `python main.py`

Ora che abbiamo un percorso di indice di base che i nostri utenti possono raggiungere, ora introdurremo un endpoint REST nella nostra applicazione.
Supponiamo di creare un'applicazione in cui archiviare i libri. Il nostro modello che viene memorizzato nel nostro database potrebbe essere simile al file books.json che trovi qui sotto

crea il file books.json
```json
{
  "books": [
    {
      "id": 1,
      "title": "Harry Potter and the Goblet of Fire",
      "author": "J.K. Rowling",
      "isbn": "1512379298"
    },
    {
      "id": 2,
      "title": "Lord of the Flies",
      "author": "William Golding",
      "isbn": "0399501487"
    }
  ]
}
```

Aggiungi una nuova route `/books`

```python
# Annotation that allows the function to be hit at the specific URL (/books).
@app.route("/books")
# Generic Python functino that returns books.json
def books():
    return send_file('books.json')
```

Verifica che funzioni chiamando l'applicazione alla pagina

### Esercitazione Backend

Crea un nuovo progetto python e un nuovo progetto Angular

* Scegli un argomento a piacere, di cui puoi trovare delle statistiche interessanti in formato csv e delle immagini.
  >  es: https://www.kaggle.com/datasets/justinas/nba-players-data

* Trasforma il csv (usa solo le prime 10 righe) in json con qualche tool online oppure a mano
* Fai in modo che sia possibile scaricare il file json dalla route /all
* Se il csv non contiene delle immagini aggiungi sul file jseon il link a delle immagini che hai raccolto su web
* Crea una route /random che ritorni un solo elemento scelto a casao [Come scegliere elementi a acaso](https://gist.github.com/malizia-g/024404b5f37cef339e1c8efcccdf392e)
* Crea una route che riceva come parametro un elemento specifico (ad esempio il cognome di un giocatore di basket) e ritorni solo il JSON associato a quell'elemento [come inserire una variabile nell'url (Manuale di Flask)](https://flask.palletsprojects.com/en/2.3.x/quickstart/#variable-rules)

### Esrcitazione Frontend 

Realizza un'interfaccia Angualr che renda fruibili i dati delle HTTP-API realizzate in python


[riferimenti](https://ichi.pro/it/codificare-un-api-rest-con-python-131083657413905)