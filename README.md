# Emprunts obligataires : application des annuités

Projet de mathématiques financières : simulateur d'emprunts obligataires.

**Application en ligne :** https://catchmeifyoucan-ad.github.io/Finance-Project/

## Fonctionnalités
- Tableau d'amortissement : annuités constantes, amortissement constant, in fine
- Taux actuariel de l'émetteur (primes d'émission et de remboursement, frais)
- Comparaison des trois modes et sensibilité au taux de marché
- Export du tableau en CSV

## Langages et technologies

### Application web (`index.html`)
Un seul fichier, sans serveur ni bibliothèque externe. Tout s'exécute dans le navigateur.
- **HTML5** : structure de la page (formulaire, tableau, sections).
- **CSS3** : mise en page (Grid et Flexbox), variables CSS, mode clair/sombre, animations.
- **JavaScript (ES6, sans framework)** : calculs financiers, mise à jour de la page à chaque modification d'un champ, animations des chiffres, export CSV.
- **SVG** : graphique des annuités, généré par le JavaScript.

## Méthodes de calcul
- Le nombre d'obligations amorties est un entier : on arrondit sur le cumul, et la dernière année est ajustée pour amortir exactement N obligations.
- Le taux actuariel n'a pas de formule fermée : il est calculé par **dichotomie** (200 itérations).

## Notations
N : nombre d'obligations · C : valeur nominale · E : prix d'émission · R : prix de remboursement · i : taux nominal · n : durée

## Formules
- Intérêt de l'année k : Iₖ = Nₖ₋₁ · C · i
- Annuité : aₖ = Iₖ + mₖ · R
- Annuités constantes : q = C·i/R, m₁ = N·q / ((1+q)ⁿ − 1), mₖ = m₁(1+q)ᵏ⁻¹
- Amortissement constant : mₖ = N/n
- In fine : mₖ = 0 sauf mₙ = N
- Taux actuariel t : N·E − frais = Σ aₖ(1+t)⁻ᵏ

## Tester rapidement
Cliquer sur « Exemple du cours » : 10 000 obligations, C = 100, E = 98, R = 102, i = 6 %, n = 5 ans. En annuités constantes, le taux actuariel est de 7,3675 %.
