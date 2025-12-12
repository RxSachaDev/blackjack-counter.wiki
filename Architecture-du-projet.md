* blackjack-analyzer/
* │
* ├── app/
* │   ├── __init__.py
* │   ├── main.py
* │   │
* │   ├── config/
* │   │   ├── __init__.py
* │   │   ├── app_config.py          # Singleton pour la configuration globale
* │   │   └── paths.py               # Chemins constants (templates, assets…)
* │   │
* │   ├── core/
* │   │   ├── __init__.py
* │   │   ├── game_state.py          # État complet de la partie
* │   │   ├── card.py                # Objet Carte
* │   │   ├── player_hand.py         # Main d’un joueur
* │   │   ├── dealer_hand.py         # Main du croupier
* │   │   ├── logger.py              # Logger centralisé
* │   │   └── deck_utils.py          # Fonctions utiles pour le deck / valeurs
* │   │
* │   ├── counting/
* │   │   ├── __init__.py
* │   │   ├── base_strategy.py       # Interface ICountingStrategy
* │   │   ├── hilo_strategy.py       # Stratégie Hi-Lo
* │   │   ├── ko_strategy.py         # Stratégie KO (Knock-Out)
* │   │   ├── hiopt_strategy.py      # Stratégie Hi-Opt
* │   │   └── strategy_manager.py    # Sélection dynamique des stratégies
* │   │
* │   ├── decision/
* │   │   ├── __init__.py
* │   │   └── decision_engine.py     # Calcul des actions : Hit / Stand / Double / Split
* │   │
* │   ├── screen/
* │   │   ├── __init__.py
* │   │   ├── capture_service.py     # Capture d’écran (Observer Pattern)
* │   │   ├── ocr_service.py         # OCR (Tesseract / EasyOCR)
* │   │   ├── card_detector.py       # Détection des cartes via OpenCV
* │   │   └── analyzer_facade.py     # Façade simplifiant toute l’analyse écran
* │   │
* │   ├── controllers/
* │   │   ├── __init__.py
* │   │   ├── app_controller.py      # Orchestration globale de l'application
* │   │   └── capture_controller.py  # Pipeline capture → analyse → update GameState
* │   │
* │   └── ui/
* │       ├── __init__.py
* │       ├── main_window.py         # UI principale PySide6
* │       ├── blackjack_table_view.py# Vue de la table de blackjack
* │       ├── stats_panel.py         # Panel affichant les statistiques de comptage
* │       ├── advice_panel.py        # Conseils de jeu recommandés
* │       └── control_bar.py         # Boutons (Start/Stop/Reset/etc.)
* │
* ├── assets/
* │   ├── card_templates/            # Templates pour la détection OpenCV
* │   ├── icons/
* │   └── ui/                        # Images : table blackjack, fond, etc.
* │
* ├── tests/
* │   ├── test_card_detection.py
* │   ├── test_counting.py
* │   └── test_decision_engine.py
* │
* ├── requirements.txt
* ├── README.md
* └── LICENSE
