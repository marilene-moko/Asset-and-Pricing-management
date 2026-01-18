# Asset-Pricing-and-Management

## Description
Ce projet couvre les aspects clés de la valorisation d’actifs financiers et de la gestion de portefeuille :

1. **Acquisition / Simulation de données de marché**  
   - Courbes de taux zéro-coupon extraites de la Banque de France (data/).
   - Données de marché pour les actions et la volatilité implicite simulées ou collectées à partir de sources externes.

2. **Pricing d'instruments de taux vanille**  
   - Valorisation d’obligations à coupons.
   - Pricing de swaps et de FRA.
3. **Implémentation et calibration d’un modèle equity (Black-Scholes)**  
   - Implémentation du modèle Black-Scholes pour le pricing d’options.
   - Calibration des paramètres sur les données de marché.

4. **Pricing d’options et calcul des grecque**  
   - Valorisation d’options européennes, américaines et asiatiques.
   - Calcul des sensibilités (grecques) pour l’analyse du risque.
   
5. **Optimisation de portefeuille**  
   - Construction de portefeuilles optimaux selon la théorie de Markowitz.
   - Réplication passive d’indices.
   
## Procédure d'installation et d'execution
### 1. Créer un environnement virtuel (Windows)
```sh
python -m venv env
```

### 2. Activer l'environnement virtuel
```sh
env\Scripts\activate
```

### 3. Installer les dépendances
```sh
pip install -r requirements.txt
```

### 4. Lancer l'application Dash
```sh
python app.py
```

L'application Dash permet d'interagir avec les résultats du pricing et de la gestion d'actifs via une interface web.

## Structure du Projet
```
📂 Projet_Pricing
├── 📂 data               # Données de marché (courbe zéro-coupon, etc.)
├── 📂 components         # Implémentation des vues de dash
├── 📂 tools_class        # Class et méthode de calcul
├── app.py                # Application Dash
├── requirements.txt      # Dépendances du projet
├── README.md             # Instructions du projet
```


