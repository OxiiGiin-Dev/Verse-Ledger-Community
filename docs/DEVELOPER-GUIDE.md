# Developer guide

[Project overview](../README.md) · [Player guide](PLAYER-GUIDE.md) · [Support and feedback](../SUPPORT.md)

Verse Ledger helps a pilot or crew see what they recovered, where it is now, and what the operation earned. This guide shows how the records connect across the workspace.

## Workflow map

```mermaid
flowchart LR
    Hangar[Hangar fleet] --> Run[Salvage or Mining run]
    Run --> Freight[Freight Elevator]
    Run --> Refinery[Refinery work order]
    Refinery --> Freight
    Freight --> Sale[Trade Hub sale]
    Run --> Crew[Crew operation]
    Sale --> Crew
    Run --> Findings[Salvage or Mining Data]
```

A saved ship gives a run or freight movement a vessel and capacity. A run records the activity and recovered material. Stored freight represents cargo at a location, with quantity and container size. Players record a refinery order using the in-game terminal's method, fee, duration, and quoted output, then record collection when the job finishes. A Trade Hub sale records what the player sold and what it earned. Crew operations can bring those records and manual entries together for expense reimbursement and payouts.

A completed run can contribute a finding to its career's **Data** section. **Salvage Data** covers target ships and recovered cargo, weapons, and components. **Mining Data** covers ore and gem yields and rock scans. **Refinery Data** separately shows station yield reports by game build. Players use the app's sharing controls to publish their observations.

## Reading the ledger

| Term | Meaning in Verse Ledger |
| --- | --- |
| **SCU** | Cargo volume. A stack of three 8-SCU containers occupies 24 SCU. Loose gear may have a unit count. |
| **aUEC** | The in-game currency used for recorded prices, expenses, and payouts. |
| **Quote** | A price observation for a commodity and terminal. Trade Hub shows its source and freshness. |
| **Estimate** | A planning figure based on available prices, yields, or the numbers the player entered. |
| **Sale receipt** | A recorded transaction with actual execution details. It contributes to recorded earnings while active. |
| **Payout status** | The crew’s record of what is owed and what the payer has marked as paid. Players make the transfers in game. |
| **Game build** | The version recorded with an activity. Historical records can be browsed by build in the Patch & Wipe Archive. |

Trade Hub gives the player’s private price override priority, followed by community pricing and cached reference quotes. The selected quote can change over time. A sale receipt captures the values used for that transaction.

## Example operation

This example uses fictional records.

1. A pilot selects a saved Reclaimer and records **24 SCU of RMC** plus **3,000 aUEC** in operating expenses in a Salvage run.
2. The pilot completes the run and stores the cargo at a station. The Freight Elevator now shows where the containers are held.
3. Trade Hub suggests a buyer. The crew sells the RMC in game and records the actual quantity and price in Verse Ledger.
4. A Crew operation links the run and sale. The crew reviews proceeds, reimburses expenses, and tracks paid status as members receive transfers.
5. The crew copies a Discord recap to share the operation’s cargo, expenses, proceeds, and payment status.

If a supported quantity, sale, or paid entry was recorded in error, its history can offer an Undo action. A reversed sale remains visible in history with its reversal status.

## Give useful feedback

Describe the player outcome, the module involved, the steps to reproduce it, and the expected and observed results. For a number discrepancy, give a small fictional example with quantities, units, and game build. For an accessibility report, include your device or input method and the point where the flow breaks.

Use the live website to review the public workflow and report issues through the Community repository. Use the private support route for account or security details. [Open Verse Ledger](https://verse-ledger.app/) · [Report an issue](https://github.com/OxiiGiin-Dev/Verse-Ledger-Community/issues/new/choose) · [Get support](../SUPPORT.md)
