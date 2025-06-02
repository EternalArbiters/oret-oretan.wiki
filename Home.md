Welcome to the oret-oretan wiki!

```mermaid
graph TD
    A[Kepala Program Studi<br>S-1 Teknik Informatika<br><b>Dr. Edy Mulyanto S.Si., M.Kom</b>]
    B[Sekretaris Program Studi<br><b>Egia Rosi Subhiyakto, M.Kom</b>]
    C[Koordinator Lab<br>Sistem Cerdas<br><b>Hanny Haryanto, S.Kom., M.T.</b>]
    D[Koordinator Lab<br>NTUST<br><b>Ardiawan Bagus Harisa, S.Kom., M.Sc.</b>]
    E1[Asisten Riset<br><b>Arby Azyumardi Azra, S.Kom</b>]
    E2[Asisten Riset<br><b>Cleopatra Hapsari Admajindra</b>]

    A --> B
    B --> C
    B --> D
    C -- Kerja Sama --- D
    D --> E1
    C --> E2
    D --> E2


```

---------------------

```mermaid
flowchart TD
    Splash["Splash Scene"]
    MainMenu["Main Menu Scene"]
    GameMode["Game Mode Selection"]
    CampaignSelect["Campaign & Tutorial Selection"]
    Battle["Battle Scene (Pre-Battle → Battle → Post-Battle)"]
    Customization["Avatar Customization Scene"]
    InventoryMarket["Inventory & Market Scene"]

    Splash --> MainMenu
    MainMenu --> GameMode
    GameMode --> CampaignSelect
    CampaignSelect --> Battle
    MainMenu --> Customization
    MainMenu --> InventoryMarket
```
------------------------

```mermaid
flowchart TD
    %% GameAppState
    subgraph GameAppState
        SplashApp["SPLASH"]
        MainMenuApp["MAINMENU"]
        GameModeApp["GAMEMODE"]
        CampaignApp["CAMPAIGN"]
        MultiplayerApp["MULTIPLAYERMODE"]
        BattleApp["BATTLE"]
    end

    SplashApp --> MainMenuApp
    MainMenuApp --> GameModeApp
    GameModeApp --> CampaignApp
    GameModeApp --> MultiplayerApp
    CampaignApp --> BattleApp
    MultiplayerApp --> BattleApp

    %% GameplayState
    subgraph GameplayState
        PreBattle["PREBATTLE"]
        Battle["BATTLE"]
        PostBattle["POSTBATTLE"]
    end

    PreBattle --> Battle
    Battle --> PostBattle

    %% ModeState
    subgraph ModeState
        PlayerMode["PVP / PVAI / AIVAI"]
        ControlMode["BUTTON / LIVECOMMAND / AISCRIPT"]
        SkillMode["AVAILABLE / COOLDOWN"]
    end
```

-------------------------
```mermaid
flowchart TD
    T["Tutorial Campaign (Open by Default)"]
    C1["Campaign 1: Control Basics"]
    C2["Campaign 2: Turn/Strategy Intro"]
    C3["Campaign 3: Control Mode Intro"]
    C4["Campaign 4: Player Mode Intro"]
    MP["Multiplayer Mode (Unlocked After All Campaigns)"]

    T -->|"Complete All Stages"| C1
    C1 -->|"Complete All Stages"| C2
    C2 -->|"Complete All Stages"| C3
    C3 -->|"Complete All Stages"| C4
    C4 -->|"Complete All Stages"| MP


```
------------------
```mermaid
flowchart LR
    A[Game State] --> B[Observasi Disederhanakan]
    B --> C[SLM Model]
    C --> D["Perintah Strategi (Output)"]
    D --> E[Executor AI Robot]
```

-------------