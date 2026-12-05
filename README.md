# Emprunts obligataires : application des annuités

Projet de mathématiques financières : simulateur d'emprunts obligataires.

**Application en ligne :** https://catchmeifyoucan-ad.github.io/Finance-Project/

## Fonctionnalités
- Tableau d'amortissement : annuités constantes, amortissement constant, in fine
- Taux actuariel de l'émetteur (primes d'émission et de remboursement, frais)
- Comparaison des trois modes et sensibilité au taux de marché
- Export du tableau en CSV

## Notations
N : nombre d'obligations · C : valeur nominale · E : prix d'émission · R : prix de remboursement · i : taux nominal · n : durée

## Formules
- Intérêt de l'année k : Iₖ = Nₖ₋₁ · C · i
- Annuité : aₖ = Iₖ + mₖ · R
- Annuités constantes : q = C·i/R, m₁ = N·q / ((1+q)ⁿ − 1), mₖ = m₁(1+q)ᵏ⁻¹
- Amortissement constant : mₖ = N/n
- Taux actuariel t : N·E − frais = Σ aₖ(1+t)⁻ᵏ

## Tester rapidement
Cliquer sur « Exemple du cours » : 10 000 obligations, C = 100, E = 98, R = 102, i = 6 %, n = 5 ans. En annuités constantes, le taux actuariel est de 7,3675 %.
