Welcome to the oret-oretan wiki!

```mermaid
flowchart TD
    A[Kepala Program Studi<br>S-1 Teknik Informatika<br><b>Dr. Edy Mulyanto S.Si., M.Kom
</b>]
    B[Sekretaris Program Studi<br><b>Egia Rosi Subhiyakto, M.Kom</b>]
    C[Koordinator Laboratorium Sistem Cerdas<br><b>Hanny Haryanto, S.Kom., M.T.</b>]

    A --> B
    B --> C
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
    T[🎓 Tutorial Campaign<br/>(Open by Default)]
    C1[🔓 Campaign 1<br/>Control Basics]
    C2[🔒 Campaign 2<br/>Turn/Strategic Intro]
    C3[🔒 Campaign 3<br/>Control Mode Intro]
    C4[🔒 Campaign 4<br/>Player Mode Intro]
    MP[🧑‍🤝‍🧑 Multiplayer Mode<br/>(Unlocked After All Campaigns)]

    T -->|Finish All Stages| C1
    C1 -->|Finish All Stages| C2
    C2 -->|Finish All Stages| C3
    C3 -->|Finish All Stages| C4
    C4 -->|Finish All Stages| MP
```