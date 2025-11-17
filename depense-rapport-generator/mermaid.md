graph TD
    %% --- Styles ---
    classDef mainProcess fill:#286DA8,stroke:#286DA8,stroke-width:2px,color:#fff,font-weight:bold;
    classDef subProcess fill:#6A9EDA,stroke:#6A9EDA,stroke-width:1.5px,color:#fff;
    classDef step fill:#BBDCF2,stroke:#BBDCF2,stroke-width:1px,color:#333;
    classDef decision fill:#FF9F1C,stroke:#FF9F1C,stroke-width:1.5px,color:#fff,font-weight:bold;
    classDef startEnd fill:#5BBF5B,stroke:#5BBF5B,stroke-width:2px,color:#fff,font-weight:bold;
    classDef data fill:#FFD166,stroke:#FFD166,stroke-width:1px,color:#333;
    classDef legend fill:#f9f9f9,stroke:#ddd,stroke-width:1px,color:#333;

    %% --- Workflow Principal ---
    start[Début du Processus]:::startEnd

    subgraph PHASE 1 - Collecte des données
        direction LR
        F_CREATION[Création d'un formulaire]:::subProcess
        F_ENVOI[Le formulaire envoie les données]:::subProcess
        T_NOUVELLE_LIGNE{Une nouvelle ligne dans Expenses?}:::decision

        F_CREATION --> F_ENVOI
        F_ENVOI --> T_NOUVELLE_LIGNE
        T_NOUVELLE_LIGNE -- Oui --> Airtable_Expenses[(Airtable Expenses)]:::data
    end
    
    subgraph PHASE 2 - Automatisation du rapport
        direction LR
        A_CRON[Cron n8n - Tous les dimanches]:::subProcess
        A_AIRTABLE_LIST[Node Airtable List Records]:::subProcess
        A_FILTER_DATE{Filtrer par date?}:::decision
        A_FUNCTION_ANALYSE[Node Function - Analyse des données]:::subProcess
        A_OUTPUT_JSON{Sortie JSON attendue?}:::decision

        A_CRON --> A_AIRTABLE_LIST
        A_AIRTABLE_LIST --> A_FILTER_DATE
        A_FILTER_DATE -- Oui --> A_FUNCTION_ANALYSE
        A_FUNCTION_ANALYSE --> A_OUTPUT_JSON
        A_OUTPUT_JSON -- Conforme --> P2_FINISH[Données analysées]:::data
    end

    subgraph PHASE 3 - Génération du PDF
        direction LR
        G_HTML_TEMPLATE[Node HTML Template]:::subProcess
        G_CONVERT_PDF[Node Convert HTML to PDF]:::subProcess
        G_PDF_GENERE[(rapport-financier-hebdo.pdf)]:::data

        G_HTML_TEMPLATE --> G_CONVERT_PDF
        G_CONVERT_PDF --> G_PDF_GENERE
    end

    subgraph PHASE 4 - Stockage & Envoi
        direction LR
        S_GOOGLE_DRIVE[Google Drive - Sauvegarde PDF]:::subProcess
        S_GMAIL_ENVOI[Gmail - Envoi email automatique]:::subProcess
        S_PDF_ATTACH[Pièce jointe - le PDF]:::data

        S_GOOGLE_DRIVE --> S_GMAIL_ENVOI
        S_GMAIL_ENVOI --> S_PDF_ATTACH
    end

    subgraph PHASE 5 - Mise à jour des données
        direction LR
        M_AIRTABLE_UPDATE[Airtable Update Records]:::subProcess
        M_PROCESSED_YES{Processed = 'Yes'?}:::decision
        M_EVITER_DOUBLE[(Éviter double comptage)]:::data
        M_HISTORISER[(Historiser proprement)]:::data

        M_AIRTABLE_UPDATE --> M_PROCESSED_YES
        M_PROCESSED_YES -- Oui --> M_EVITER_DOUBLE
        M_PROCESSED_YES -- Oui --> M_HISTORISER
    end

    start --> F_CREATION
    Airtable_Expenses --> A_CRON
    P2_FINISH --> G_HTML_TEMPLATE
    G_PDF_GENERE --> S_GOOGLE_DRIVE
    S_PDF_ATTACH --> M_AIRTABLE_UPDATE
    M_EVITER_DOUBLE --> 'end[Fin du Processus]:::startEnd'
    M_HISTORISER --> 'end'

    %% --- Légende ---
    subgraph Légende
        direction LR
        L_Main[Processus Principal]:::mainProcess
        L_Sub[Sous-Processus]:::subProcess
        L_Step[Étape Détail]:::step
        L_Decision(Point de Décision):::decision
        L_StartEnd[Début Fin]:::startEnd
        L_Data{Donnée Input Output}:::data
    end