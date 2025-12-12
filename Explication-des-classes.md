# UI Layer (Vue)

## MainWindow

* Fenêtre principale de l'application.

* Contient : table de jeu, statistiques, conseils, barre de contrôle.

* Initialise et organise tous les composants UI.

* Reçoit les signaux du contrôleur.

## StatsPanel

* Affiche les statistiques de comptage :

* running count

* true count

* nombre de cartes restantes

* probabilités (optionnel)

* Mis à jour automatiquement lorsqu'un changement survient dans le modèle.

## AdvicePanel

* Affiche l'action recommandée : Hit, Stand, Double, Split.

* Récupère l’information depuis le DecisionEngine.

## BlackjackTableView

* Représente visuellement la table de blackjack (7 joueurs + croupier).

* Montre les cartes jouées pour chaque emplacement (placeholders ou images détectées).

* Purement visuel — pas de logique métier.

## ControlBar

* Barre d'actions (Start/Stop capture, Reset, Mode manuel, Paramètres).

# Controller Layer

## AppController

* Cœur de l’application : orchestre UI ↔ Model ↔ Services.

* Actions typiques :

* réagir aux boutons UI,

* mettre à jour GameState,

* demander au DecisionEngine une recommandation,

* rafraîchir les panels.

## CaptureController

* Gère le pipeline de reconnaissance d’écran.

* Réagit aux frames fournies par ScreenCaptureService.

* Pour chaque frame : appelle ScreenAnalyzerFacade → met à jour GameState → notifie l’UI.

# Model Layer (logique métier)

## GameState

* Représente l’état courant de la partie :

* mains des joueurs,

* main du croupier,

* cartes restantes,

* running / true count, etc.

* Point unique de vérité pour la logique métier.

## Card

* Objet représentant une carte détectée.

* Attributs : valeur (A, 2...K), image/template référencé, score, etc.

## PlayerHand

* Modélise la main d’un joueur.

* Méthodes utiles : total(), is_blackjack(), is_bust(), etc.

## DealerHand

* Comme PlayerHand, mais pour le croupier (règles spécifiques possibles).

# Counting Strategies (Pattern: Strategy)

## ICountingStrategy

* Interface commune pour les stratégies de comptage.

* Méthodes typiques :

* update_count(card) → met à jour le compteur,

* reset().

## HiLoStrategy

* Implémentation Hi-Lo (ex. : +1 / 0 / −1 selon la carte).

## KOStrategy

* Implémentation KO (Knock-Out).

## HiOptStrategy

* Implémentation Hi-Opt (plus fine/complexe).

## StrategyManager

* Contient l’instance active d’ICountingStrategy.

* Permet de changer la stratégie à chaud.

# Decision Engine

## DecisionEngine

* Analyse la PlayerHand, la carte visible du croupier et l’état du comptage.

* Retourne une recommandation : Hit, Stand, Double, Split.

* Peut exposer explain() pour justifier la décision (utile pour l’entraînement).

# Core Utils

## AppConfig (Singleton)

* Stocke la configuration globale :

* zones de capture,

* paramètres OCR,

* stratégie par défaut,

* fréquence capture, thèmes UI…

* Accessible depuis n’importe quel composant.

## Logger

* Gestion centralisée des logs (debug / info / warning / error).

* Utile pour tracer les erreurs d’OCR ou de détection en phase d’entraînement.