Welcome to the oret-oretan wiki!

```mermaid
flowchart TD
    A[Kepala Program Studi<br>S-1 Teknik Informatika<br><b>Sri Winarno, Ph.D.</b>]
    B[Sekretaris Program Studi<br><b>Adhitya Nugraha, S.Kom., M.Cs.</b>]
    C[Koordinator Laboratorium Sistem Cerdas<br><b>Hanny Haryanto, S.Kom., M.T.</b>]

    A --> B
    B --> C
```

---------------------

```mermaid
flowchart TD
    Splash["Splash Scene"]
    MainMenu["Main Menu Scene"]
    GameMode["Game Mode Scene"]
    CampaignSelect["Campaign Selection Scene"]
    Battle["Battle Scene (Gameplay)\nPreBattle → Battle → PostBattle"]
    Customization["Avatar Customization Scene"]
    InventoryMarket["Inventory & Market Scene"]

    Splash --> MainMenu
    MainMenu --> GameMode
    GameMode --> CampaignSelect
    GameMode -->|Optional| Customization
    MainMenu -->|Optional| Customization
    MainMenu -->|Optional| InventoryMarket
    CampaignSelect --> Battle
