blackjack-analyzer/
│
├── app/
│   ├── __init__.py
│   ├── main.py
│   │
│   ├── config/
│   │   ├── __init__.py
│   │   ├── app_config.py          # Singleton pour la configuration
│   │   └── paths.py               # Constantes : chemins, ressources, templates
│   │
│   ├── core/
│   │   ├── __init__.py
│   │   ├── game_state.py          # Représente l’état de la partie
│   │   ├── card.py                # Objet carte
│   │   ├── player_hand.py         # Main du joueur
│   │   ├── dealer_hand.py         # Main du croupier
│   │   ├── logger.py              # Logger unifié
│   │   └── deck_utils.py          # Outils : valeurs, mapping, conversions
│   │
│   ├── counting/
│   │   ├── __init__.py
│   │   ├── base_strategy.py       # Interface ICountingStrategy
│   │   ├── hilo_strategy.py       # Stratégie Hi-Lo
│   │   ├── ko_strategy.py         # Stratégie KO
│   │   ├── hiopt_strategy.py      # Stratégie Hi-Opt
│   │   └── strategy_manager.py    # Manager de stratégie
│   │
│   ├── decision/
│   │   ├── __init__.py
│   │   └── decision_engine.py     # Hit / Stand / Double / Split
│   │
│   ├── screen/
│   │   ├── __init__.py
│   │   ├── capture_service.py     # Capture écran (Observer)
│   │   ├── ocr_service.py         # OCR (Tesseract / EasyOCR)
│   │   ├── card_detector.py       # Détection des cartes via OpenCV
│   │   └── analyzer_facade.py     # Façade simplifiée (Facade Pattern)
│   │
│   ├── controllers/
│   │   ├── __init__.py
│   │   ├── app_controller.py      # Orchestration globale
│   │   └── capture_controller.py  # Pipeline capture → analyse → GameState
│   │
│   └── ui/
│       ├── __init__.py
│       ├── main_window.py         # Fenêtre principale
│       ├── blackjack_table_view.py # Table Blackjack visuelle
│       ├── stats_panel.py         # Panel des statistiques de comptage
│       ├── advice_panel.py        # Affichage des conseils de jeu
│       └── control_bar.py         # Boutons (start/stop/reset)
│
├── assets/
│   ├── card_templates/            # Templates pour OpenCV
│   ├── icons/
│   └── ui/                        # Images background, table blackjack
│
├── tests/
│   ├── test_card_detection.py
│   ├── test_counting.py
│   └── test_decision_engine.py
│
├── requirements.txt
├── README.md
└── LICENSE