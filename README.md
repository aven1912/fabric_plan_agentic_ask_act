# Fabric Plan Ask & Act

Use GitHub Copilot to explore a Fabric planning sheet, preview an allocation, and save the revision you reviewed. Start with a Plan link and sheet name. Follow-up questions can refer to the same month, region, product, or draft.

## Get started in VS Code

1. Clone this repository and open its root folder in VS Code.

   ```sh
   git clone https://github.com/aven1912/fabric_plan_agentic_ask_act.git
   cd fabric_plan_agentic_ask_act
   code .
   ```

2. Start a fresh GitHub Copilot Chat in **Agent** mode. Type `/` and select **`/fabric-plan-ask-act`**. To use it in another project, copy the `fabric-plan-ask-act` folder under that project's `.github/skills/`. For personal use across projects, copy the same folder to `~/.copilot/skills/`. If the command is missing, check that the folder you opened contains the path below and start a new chat. [VS Code skill guide](https://code.visualstudio.com/docs/agent-customization/agent-skills)

   ```text
   .github/skills/fabric-plan-ask-act/SKILL.md
   ```

3. Run Copilot where its tools can reach your Fabric deployment. For the Daily environment, use an approved workload connection or a signed-in Azure credential provider for the Plan's tenant. If using Azure CLI, run `az login --tenant <tenant-id> --allow-no-subscriptions` in the same environment as the agent. A read needs access to the Plan. A save also needs write access and an editable input measure.

   The skill guides the HTTP client through obtaining a delegated Power BI token and exchanging it for an item-scoped MWC token. Every Act request uses the artifact ID as its `x-ms-workload-resource-moniker`. Keep tokens in the credential provider or the host's secret input. The [skill file](.github/skills/fabric-plan-ask-act/SKILL.md) contains the exchange and request details.

4. Paste this prompt, substituting your own Plan link and sheet name.

   ```text
   /fabric-plan-ask-act Open <Fabric Plan URL>, sheet <sheet name>.
   Give me a summary of the saved figures. Chart the measures over time
   and show which markets account for the biggest movement.
   ```

## A planner's conversation

This example follows a recorded run on `actsheet`. Figures are historical and shown to two decimals. On your own run, use the opening values Copilot reads from your sheet. **“Save it” writes the reviewed changes to the Fabric Plan.** Use “discard this draft” to end a what-if instead.

| Stage | What you can say | What happened in the recorded run |
| --- | --- | --- |
| Ask | “How big is our October ’26 Quantity Forecast? Zoom in on US Electronics Premium, East and West.” | October opened at **308,075.00** across all products. US East Premium had **3,490.42** units and US West Premium had **3,500.60**. |
| Act | “We can take another thousand. Put 600 in East and 400 in West. Show me the draft.” | East rose to **4,090.42** and West to **3,900.60**. |
| Ask about the draft | “What does that do to the US total and the whole month?” | US October rose to **117,500.00**. Global October rose to **309,075.00**. |
| Commit | “Yep, save that lift. Reopen the sheet and read both cells back.” | Copilot applied the reviewed revision and checked both cells in a fresh saved read. The new all-period grand total was **4,773,896.23**. |
| Act again | “Actually, slide 250 from East to West. Same month and product. Does the US total stay flat?” | The preview showed **3,840.42 East** and **4,150.60 West**. US October still totaled **117,500.00**. |
| Commit again | “Perfect. Commit the transfer and check both sides.” | Both values persisted. The all-period grand total stayed at **4,773,896.23**, as expected for a transfer. |

Two later saves in the same run added **300** to Canada East and **200** to Canada West, then removed **100** from US West and added **50** to Canada West. The skill reopened the sheet after each save. Across all four commits, the net increase was **1,450 units**.

## Verify the final save in the Fabric visual

Refresh or reopen the same Plan and sheet. To reproduce the **final** checkpoint above, select **Quantity Forecast** under **2026 → Q4 → October**. Check the year header as well as the month, since October appears in multiple years.

1. Filter the product hierarchy to **Electronics → Premium**. Expand **North America → country → region → Electronics → Premium** and read the four detail cells.

   | Country → region | Opening units | Final saved units |
   | --- | ---: | ---: |
   | USA → US East | 3,490.42 | **3,840.42** |
   | USA → US West | 3,500.60 | **4,050.60** |
   | Canada → Canada East | 3,333.33 | **3,633.33** |
   | Canada → Canada West | 3,333.33 | **3,583.33** |

2. With **all geographies** and that product filter, the **All** row for October 2026 reads **21,357.69**. It includes Europe as well as North America.
3. Clear the product and geography filters. On the **All** row, October 2026 reads **309,525.00**, the 2026 subtotal reads **1,036,250.00**, and the all-period **Grand Total** reads **4,774,346.23**. For the grand total, include all sheet periods.

The independent check is **4,772,896.23 opening + 1,000 + 0 + 500 − 50 = 4,774,346.23 saved**. If your grid differs, give Copilot the visible measure, year, month and active filters and ask it to reopen that exact slice. Compare unrounded values before rounding to the visual's display precision.
