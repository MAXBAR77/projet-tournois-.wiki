from flask import Flask, render_template, request, jsonify, redirect, url_for
from datetime import datetime, timedelta
import math

app = Flask(__name__, template_folder='templates')

# Dictionnaires pour les équipes féminines et masculines
classef = {}
classem = {}
calssegénéralef = []
calssegénéralem = []
# Dictionnaires pour les résultats des matchs
resultats_terrainf = []
resultats_terrainm = []
equipes_terrainf = {}
equipes_terrainm = {}
var_namef = ""
var_namem = ""
NX = 0
NY = 0
NX = 0
NY = 0
X = 0
Y = 0
duree1 = 0
duree2 = 0
temps = ""
poules_feminines = {}
poules_masculines = {}
matchs_terrains_feminins={}
matchs_terrains_masculins={}

# Fonction pour créer des équipes féminines
def create_variablef():
    global classef, calssegénéralef, NX
    if var_namef in classef:
        classef[var_namef] += 1
    else:
        classef[var_namef] = 1

    equipef = {
        f"{var_namef}{classef[var_namef]}": {
            'Bm': 0,
            'Bp': 0,
            'Nvic': 0,
            'Ndef': 0,
            'Nega': 0,
            'Npoi': 0,
            'Nmach': 0,
        }
    }
    classef[f"{var_namef}{classef[var_namef]}"] = equipef
    calssegénéralef.append(f"{var_namef}")
    NX += 1
    print(equipef)
    print(NX)

# Fonction pour créer des équipes masculines
def create_variablem():
    global classem, calssegénéralem, NY
    if var_namem in classem:
        classem[var_namem] += 1
    else:
        classem[var_namem] = 1

    equipem = {
        f"{var_namem}{classem[var_namem]}": {
            'Bm': 0,
            'Bp': 0,
            'Nvic': 0,
            'Ndef': 0,
            'Nega': 0,
            'Npoi': 0,
            'Nmach': 0,
        }
    }
    classem[f"{var_namem}{classem[var_namem]}"] = equipem
    calssegénéralem.append(f"{var_namem}")
    NY += 1
    print(equipem)
    print(NY)

# Fonction pour créer des poules pour les équipes féminines
def creer_poules_feminines(X):
    poules_feminines = {}
    for i in range(1, int(X) + 1):
        poule_name = f"Poule Féminine {i}"
        poules_feminines[poule_name] = []
    return poules_feminines

# Fonction pour créer des poules pour les équipes masculines
def creer_poules_masculines(Y):
    poules_masculines = {}
    for i in range(1, int(Y) + 1):
        poule_name = f"Poule Masculine {i}"
        poules_masculines[poule_name] = []
    return poules_masculines

def repartir_equipes_dans_poules(poules, equipes):
    poule_index = 0
    for equipe in equipes:
        poule_name = list(poules.keys())[poule_index]
        poules[poule_name].append(equipe)
        poule_index = (poule_index + 1) % len(poules)

def creer_matchs_de_poule(poules):
    matchs = {}
    for poule, equipes in poules.items():
        matchs[poule] = []
        for i in range(len(equipes)):
            for j in range(i + 1, len(equipes)):
                matchs[poule].append((equipes[i], equipes[j]))
    return matchs

# Fonction pour répartir les matchs sur les terrains
def repartir_matchs_terrains(matchs_poules):
    matchs_terrains = []
    poules = list(matchs_poules.keys())
    while any(matchs_poules[poule] for poule in poules):
        for poule in poules:
            if matchs_poules[poule]:
                matchs_terrains.append(matchs_poules[poule].pop(0))
    return matchs_terrains

@app.route('/equipes', methods=['GET'])
def display_teams():
    return render_template('equipes.html', classef=classef, classem=classem)

@app.route('/traitement', methods=['POST'])
def traitement():
    global var_namef, var_namem, X, Y, duree1, duree2, temps, poules_feminines, poules_masculines
    if request.method == 'POST':
        if 'duree1' in request.form and 'duree2' in request.form and 'temps' in request.form:
            duree1 = request.form['duree1']
            duree2 = request.form['duree2']
            temps = request.form['temps']
            print("Durée de match:", duree1)
            print("Intervalle entre les matchs:", duree2)
            print("Heure de début:", temps)

        if 'texte1' in request.form:
            var_namef = request.form['texte1']
            BF = int(request.form['nombreE1'])
            if var_namef:
                for i in range(BF):
                    print("Nom de l'équipe1:", var_namef)
                    create_variablef()

        if 'texte2' in request.form:
            var_namem = request.form['texte2']
            BM = int(request.form['nombreE2'])
            if var_namem:
                for i in range(BM):
                    print("Nom de l'équipe 2:", var_namem)
                    create_variablem()

        if 'nombre1' in request.form and 'nombre2' in request.form:
            X = request.form['nombre1']
            Y = request.form['nombre2']
            print("Nombre 1:", X)
            print("Nombre 2:", Y)

            poules_feminines = creer_poules_feminines(X)
            poules_masculines = creer_poules_masculines(Y)

            equipes_feminines_num = [equipe for equipe in classef.keys() if equipe[-1].isdigit()]
            repartir_equipes_dans_poules(poules_feminines, equipes_feminines_num)

            equipes_masculines_num = [equipe for equipe in classem.keys() if equipe[-1].isdigit()]
            repartir_equipes_dans_poules(poules_masculines, equipes_masculines_num)

            for poule, equipes in poules_feminines.items():
                print(f"{poule}: {', '.join(equipes)}")

            for poule, equipes in poules_masculines.items():
                print(f"{poule}: {', '.join(equipes)}")

    return "Données reçues"

@app.route('/calculate', methods=['POST'])
def calculate():
    global NX, NY, X, Y, duree1, duree2, temps, poules_feminines, poules_masculines
    print("Calculer fonction appelée")
    print(NX)
    print(NY)
    V1 = (((int(NX)/int(X))*((int(NX)/int(X))-1))/2)
    V = (((int(NY)/int(Y))*((int(NY)/int(Y))-1))/2)
    print(V)
    print(V1)
    N=(V*int(X)+V1*int(Y))/2
    print(N)
    E = math.ceil(N)
    print(E)
    duree1_minutes = int(duree1)
    duree2_minutes = int(duree2)

    heure_debut = datetime.strptime(temps, "%H:%M")
    duree_match_minutes = (duree2_minutes + duree1_minutes) * E
    heure_fin = heure_debut + timedelta(minutes=duree_match_minutes)

    heure_fin_formattee = heure_fin.strftime("%H:%M")
    print("Heure de fin du match:", heure_fin_formattee)
    print(poules_feminines, poules_masculines)
    return jsonify({
        'heureFin': heure_fin_formattee,
        'poulesFeminines': poules_feminines,
        'poulesMasculines': poules_masculines
    })

@app.route('/matchs_garcons', methods=['GET'])
def matchs_garcons():
    return render_template('matchs.html', poules_masculines=poules_masculines)

@app.route('/match', methods=['POST'])
def match():
    global duree1, duree2, temps, poules_feminines, poules_masculines,matchs_terrains_feminins, matchs_terrains_masculins
    # Générer les matchs pour les poules féminines et masculines
    matchs_feminins = creer_matchs_de_poule(poules_feminines)
    matchs_masculins = creer_matchs_de_poule(poules_masculines)

    # Répartir les matchs sur les terrains
    matchs_terrains_feminins = repartir_matchs_terrains(matchs_feminins)
    matchs_terrains_masculins = repartir_matchs_terrains(matchs_masculins)

    print("Matchs féminins sur les terrains:", matchs_terrains_feminins)
    print("Matchs masculins sur les terrains:", matchs_terrains_masculins)

    return jsonify({
        'matchsTerrainsFeminins': matchs_terrains_feminins,
        'matchsTerrainsMasculins': matchs_terrains_masculins
    })

@app.route('/codE', methods=['GET', 'POST'])
def codE():
    return render_template('codE.html')
@app.route('/api/matchs', methods=['GET', 'POST'])
def afich():
    global duree1, duree2, matchs_terrains_feminins, matchs_terrains_masculins
    return jsonify({
        'duree1':duree1,
        'duree2':duree2,
        'temps':temps,
        'matchsTerrainsFeminins': matchs_terrains_feminins,
        'matchsTerrainsMasculins': matchs_terrains_masculins
    })
@app.route('/sauvegarder_resultatsm', methods=['POST'])
def sauvegarder_resultatsm():
    global classem

    equipe1 = request.form['equipe1']
    equipe2 = request.form['equipe2']
    buts1 = int(request.form['buts_equipe1'])
    buts2 = int(request.form['buts_equipe2'])
    print()
    print()
    print()

    # Mise à jour du nombre de matchs joués
    classem[equipe1]['Nmach'] += 1
    classem[equipe2]['Nmach'] += 1

    # Mise à jour des victoires, défaites et points
    if buts1 > buts2:
        classem[equipe1]['Nvic'] += 1
        classem[equipe2]['Ndef'] += 1
        classem[equipe1]['Npoi'] += 3
    elif buts1 < buts2:
        classem[equipe2]['Nvic'] += 1
        classem[equipe1]['Ndef'] += 1
        classem[equipe2]['Npoi'] += 3
    else:
        classem[equipe1]['Nega'] += 1
        classem[equipe2]['Nega'] += 1
        classem[equipe1]['Npoi'] += 2
        classem[equipe2]['Npoi'] += 2

    # Mise à jour des buts marqués et encaissés
    classem[equipe1]['Bm'] += buts2
    classem[equipe1]['Bp'] += buts1
    classem[equipe2]['Bm'] += buts1
    classem[equipe2]['Bp'] += buts2

    return redirect(url_for('matchs_garcons'))

@app.route('/sauvegarder_resultatsf', methods=['POST'])
def sauvegarder_resultatsf():
    global classef, calssegénéralef

    equipe1 = request.form['equipe1']
    equipe2 = request.form['equipe2']
    buts1 = int(request.form['buts_equipe1'])
    buts2 = int(request.form['buts_equipe2'])

    # Mise à jour du nombre de matchs joués
    classef[equipe1]['Nmach'] += 1
    classef[equipe2]['Nmach'] += 1

    # Mise à jour des victoires, défaites et points
    if buts1 > buts2:
        classef[equipe1]['Nvic'] += 1
        classef[equipe2]['Ndef'] += 1
        classef[equipe1]['Npoi'] += 3
    elif buts1 < buts2:
        classef[equipe2]['Nvic'] += 1
        classef[equipe1]['Ndef'] += 1
        classef[equipe2]['Npoi'] += 3
    else:
        classef[equipe1]['Nega'] += 1
        classef[equipe2]['Nega'] += 1
        classef[equipe1]['Npoi'] += 2
        classef[equipe2]['Npoi'] += 2

    # Mise à jour des buts marqués et encaissés
    classef[equipe1]['Bm'] += buts2
    classef[equipe1]['Bp'] += buts1
    classef[equipe2]['Bm'] += buts1
    classef[equipe2]['Bp'] += buts2

    return redirect(url_for('matchs_fille'))

# Define the correct code
CORRECT_CODE = "1234"

@app.route('/verify', methods=['POST'])
def verify():
    code = request.form.get('code')
    if code == CORRECT_CODE:
        return redirect(url_for('admin'))
    else:
        return "Code incorrect"
@app.route('/')
def home():
    return render_template('index.html')
@app.route('/admin')
def admin():
    return render_template('admin.html')
@app.route('/visiteur')
def visiteur():
    return render_template('visiteur.html')
@app.route('/matchs_M',methods=['GET'])
def matchs_M():
    global duree1, duree2, temps, poules_feminines, poules_masculines,matchs_terrains_feminins, matchs_terrains_masculins
    return render_template('matchmasculin.html', poules_masculines=poules_masculines)

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=80)
