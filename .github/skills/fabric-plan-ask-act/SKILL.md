---
name: fabric-plan-ask-act
user-invocable: true
description: Explore Fabric planning-sheet data through Act, summarize and chart trends, comparisons, distributions and drivers, then translate follow-up planner requests into verified allocation drafts and explicitly authorized saves.
---

# Read and allocate Fabric plan data

Start with the planner's **artifact ID, sheet name, and question**. Read the requested slice, remember what the answer refers to, and use that context for “increase it,” “allocate it equally,” or “save it.” For a question about syntax or a request for a sample payload, return the mapping without opening an act.

**“Give me a summary” is a complete read request.** When the active Plan and sheet are identifiable, open the sheet, inspect its structure and populated values, and deliver a business overview in this turn. Resolve informal names against the available sheets. Carry the verified scope into follow-ups. Ask a focused question only when a missing or ambiguous target prevents a meaningful read after discovery.

## Start a read-and-allocate conversation

For a conversation that alternates questions, edits and saves, follow [Ask, act and commit across turns](#ask-act-and-commit-across-turns). Reopen after each confirmed save before answering from saved values or starting the next edit. Every input edit, save and verification requires the [related-measure impact chart and table](#required-impact-report-for-every-input-edit).

**Host setup.** Use a configured HTTP action, connector, or local client able to reach the trusted Fabric deployment. On every Act call, including discovery, retries and release, send `Authorization: MwcToken <token>` and `x-ms-workload-resource-moniker: {itemId}`. Take the workspace and artifact GUIDs from the Plan link or the active connection. An artifact-only request can reuse a known workspace. If the exchange needs a workspace and none is known, ask for the Plan link.

### Authenticate in GitHub Copilot or an external host

Choose the credential path available **where the HTTP client runs**.

- **Connected workload host.** If the connector already supplies a trusted Act base URL and an MWC credential scoped to this artifact, use them directly.
- **Copilot in VS Code or Remote Desktop.** Prefer a configured Azure credential provider that can acquire a delegated token for the signed-in user, the Plan's tenant and the Power BI audience. For an OAuth scope use `https://analysis.windows.net/powerbi/api/.default`. If the agent's terminal has an authenticated Azure CLI, use the example below. A GitHub Copilot sign-in alone supplies no evidence of an Azure session. If sign-in is required, direct the user to complete `az login --tenant <tenant-id> --allow-no-subscriptions` in that environment or sign in through the configured provider, then retry token acquisition. A remote or cloud agent needs a credential available in its own environment.
- **External client.** Accept an unexpired Power BI access token supplied through the host's secret input or an explicitly configured process environment variable such as `POWERBI_ACCESS_TOKEN`. Use it in the same exchange below. Keep tokens in memory and out of prompts, command output, logs, source files and archives.

**Daily Planning exchange.** The Power BI access token authorizes the exchange. The response's case-sensitive `Token` authorizes Act calls for the requested Plan. This PowerShell example assumes `$tenantId`, `$workspaceId` and `$itemId` have been resolved for the intended Plan. Run acquisition, exchange and Act calls inside the same client process so credentials never need to pass through chat.

```powershell
$workspaceId = ([guid]$workspaceId).ToString()
$itemId = ([guid]$itemId).ToString()
$tenantId = ([guid]$tenantId).ToString()
$powerBiToken = az account get-access-token --tenant $tenantId --resource https://analysis.windows.net/powerbi/api --query accessToken --output tsv --only-show-errors
if ($LASTEXITCODE -ne 0 -or [string]::IsNullOrWhiteSpace($powerBiToken)) {
    throw 'Power BI token acquisition failed. Check Azure sign-in, tenant and consent.'
}
# With a connector or external secret, supply $powerBiToken through that path
# and begin here using the resolved workspace and item GUIDs.
$body = @{
    type = '[Start] GetMWCTokenV2'
    workspaceObjectId = $workspaceId
    workloadType = 'Planning'
    artifacts = @(@{ artifactType = 'Planning'; artifactObjectId = $itemId })
    asyncId = [guid]::NewGuid().ToString()
    iframeId = [guid]::NewGuid().ToString()
} | ConvertTo-Json -Depth 4 -Compress
$exchange = Invoke-RestMethod -Method Post -MaximumRedirection 0 -ErrorAction Stop -Uri 'https://dailyapi.powerbi.com/metadata/v201606/generatemwctokenv2' -ContentType 'application/json' -Headers @{
    Authorization = "Bearer $powerBiToken"
    'x-ms-fabric-skill' = 'fabric-plan-skill'
} -Body $body
$workloadHost = [string]$exchange.TargetUriHost
if ([string]::IsNullOrWhiteSpace($exchange.Token) -or $workloadHost -notmatch '^(?:[a-z0-9-]+\.)+(?:pbidedicated\.windows\.net|analysis\.windows\.net)\z') {
    throw 'Daily Planning returned an incomplete credential or an unrecognized workload host.'
}
$capacityId = ([guid]$exchange.CapacityObjectId).ToString()
$actBase = "https://$workloadHost/webapi/capacities/$capacityId/workloads/Planning/PlanningProxy/Automatic/workspaces/$workspaceId/artifacts/$itemId/CoreAPI/v1/items/$itemId/act/"
$actHeaders = @{
    Authorization = "MwcToken $($exchange.Token)"
    'x-ms-workload-resource-moniker' = $itemId
}
```

For another deployment, use its configured exchange endpoint, trusted workload hosts and routing rules. On expiry, reacquire under the same tenant and user and exchange for the same artifact. On an ambiguous write outcome, follow [recovery](#recover-without-duplicating-a-change) before retrying a mutation. If tenant policy or Plan permissions deny access, surface the failed stage and service status.

### Open the requested sheet

1. **Resolve the named sheet.** Use an authorized sheet catalog when available. With Act alone, `POST /` on the supplied artifact. On `ACT_VISUAL_REQUIRED`, match the requested sheet against `details.sheets[].displayName`, then open the relevant `visuals[].visualId`. Verify `payload.itemId`, `payload.sheet.displayName`, and `payload.visualId` on success, including when create auto-selects the only visual. Release a mismatched draft. Ask for a choice only if a sheet name or a visual within the sheet is still ambiguous. Keep the resolved item, sheet, and visual together.
2. **Resolve the question.** Interpret “get me the data for US in ’26” against the actual schema and members. On a Country-by-Year sheet, select the matched country and year nodes at the requested grain. For an overview, select the most relevant populated measures, including native Power BI, calculated and input measures, and label each with its unit. For a singular operation such as “raise it,” resolve an ambiguous measure or destination before acting. Preserve null, zero, missing member, and unreadable value as distinct outcomes.
3. **Read the requested state.** Use `GET /{actId}/data/` on a fresh draft with `values=baseline` for current saved values, including read-only measures. Use the existing proposal with `values=draft` for its current state or `values=both` for baseline-to-draft comparisons. Keep a working proposal separate from a fresh saved read. Use `/preview/` for the changed-cell diff when reviewing edits. Follow [Explore the sheet with Act data](#explore-the-sheet-with-act-data).
4. **Carry the coordinate into the follow-up.** Retain the artifact ID, canonical sheet, visual ID, row and column, measure, unit, value state, and any open proposal's act ID and revision. “Increase it 10%” reuses an unambiguous target and issues a percent add on the current proposal base. Compare the step's `previousValue` with the value previously shown. Surface any change in baseline in the preview. Switching artifacts also switches the token context and moniker.

## Explore the sheet with Act data

Accept a Fabric Plan link plus sheet name or an artifact ID in a known workspace. Extract the workspace and Plan GUIDs from the link, resolve the authorized host through the workload connection, and verify the sheet and visual returned by create. Use the [data route contract](#data-route-contract) for all sheet reads, including read-only Power BI and formula measures. On a read-only request, use create → data (members where helpful) → release. An allocation or zero-amount probe is unnecessary.

**Discover the grid before choosing an analysis.** Use the resolved visual's schema, members and actual cell records. Field-well labels may be absent, incomplete or arranged differently from the examples. Begin a general saved summary with a bounded `GET /{actId}/data/?values=baseline&page=0&pageSize=500` without row, column, level or measure filters. This first page is for orientation. Inspect the returned dimension fields, paths, IDs, measure labels, types, value fields and subtotal flags. Use `/members/` on the relevant axis to resolve members as needed. A blank Values well can coexist with populated sheet inputs and formula columns. Include the measures represented in the grid. Read the remaining pages or complete targeted slices before reporting ranks, shares or absence of data.

### Select the analysis from the observed data

Work out what **one observation** represents in this visual. Identify its member paths on either axis, measure, unit, period or scenario if present, and whether it is a leaf or subtotal. Check populated values at more than one relevant coordinate when possible. An identifier can look numeric, a month name can repeat, a balance can be additive across accounts but not across dates, and a rate may have its own aggregation. Resolve these distinctions from metadata, returned values and business definitions. When aggregation is unclear, report the observed value or engine subtotal at its native grain.

For a general summary, select the question whose answer best explains the populated data. Prefer a material finding at the user's scope, one meaningful comparator or breakdown, and enough figures to verify it. Adapt these choices to any combination of axes or measure types:

| Evidence in the returned cells | Analysis it supports |
| --- | --- |
| One meaningful value or several measures at one intersection | Give a snapshot with a unit per measure. Explain a relationship only when its definition is known. |
| Comparable categories or hierarchy members | Rank like-for-like values. For an additive whole with a valid denominator, show shares; for a highlighted parent, drill into its actual children. For repeated labels or uneven-depth branches, use full paths and count each observation once. |
| Ordered periods with known coverage | Compare matched periods or describe a trend and turning points. Use the available time grain on either axis. Month-only members support a month-to-month comparison without a year assignment. Preserve gaps and keep distinct member IDs separate. |
| Comparable scenarios, targets or benchmarks | Show the variance at matched coordinates. When disjoint contributions reconcile to the parent change, identify drivers and offsets. |
| Many comparable observations, or two measures paired at the same grain | Examine spread, concentration or outliers; use paired analysis when the relationship is meaningful. Check coverage and units before interpreting the pattern. |
| Status, boolean, select or text values | Report meaningful states, recurring themes or exceptions grounded in returned records. A count or percentage needs a defined business entity and denominator; repeated grid cells can represent the same entity. |
| Sparse data, a single axis, no time field, or missing comparators | Answer the part supported by the observations, label coverage where it affects the conclusion, and narrow the claim. An unavailable comparison need not prevent a useful summary. |

Combine the applicable analyses when each adds a distinct finding. Use discovered IDs and paths for selectors. For measures represented as visual columns, omit column filters or use their own discovered column IDs. Keep discovery details internal and lead with what the numbers or states mean for the planner.

**Check an apparently empty or wrong-period result before interpreting it.**

1. Verify the returned artifact, sheet and visual. For a general summary, use the period actually displayed or returned. A year mentioned in an earlier turn or a sheet caption is context; do not inject it as a selector unless a member or verified filter supports it. Where a caption, date key and month-only axis disagree, keep the month-level findings and identify which year attribution remains unresolved.
2. Check the requested value state and fields. For saved values, inspect `baseline_value` or `baseline_text` according to the returned type. Verify page coverage and distinguish zero records, present-but-null cells, numeric zeros, boolean false, and unavailable or errored measures. Check a detail cell and its parent if those levels exist. If a filter excluded visual-column measures, read those separately using the [data route contract](#data-route-contract).
3. When the supplied grid visibly contains numbers but Act returns blanks, remove speculative selectors and cross-check one recognizable coordinate in both sources (same visual, measure, member, period and state). If the discrepancy persists, give the useful findings from each source separately. Label screenshot figures as rounded displayed values and identify the specific saved value that Act could not verify. Never promote displayed values to a verified saved baseline for a write. If only part of the grid is visible, restrict rankings and comparisons to that portion. Where neither source provides usable amounts, explain the missing input briefly.

### Default views for a sheet summary

On each fresh summary, discover the current measures again, even when the sheet name is familiar. Start with the schema and include additional measure IDs found in the returned cells. Use names to identify the business metric, scenario, unit and period basis where possible. For example, “Sales Qty” suggests volume, “Gross Margin %” suggests a rate, and “Budget Units” suggests a quantity target. Check those readings against any available definition, format, formula, aggregation and populated coordinates. A numeric input type alone establishes neither currency nor scenario. Preserve the sheet label when meaning is uncertain and continue with the comparisons the evidence supports.

Group the resulting series around business questions. Pair actual, budget and forecast for the same metric when confirmed. Compare revenue and cost when their definitions and units align, and give rates their own scale. For cumulative or snapshot measures, use the appropriate period-end value or engine subtotal. Read text and status measures as categories and show a count by state only at a known entity grain. Base each chart on populated observations at its displayed grain, and call out a measure populated only elsewhere in the sheet.

**Show how the measures move together.** For a general summary, include every populated numeric measure in the comparison view unless the planner narrows the scope. Discover measures from the returned cells, including input and formula measures. Align them by member path, period, filters and value state on the same Act revision. Use the sheet's aggregation for each measure. Preserve gaps in individual series and identify measures with no populated values in scope.

| Question and evidence | Default output |
| --- | --- |
| “How are we doing?” with multiple periods | Render all measures against the same ordered periods. Use directly labeled lines on one axis when the units and magnitudes make both legible. For mixed units, very different magnitudes, or many measures, use aligned small multiples with a shared time axis and a labeled scale for each panel. In text-only chat, use a period-by-measure table. Call out where measures moved together or diverged and give values for that period. |
| “How's forecast tracking against actuals?” | When the measure definitions or the planner establish Actual and Forecast for the same metric and unit, overlay the two series. On overlapping populated periods report actual minus forecast and, for a positive forecast, that gap divided by forecast. Label future forecast-only periods. If the grid exposes generic **Forecast** and **Net Revenue** with an unspecified forecast unit, show both under their sheet names in aligned panels. State what the forecast represents only when the definition is known. |
| “How do units and revenue move together?” | Plot the two native series in aligned panels. If relative growth is the question, an indexed chart can set each series to 100 in the same labeled period where both have positive values. Supply the original values and units alongside the index. Revenue per unit is meaningful when revenue and quantity cover the same sales and quantity is positive. Use aggregate revenue divided by aggregate quantity. |
| “Same thing by region” or “which products look different?” | Carry forward the measures and period. Compare sibling members at one hierarchy level, in the same order across measures. Use grouped dots for compatible units or aligned panels for different units. A member-by-measure table works for a short breakdown. With both time and members, facet the trends by the requested member or show period change per member. Name the member where the measures tell different stories and give the supporting pair. |

Choose the breakdown from the sheet and the question. On a broad summary, add a region, product or other member view when it explains a material difference in the trends. With a single period or no time axis, start with the member comparison. If the grid has just one intersection, show the measures side by side with their units.

For “summarize this sheet” or “how are we doing?”, consider the five views below. Include each view that answers a distinct question and has sufficient evidence in the requested slice. Omit inapplicable views from an ordinary summary. For a specific lookup or analysis request, answer it directly. An explicit request for all toolkits expands the scope to all supported analyses in the routing table below.

| Default view | When to include it | What to show |
| --- | --- | --- |
| Comparison | When a calendar or fiscal hierarchy is present, look for two periods with matching coverage. With another meaningful comparator, such as a named scenario, use it when relevant. | Both values, the signed difference, and percent change when defined. Compare Jan–Oct with Jan–Oct if the latest year is partial. |
| Time trend | A date axis has enough ordered observations to show a trajectory. Use the time grain that answers the question. | A compact line or sparkline with dates, units and gaps. A single period supports a point value; two comparable periods usually need only the comparison. |
| Attribution | A change or variance can be reconciled across disjoint members of an additive measure. | Which members contributed most to the **change**, including offsets. Show signed amounts and the comparison period. |
| Composition | A meaningful parent total and comparable, non-overlapping members are available. | Each leading member's amount and **share of the total** for the selected period. Use the complete parent as the denominator. |
| Drill-through | A highlighted parent has a lower hierarchy level that helps explain the finding. | Read and show its immediate children with the same measure, filters and period. Label the path so “go one level deeper” has a clear referent. |

Lead with the most useful supported finding. Quantify it when the data supports a meaningful number. Use a short table for comparisons, a sentence for a scalar, or a concise account of exceptions for qualitative data. State the scope, units, value state and period coverage where applicable. Calculate at full precision and round for display.

Finish with the finding and its business implication when supported. A specific next drill can be mentioned after the answer if it helps explain a finding. Run the other toolkits on demand, including price-volume-mix, statistical outliers, correlation, sensitivity, detailed calculation trace and automated insight discovery, and identify any missing inputs then.

### Resolve informal follow-ups

Carry forward the item, sheet, visual, measure, member paths, filters, comparison periods, grain and value state. Also retain the result the planner just saw, including ranked member IDs, the ranking metric and the denominator used for a share. Change only what the next question changes. Show the resolved scope briefly in the answer or table title. Treat “gimme,” “present me,” “ok so” and dictated fillers as ordinary requests to read when the rest of the sentence asks for figures.

| Follow-up in chat | How to answer |
| --- | --- |
| “Right, same two, now the forcast. Same year. Is the ranking still the same?” | After a France/Germany revenue comparison, keep both countries and the year. Resolve the typo to the discovered Forecast measure, read both values and rank them again. Say whether the order changed. |
| “Of those top 3, take the biggest one and go one level deeper.” | Select the first actual member in the preceding ranking, even if an “Other” row is larger. Keep the ranking's measure and period, read that member's immediate children, and use its subtotal as the denominator for their shares. If first place was tied, name the tied members and ask which to open. |
| “OK so North America then — who's behind that change, Canada or the States? Keep the same dates.” | Carry forward both comparison periods and the measure. Resolve the country aliases under North America. Calculate each country's signed change and reconcile their contributions to the North America change. “Behind that change” asks about movement between periods. |
| “Hang on, Feb looks soft. Did Feb dip vs Jan in the other years too?” | Keep the measure and geography. Pair January with February **within each year** that has both months. Show the two values and the signed change by year. |
| “Qtr on qtr for the US of A, rev only, ’25. Which quarter swung the most?” | For Q1, read the preceding year's Q4 if available. Rank quarters by the absolute size of the change and report its sign. If the largest swing wholly within the year differs, identify both comparisons. If percentage change picks a different winner, give its rate and label the basis. |
| “UK n v UK s, q1 '26 net rev” or “how much of EU's rev is the UK?” | Match fragments against discovered measures, periods and sibling paths. Name the resolved members in the answer. If “EU” could mean either Europe or European Union membership, label any Europe-based result explicitly and ask which grouping is intended when that changes the answer. |

For “last ten months,” use ten calendar months ending with the latest in scope and show any gaps. For a drill from Canada to its regions on Continent → Country → RegionName, a 2025 read could use `row=North%20America&row=Canada&rowLevel=3&column=2025&columnLevel=1`. Read siblings under a common parent or on the same act and revision. Release a completed read-only act. Keep an active what-if draft the planner still wants. If the next request is “raise that one,” resolve the earlier member, verify its current baseline and follow the draft and save rules.

### Choose a chart, a table or a short answer

Honor an explicit format first. “No chart this time” applies to that turn. “Show me” alone leaves the format open. Use the following choices for the current question, including follow-ups.

| What the planner wants | What to present |
| --- | --- |
| “Just tell me the Forecast and rev there.” | For one intersection, give the labeled values and units in a sentence. If Forecast is blank and Net Revenue has a value, say “Forecast is blank” and report the revenue. Preserve numeric zero as zero. |
| “Who wins and by how much?”, “show the actual numbers,” or “show the denominator too” | Use a compact table for exact pairs, small splits or a reconciliation. Name the comparator for a relative gap. For a share, show the numerator and parent total. For a reconciliation, include the residual. A two-member split usually fits in two rows. |
| “Last 10 mths in order, pls. Call out the low.” | Show a chronological line when the shape matters and a month/value table when the prompt asks for the sequence or exact values. Label the trough and its period. A question about a particular January-to-February change across years works well as a paired table. |
| “Who moved the needle?” or “Top 3 + everybody else.” | For growth drivers, show signed contributions or a waterfall from opening to closing total. For mix, compute “Other” from the remaining disjoint members. Choose the visual based on whether the planner wants rank, concentration or a change in mix. |

When both formats help, build them from the same verified slice and label each chart's measure, units and period. For “show the actual numbers,” a heatmap with legible values in every cell can serve as the table. If the chart rounds or abbreviates figures the planner needs at full precision, put those figures in the text or a compact table. In text-only chat, a labeled sparkline plus the values can convey a trend. A focused follow-up can end after its answer.

**Rerunning a sequence of analysis prompts in chat.** For “rerun these on the sheet,” take a fresh saved baseline unless the planner specifies a particular snapshot or draft. Read all pages needed at a consistent revision. Recalculate the answers in order, resolving “same two” or “that top category” from the new results. If only a previously captured snapshot is available, identify its retrieval time. Open the response with the sheet, read state, and as-of time. Then pair each original prompt with its answer and place any rendered chart directly beneath the answer it supports. For a read-only sequence, a single snapshot can serve all questions that use the same state.

### Match the chart to the planning question

For a visual request, **render the chart** when the host can display it. Choose the mark that lets the planner see the answer most easily. For a broad summary, lead with the strongest finding. Add a complementary view when it answers a second question, such as *where growth came from* after showing *when it occurred*. A request for a specific chart or a table-only answer takes precedence.

| What the planner says | Chart and how to read it |
| --- | --- |
| “How many regions get us to 80%?” | **Pareto chart** with descending member amounts and a cumulative-share line on a labeled 0–100% scale. Mark the threshold and the first member crossing it. Compute the count on the full ranking before grouping any tail as Other. A compact composition panel can show the largest share and the count needed to reach 80%. |
| “Where does our mix sit? Has it shifted?” | Use a **treemap** for a nonnegative, additive hierarchy when parent and child areas both matter. A **donut** works for a few clearly different shares of one whole. Use a **100% stacked chart** for mix across comparable periods, keeping member order and colors stable. For close shares, use a ranked dot plot or a share table with in-cell bars so the difference is legible. |
| “Walk me from last year's total to this year's.” | Use a **waterfall** anchored at the opening and closing totals. If a large opening balance makes the contributions hard to see, show both totals in the accompanying table and use a waterfall starting at zero labeled “cumulative change from baseline.” Float signed contributions, retain material offsets, and report the residual using unrounded values. When all member changes are zero, state that result directly. |
| “How far apart are the two years for each region? Which are on target?” | Use a **dumbbell chart** for paired values per member, or a **slope chart** for a few members whose rank changed. Use a **bullet chart** for achieved versus target when the data identifies a real target. Label both endpoints or the target marker in the measure's units. |
| “Is February always soft? Does that happen in every region?” | Use a **heatmap** with years by calendar month for recurrence, or regions by month for localized weakness. Use one comparable color scale, with a distinct missing-cell treatment. Use **small multiples** with shared axes when readers need to compare trajectories. Mark partial years and gaps. |
| “Are these markets tightly grouped? Who looks unusual?” | Use a **box-and-whisker plot with individual dots** for comparable members. Label the median, IQR and sample size, define the whiskers and identify any flagged points. With very few members, use a labeled **strip plot**. Use a **histogram** for many comparable detail values, labeling the bins, counts and excluded blanks. |
| “Does Forecast track revenue? Who breaks the pattern?” | Use a **scatterplot** with one point per matched member or period and each axis in its own units. Label the points that explain the finding. A meaningful reference line needs a defined relationship and compatible scales. |
| “Which assumption has the most impact?” | Use a **tornado chart** when comparable low/high scenarios vary one input at a time against a common baseline. For two varied inputs with computed outcomes at each combination, use a **sensitivity heatmap**. Label assumptions, output units and scenario state. |

For a concentration or distribution panel, choose the summary statistics the question calls for. K80 is the smallest count of ranked members reaching 80% of the total. HHI on the 0–10,000 scale is the sum of squared percentage shares. Both require a positive total and nonnegative, disjoint contributions. IQR is Q3 minus Q1. MAD is the median absolute deviation from the median. If MAD is zero, a MAD-based standardized score is undefined. Report a threshold or anomaly only when its inputs and rule are established.

**Make the finding visible at chat size.** Title the visual with what happened and use the subtitle for measure, period, units and baseline or draft. Emphasize the member, turning point or threshold named in the answer with one accent and a direct label. Use a restrained neutral for context, a diverging scale centered at zero for signed changes, and a sequential scale for magnitude. Use position, labels or symbols as well as color. Align comparable panels, use consistent precision, and leave room for member names. On a narrow display, stack the panels. Put exact figures in an adjacent compact table when the planner needs to reconcile or copy them.

### Choose the analysis from the planner's question

| Planner asks | Read and calculation | Suggested chat output |
| --- | --- | --- |
| “How does this compare with last year, plan or benchmark?” | Match row, measure definition, units and calendar coverage across the two series. Identify whether baseline means the Act snapshot or a named business baseline. Compute signed difference and percent versus the comparator. A zero comparator makes percent change undefined. | Table with both values, difference and percent. Use signed variance bars for several members. |
| “Show the monthly trend. When did it turn? Is that seasonal?” | Read one time depth per series, sort by the visual calendar, keep repeated month names tied to year, and check missing periods. Compare like periods, describe direction and reversals. For seasonality, compare recurring positions across enough complete cycles. | Line chart with gaps and a short period table. Identify peak, trough or reversal with values. Mark a partial quarter/year. |
| “Why did we miss? Which regions explain the gap?” | Compare disjoint sibling contributions for the same additive metric. Rank signed child changes by magnitude, show offsets and reconcile to the parent change with a residual. A zero net change can still hide large offsetting movements. Describe observable contributions; label any proposed causal explanation as a hypothesis. | Ranked contribution table or waterfall with parent change, major contributors and remainder. |
| “Was the revenue change price, volume or mix?” | Require comparable item-level quantity and revenue or unit price for two periods. One reproducible convention uses total units Q, item unit shares s and prices p: volume = (Q1−Q0) Σ(s0 p0), mix = Q1 Σ((s1−s0) p0), price = Q1 Σ(s1 (p1−p0)). State the convention. Separate new/discontinued items or unresolved prices, then reconcile all components to revenue change. Use ordinary contribution analysis if the sheet lacks quantities or comparable prices. | Price/volume/mix bridge and residual, with units and period definitions. |
| “What makes up the total? Which products account for 80%?” | Read one mutually exclusive member grain, rank amounts, compute shares of the complete parent and cumulative share. For a conventional Pareto use nonnegative contributions and a positive total; explain how returns or negatives are treated. | Ranked bars plus cumulative share; show top members, threshold crossing and Other. |
| “What's the spread? Which markets look unusual?” | Use comparable observations, give sample size, missing count, median and quartiles. State the outlier rule, e.g. outside Q1−1.5×IQR or Q3+1.5×IQR. With few points or zero spread, give descriptive ranks and avoid a strong anomaly claim. | Distribution or box plot and flagged-member table with observed value and comparison band. |
| “Do units and revenue move together? Where do they diverge?” | Join paired numeric measures on the same member and period keys. Exclude missing pairs, retain real zeros and report paired count and grain. Calculate correlation only with adequate variation in both series. Check whether a shared time trend or mixed member levels explains the association. | Scatterplot and a short table of divergent pairs. State the coefficient, method and limits of interpretation. |
| “What if the driver rose 5%? How sensitive is Forecast?” | For a simple stated assumption, show a labeled arithmetic simulation. For engine-calculated impacts on related measures, use an isolated what-if draft for each alternative, verify comparable baselines, then read `values=both` at the outcome coordinates. Check whether the model actually propagates the driver. Keep alternatives distinct from saved results. | Scenario table with driver, baseline, simulated outcome and delta. Use a sensitivity line or bars. Apply only under the existing save rules. |
| “Drill into Europe. Show me how you got that number.” | Descend the selected subtree one level at a time, fixing the opposite axis and measure. Reconcile additive children to the selected parent. Preserve filter paths, value state, snapshot time if known, revision, units, formula used in the answer and traceable source cells. The data route supplies grid coordinates and values; upstream model lineage, refresh time or DAX definitions require additional evidence. | Breadcrumb and exact child table. For explainability show the calculation with its source values. |
| “Anything I should look at?” | Screen comparable periods and siblings for material changes, concentration, unusual spread, reversals or coverage gaps. Rank by quantified impact and strength of evidence. Call data stale only when a verified refresh timestamp or agreed expected cadence supports it. | Two or three findings with magnitudes, comparison and the drill-down that would test each. |

If a question combines families, choose the query grain once and reuse its data. For “why did Q3 fall and which products drove it?”, lead with the change, then its reconciled contributors. For further detail read just the relevant subtree. For a request covering all topics, reuse comparable slices and label unsupported analyses explicitly. Never substitute Forecast for Actuals, Net Revenue for unit price, or the open time of an Act for the model's last refresh.

### Example conversation

The following values are illustrative. Substitute the actual service results and revision in a real conversation.

| Planner | Agent action and answer |
| --- | --- |
| “Artifact ID `<artifact-guid>`, sheet Revenue Plan. Get me USA Revenue for 2026.” | Resolve the named sheet, USA, 2026, and Revenue. If the reader returns 1,000, answer “Revenue Plan · USA · 2026 — current Revenue is 1,000.” |
| “Increase it by 10% and spread it equally.” | On a clean proposal, append `add` with `amount: 10`, `unit: "percent"`, and `distribution: "Equal"`. If the draft starts at 1,000 and returns 1,100, show “USA 2026 Revenue would rise from 1,000 to 1,100,” with the actual allocation result and changed leaves. |
| “Save it.” | Apply the exact reviewed revision, verify read-back, release, and report the verified value. For “ignore this proposal,” release the draft without applying. |

For endpoint signatures, response fields, preview decoding, HTTP errors, and tool bindings, use the [Item Act API contract](#item-act-api-contract) at the end of this file.

Before choosing an endpoint, resolve [whether the planner wants to explore, save, hold, or discard](#decide-whether-the-planner-wants-to-save). An imperative such as “increase USA by 10%” specifies a draft edit. Apply a checked preview when the planner confirms that revision or has explicitly authorized saving each matching prompt in a [bounded sequence](#bind-the-save-to-the-review).

## Read the request as a planning instruction

Identify these facts in any word order. Resolve them from the request, established conversation, selected cell, and actual visual schema. Keep these facts internal. Only API fields from the documented grammar go on the wire.

| Fact | What to resolve |
| --- | --- |
| Destination | Item, visual, editable measure, row path, column path. “For USA” names a member. “Across all countries” may name a total. An omitted country does not imply the grand total. |
| Value change | Is the number a change **by** an amount, a final value **of** an amount, or a value taken **from** a source? Is the unit an absolute measure unit or a percentage of the current cell? |
| Grain and scope | One parent total, one leaf, each of several members, or a matched set of source and destination leaves. Preserve qualifiers such as “each,” “combined,” “only,” and “except.” |
| Spread | If a parent is being edited, how should the engine spread it to its leaves? Resolve any reference row, column, measure, or trend axis independently of the destination. |
| Source of numbers | For a copy or derived target, identify the source measure, row, period, value state, and mapping grain. For a weight, only the reference selector is needed. |
| Stage | A what-if, preview, or proposed edit stays in the draft. “Remove step two,” “discard this proposal,” and “apply what you showed me” refer to the draft lifecycle. |

Use ordinary paraphrases, including “bump,” “trim,” “bring up to,” “phase,” “carry forward,” and “use the same mix.” A verb alone is insufficient. In “increase revenue **to** 10 million,” the endpoint determines the operation. In “spread a 10% increase **by units sold**,” the percentage controls the target and units sold controls the split.

For an unfamiliar phrasing, work out what must be true after the edit. Identify the cells that may change, the values they should reach, anything that must stay fixed, and whether the request compares alternatives. Route to a documented step when it expresses that outcome. When several steps or source reads are needed, use the [planning cases below](#planning-cases-that-need-more-than-one-direct-edit). If the outcome cannot be expressed or checked with the available data and API, explain the specific missing piece.

## Match the planner's words to the visual

The planner can speak naturally. The agent interprets the wording. The API receives the exact labels or IDs the visual returned. Apply this rule equally to destination members, source members, target measures, and weight measures. Use the following procedure for each clause, including referrals such as “do the same for Canada.”

1. **Identify what each phrase describes.** In “bump U S of A rev in quarter one of twenty-six by ten percent, by units sold,” identify country, destination measure, quarter, year, amount, and weight measure. Use syntax to separate “in ’26” (period), “by 26” (change), and “to 26” (target). Preserve negation, exceptions, and business qualifiers such as *net*, *gross*, *actual*, *budget*, *local currency*, and *fiscal*.
2. **Find the real choices.** Read the visual's row and column dimensions to locate each concept on its actual axis. Get candidate measures from `schema.measures`. Get candidate members from `GET /{actId}/members/` at the root or under a resolved parent. Read the returned sibling list. For deeper paths, descend by discovered `parentId` or exact parent labels. If the planner omits an ancestor, search the relevant branches or use a clearly established parent selection. A match in the first branch visited is insufficient when another branch could fit. The reference provides hierarchy traversal. Fuzzy search and synonym interpretation belong to the agent.
3. **Compare within the right candidate set.** First try the displayed label and a normalized comparison (case, spaces, punctuation, apostrophes, accents, dictated letters). Then consider recognized aliases, abbreviations, number words, word order, transposed or missing letters, and plausible speech-to-text substitutions. An established business glossary or the planner's earlier correction can disambiguate a local term. Preserve the original labels and IDs throughout. Normalizing two distinct labels to the same text leaves two candidates.
4. **Choose by meaning and context.** Proceed when one discovered candidate clearly fits the wording, parent, grain, time basis, role, and relevant qualifiers, even if nothing matches verbatim. A distinctive typo plus a matching dimension is often sufficient. A short fragment, sound-alike, or vague business term alone is weak evidence. A single available measure can still be the wrong concept. Resolve the intended measure first, then check editability for a destination. A read-only exact match must not silently redirect a write to a similarly named editable measure.
5. **Use IDs and show the interpretation.** Send the returned member IDs or exact full paths and the resolved measure ID or unique label. In the preview use canonical display names, including relevant parents. Make consequential inferences visible, for example “I interpreted ‘top line’ as Net Revenue using your Sales Plan terminology.” A clear match needs no separate spelling confirmation.
6. **If unresolved, ask in the current chat.** For competing candidates, show the smallest set of plausible **actual** labels, with parent paths or measure qualifiers that distinguish them. For a weak near-match, ask “Did you mean …?” For zero plausible matches, say which dimension, parent, or measure list was checked and ask for an identifying detail. There is no need to suggest an unrelated nearest spelling. Keep the other resolved details and the draft revision. Once answered, bind the selected ID, and continue the pending clause in sequence.

### Name and period examples

Read each row against its stated candidate context. The examples teach matching patterns and do not define global synonyms.

| Planner wording | Evidence in this visual | Resolution |
| --- | --- | --- |
| “United States,” “U.S.,” “US of A,” “U S A,” “United Stats” | Country members include `USA` and no competing US entity fits. | Use the discovered `USA` member. If the visual spells it `United States of America`, use that label or its ID. |
| “Cannda,” “Canda,” “Can-a-da” | `Canada` is a clear country match. | Use Canada and carry it into the preview under its real name. |
| “CA” | Country is explicitly requested and Canada is identified by that code in context. Elsewhere `California` is also addressable as a state. | For “country CA,” use the resolved country. For bare “CA” where either grain fits, ask “Canada, or USA → California?” |
| “Georgia,” “Springfeld” | Georgia is both a country and a US state, or Springfield occurs beneath several states. | Use the explicit parent if given. Otherwise show the matching paths. For “USA, Illinois, Springfeld,” use the confirmed Illinois child. |
| “bike rev in the States” | Rows are Country → Product, with `USA → Bikes`. “rev” resolves to Revenue. | Reorder the spoken terms into the displayed hierarchy. Inspect USA's children to ground `Bikes`. |
| “enterprise,” “ent.” | Segment has `Enterprise` and `Enterprise Plus`. | The complete name “enterprise” can identify the exact member. For “ent.” with no established selection or alias, ask which segment. |
| “rev,” “reveneu,” “reven you” | Revenue is the only plausible measure and the clause asks for money. | Use Revenue. If the same phrase fits both `Gross Revenue` and `Net Revenue`, use an established selection or ask which one. |
| “top line,” “turnover,” “sales” | A business glossary may map the phrase to `Net Revenue`. Other plans distinguish `Sales Amount`, `Sales Volume`, and `Revenue`. | Use a grounded meaning. For “increase sales” with amount and volume both plausible, offer the actual measure names. |
| “unitz sold,” “head count,” “HC” | The weighting phrase and schema support `Units Sold` or `Headcount`. | Bind the resolved measure inside `byWeight.measure`. If both `Units Sold` and `Units Shipped` fit “units,” ask which driver. |
| “local net rev,” “gross margin percent” | Measures include `Net Revenue (LC)` and `Net Revenue (USD)`, or `Gross Margin Amount` and `Gross Margin %`. | Preserve currency and amount-versus-rate qualifiers. An exact selected unit or glossary can resolve the abbreviation. |
| “Estados Unidos,” “México,” “Quebec” | The geography, language, and available members support `USA`, `Mexico`, or `Québec`. | Recognize translations and accent variants when the intended entity is clear. Return the visual's label. |
| “product oh oh seven,” “SKU AB fifteen” | Sibling product codes may include `007`, `7`, `AB-15`, or `AB-50`. | Retain meaningful leading zeros and digits. When a transcription leaves two real codes plausible, offer the actual choices. Apply the same care to “fifteen” versus “fifty” in change amounts. |
| “’26,” “in 26,” “twenty-six,” “twenty twenty-six” | The Year level contains `2025`, `2026`, `2027` and the term occupies a year slot. | Bind the discovered `2026`. If both 1926 and 2026 fit, or fiscal and calendar year remain plausible, ask for the intended year or basis. |
| “quarter one,” “first quarter,” “Q one,” “cue one,” “1st qtr” | Under the resolved year the visual lists `Q1`. | Bind that year's Q1 ID. Apply the ordinal pattern to second/Q2, third/Q3, fourth/Q4, using whatever labels the visual displays. |
| “Q2 ’26,” “second quarter of twenty-six,” “26 Q two” | Columns are Year → Quarter with `2026 → Q2`. | Bind the same complete path for all three word orders. Bare “second quarter” needs an established year when several are available. |
| “Feb twenty-six,” “first half of FY26” | The hierarchy can have months below quarters, or half-years below fiscal years. | Walk to the actual February or H1 member. A requested half-year with no H1 node needs a supported grouping and split across the real periods. Avoid treating H1 as Q1. |
| “last quarter,” “same quarter last year,” “FY twenty-six” | A target or selected period and a known fiscal/calendar hierarchy establish the anchor. | From calendar Q1 2026, the preceding quarter is Q4 2025 and the same quarter last year is Q1 2025. For fiscal periods use the plan's calendar and labels. Ask when the anchor is unclear. |
| “raise us by ten,” “raise US revenue by ten” | In dictated text `us` may be a pronoun. The second phrase supplies a geographic cue when addressing country revenue. | Use the surrounding sentence and selected context. If the first phrase could refer to the team or a country, clarify the destination. |

**When a member is absent.** Suppose Country lists Canada, Mexico, and USA. For “Canda,” the Country context and spelling support Canada directly. For “Congo,” none of those members fits. Ask “I couldn't find Congo under Country on this visual. Is it listed under a different name or region?” If the relevant branch instead lists both `Republic of the Congo` and `Democratic Republic of the Congo`, offer those two actual choices.

**When one word in a long prompt is ambiguous.** For “Raise US rev in Q one ’26 by 10%, then cut CA by 5%,” keep the resolved Revenue, year, quarter, changes, and order. If CA could be either Canada or California, ask only “For the 5% cut, do you mean Canada or USA → California?” If the first step was already drafted, append only the clarified second step. Never skip an unresolved intermediate clause and run a dependent later one.

**When several words are ambiguous.** Resolve what discovery and context can settle first. Then bundle only the outstanding choices in one short chat turn. For example, if those are the returned labels, ask “For the 2026 increase, which location (Canada or USA → California), revenue measure (Gross Revenue or Net Revenue), and weight (Units Sold or Units Shipped) should I use?” If the planner supplied a missing unit explicitly in a shared phrase such as “all changes in percent,” carry it forward. If a new clause says only “cut by ten” and an absolute or percent cut would both be reasonable in context, ask which unit applies.

## Choose the operation

In these examples the destination is USA / 2026 / Revenue unless the prompt changes it. Each row shows the operation fields of a step.

| Planner language | Operation fields or action |
| --- | --- |
| “Add 50,000,” “give USA another 50k,” “raise the total by $50,000” | `"op":"add","amount":50000,"unit":"absolute"` |
| “Increase by 10%,” “a ten percent uplift,” “mark it up a tenth of its current value” | `"op":"add","amount":10,"unit":"percent"` |
| “Take 20k off,” “cut revenue by 20,000,” “bring it down by $20k” | `"op":"subtract","amount":20000,"unit":"absolute"` |
| “Reduce by 8%,” “an eight percent haircut,” “trim 8 percent from the current plan” | `"op":"subtract","amount":8,"unit":"percent"` |
| “Set it to 750k,” “revise the target to 750,000,” “cap it **at exactly** 750,000 regardless of current value” | `"op":"set","amount":750000`. An ordinary cap or floor is conditional and requires a known current value. |
| “Zero out revenue,” “set the plan to zero” | `"op":"set","amount":0`. Zero is a numeric target. |
| “Restore the measure default,” “remove the override and go back to default” | `"op":"reset"`. Omit amount and unit. At a parent this restores the cell and descendants. The read-back default can be null. |
| “Double it,” “halve it,” “take it to 90% of its current value” | Respectively add 100%, subtract 50%, subtract 10%. Each phrase explicitly defines its base as the current value. |
| “Set margin to 10%,” “increase margin by 2 percentage points” | Resolve how the editable rate is stored. For a fractional rate these are `set 0.10` and absolute `add 0.02`. For a 0–100 scale they are `set 10` and absolute `add 2`. Ask if the scale cannot be established. |
| “Delete the value,” “clear USA,” “wipe the entry” | Use context. “Clear the override” means reset. “Make it zero” means set zero. If unclear, ask which outcome is intended. The contract has no cell-delete or explicit set-null operation. |
| “Undo my last draft change,” “delete the second instruction” | Inspect the stored steps and remove the matching draft step(s). A single business instruction may span several steps. See **Revise, apply, and release**. |
| “Undo yesterday's applied change” | Releasing an act cannot reverse persisted writes. A compensating edit requires the intended prior values and scope, a fresh draft, and review of intervening changes. Reset means the measure default. |

Normalize “1.2 million” to `1200000` only after establishing the underlying unit. A currency symbol identifies a unit, while a display abbreviation can be a scale. Never invent currency conversions. For a reduction, send a positive magnitude with `subtract`. Use signed values when explicitly requested as final targets. Clarify inconsistent wording such as “reduce by minus ten” if its intended direction is unresolved.

Absolute is the API default when the payload omits the unit. Resolve the planner's intended unit before constructing the payload. For “raise USA and Canada by five and ten percent respectively,” send two explicit percent steps. A percentage amount of `10` means 10%. The engine uses the current dry-run value, treats null as zero for addition and subtraction, and applies measure precision. Two successive 10% increases on 100 yield 121. A percentage increase on a null base gives a numeric target of zero. For “grow by 10% over last year's actuals,” the base is a separate source. Resolve that amount, calculate the target, and use `set`.

## Choose the distribution

A distribution answers **how to spread a parent edit**. The step still needs a target operation and, except for reset, an amount. The examples below use a confirmed country-on-rows, year-on-columns visual. Bind references to the actual axes when a visual uses a different layout.

| Planner language | Value of `distribution` | What to resolve |
| --- | --- | --- |
| “Raise USA revenue 10%” with no split specified, or “use the normal allocation” | Omit the field | Allow the measure's engine default. |
| “Equally,” “even split across the leaves,” “give every leaf the same share” | `"Equal"` | Equal applies at leaf grain. Equal shares per region or quarter can differ from equal shares per leaf. |
| “Keep the existing revenue mix,” “pro rata to each leaf's current revenue,” “preserve our current shares” | `"SelfWeight"` | Current target measure and target slice provide the weights. “Proportionally” with an unresolved basis may need clarification. |
| “Weight by Units,” “spread according to Headcount,” “use units sold as the driver” | `{"byWeight":{"measure":"Units"}}` | Use the actual reference measure label or ID in the destination column. Keep Revenue as the allocate call's measure. |
| “Use last year's revenue mix,” “phase by 2025 revenue,” “use the same measure's Q1 profile” | `{"byWeight":{"column":["2025"]}}` | Resolve the full reference column. For Q1 under 2025 use `["2025","Q1"]` if that is the displayed path. A discovered `columnId` can replace the path. |
| “Use Canada's mix,” “weight USA by the Canadian revenue split” | `{"byWeight":{"row":["Canada"]}}` | Use the reference row with the target measure. A discovered `rowId` can replace the path. |
| “Use Canada's unit-sales mix” | `{"byWeight":{"row":["Canada"],"measure":"Units"}}` | Resolve both the row and reference measure. |
| “Reach 1.2M, with each successive period growing 5%” | `{"byTrend":{"percentage":5,"dimension":"column"}}` | The percentage describes successive children. Use `"row"` when the named sequence runs down rows. |
| “Reach 1.2M, stepping up 100 units per successive row” | `{"byTrendValue":{"value":100,"dimension":"row"}}` | The increment is absolute. Use `"column"` for successive children along columns. |

For trends, confirm the intended child sequence using the visual hierarchy and tree order, especially for non-time dimensions. A trend percentage or increment alone does not specify a parent total. “Keep the annual total and rephase it” can be drafted as a `set` to the known current total with the requested distribution. Inspect the child diff to determine whether a same-total edit actually redistributed values.

A leaf reports `Direct` and ignores distribution. If a planner explicitly wants a split, verify that the destination is a parent with the intended descendants. Use `result.operationUsed` and the leaf diff to check the actual allocation. Missing or zero driver values, sparse members, rounding, or locks can affect the result. Use the engine response and preview to establish what happened.

The reference documents measure-only, column-only, row-only, and row-plus-measure weight selectors. A weight combining `measure` and `column` is expressly disallowed. It also gives no combined row-and-column weight selector. For “use Canada's 2025 Units mix for India 2027 Revenue,” preserve all three qualifiers. If authorized source weights and a complete member mapping are available, explicit leaf targets may be possible. Otherwise explain the missing capability or data. Do not silently drop a qualifier.

When composing an explicit split for an additive measure, distinguish splitting the **change** from splitting the **ending total**. Suppose the matched source weights are 3 and 1. “Split an extra 100 by those weights” gives absolute adds of 75 and 25. “Split a final target of 100 by those weights” gives sets to 75 and 25. This calculation assumes a complete set of nonnegative weights with a positive sum. If the weights are missing, unusable, or ambiguous, resolve them before drafting leaf edits. Verify the rounded destination total in preview.

## Copy a value, copy a series, or borrow a mix

The word “copy” can describe three different business outcomes. Identify what should match after the edit.

| Request | Required result | Route |
| --- | --- | --- |
| “Make USA 2026 Revenue equal to Canada's 2026 Revenue.” | The two totals agree. | Read the Canada 2026 amount and `set` USA 2026 to that number. At a parent, use the specified spread or the engine default. |
| “Copy Canada 2026 Revenue into India 2025” (or 2026 or 2027). | India gets the Canada 2026 amount in the **named destination year**. | Source = Canada / 2026 for each alternative. Change only the destination year. “India 2025 **and** 2027” asks for two destinations. “2025 **or** 2027” needs a choice. |
| “Carry Canada's 2026 monthly revenue into India 2027, month for month.” | Every matched destination month equals its source month. | Read the source series, map equivalent months across years, then emit one destination `set` per matched month. A month with lower product detail is still a parent. Copy leaves individually if that detail must also match. |
| “Give India its own 900k total, using Canada's revenue mix.” | India totals 900k and takes its shares from Canada. | One destination `set` to 900000 with `byWeight.row` when country is on rows and the reference is in the same column. Canada's total is unnecessary. |
| “Add Canada's 2026 revenue to India's 2027 plan.” | India's prior total increases by the source total. | Read Canada 2026, then `add` that absolute amount to India 2027. |
| “Set India 2027 to 110% of Canada 2026.” | India equals 1.10 times the known source total. | Read the source, multiply by 1.10, then `set` the result. The target's current value is irrelevant. |

**Where the source number comes from.** Use an explicitly supplied value, or read the exact source coordinate with `/data/` at the intended state. For an original-value copy, read baseline. For “copy the revised number,” read draft after the preceding steps at the matching revision. A fresh act reads a newer baseline. A missing preview row supplies no source value.

If source data is unavailable, ask for the precise missing input, for example “What is Canada's 2026 Revenue total to copy into India 2027?” Preserve source nulls as unresolved for a literal copy. The API accepts numeric `set` targets and a reset can produce a different default. If the source can change after reading, disclose the snapshot used. Apply's drift check covers targeted cells and does not provide a separate source-read guarantee.

**Map the series before writing.** Match by business keys such as product and fiscal period within each country's hierarchy. Check missing members, duplicates, mismatched calendars, and unit scales. Avoid pairing rows by ordinal position. Capture the source series before writing overlapping destinations when the user wants a snapshot. If the user says “after the uplift, copy that revised value,” resolve the source after the uplift. A copy changes only its destination. A request to move or transfer also needs a clear source-side reduction.

## Build the request

Use the trusted Fabric workload host and its item-scoped credential. The route base is `https://<trusted host>/.../artifacts/{itemId}/CoreApi/v1/items/{itemId}/act`. On **every Act request**, send `x-ms-workload-resource-moniker: {itemId}` alongside `Authorization: MwcToken <token>`. Substitute the same Fabric artifact GUID that appears in both URL positions. This gives the workload host a consistent routing key for the process-local Act session. Send JSON for request bodies. Read permission covers the draft lifecycle. Apply requires item write permission. Paths below are relative to that base.

1. **Open the visual.** `POST /` with no body or with `{"visualId":1234}`. From the 201 response take `payload.actId`, `schema`, and `revision`. An act starts in `draft` at revision 0. On `ACT_VISUAL_REQUIRED`, resolve the sheet and visual from `details.sheets` using the user's context. Ask which one only if several remain plausible.
2. **Bind members and measures.** Follow [Match the planner's words to the visual](#match-the-planners-words-to-the-visual). For example, `?axis=column&parent=2026&parent=Q1` lists the children under the resolved quarter. URL-encode each parent label. A discovered `parentId` is an alternative to repeated `parent` parameters.
3. **Address exactly one cell per step.** Supply exactly one of `row` or `rowId`, and exactly one of `column` or `columnId`. Use exact top-down label paths or discovered engine IDs (numeric strings, up to 20 digits). Prefer IDs for duplicate labels. Paths have at most 16 levels and each label at most 512 characters. `row: []` means all rows at their grand total, `column: []` means the column grand total, and both empty select the overall total. Use a parent's actual address for its subtree. A missing address is unresolved.
4. **Append in order.** `POST /{actId}/allocate/` with `{"measure":"Revenue","steps":[...]}`. Use an editable destination measure by unique label (1–256 characters) or engine ID. A calculated measure may change in the preview. Target an editable input only when the requested input and its relationship are established. Send 1–100 steps per call. Batch consecutive steps for the same measure and split at 100. Preserve cross-measure dependencies, even when that requires switching back to an earlier measure.
5. **Inspect the outcome.** Read the new revision, stored step indices, `result.previousValue`, `targetValue`, `operationUsed`, and `notifications`. Resolve any unexpected scope, rules, or results before presenting the proposal.

## Multiple actions in one prompt

Treat “raise US by 10%, decrease Canada by 15%” as one proposal with two ordered changes. Commas, “and,” “then,” and separate sentences can all join actions. Distinguish a new action from a qualifier on the current one. “Raise US by 10% **and distribute it equally**” is one step. “Raise US by 10% **and decrease Canada by 15%**” is two.

1. **Resolve each clause.** Carry over shared context such as “for 2026 Revenue” across the actions it governs. Bind each operation, amount, unit, destination, and distribution to its own clause. “Both,” “for all three,” or “use the same split” can explicitly share a distribution. A method stated only for USA does not automatically carry over to Canada.
2. **Preserve the requested sequence.** Use the order stated unless the wording gives an explicit execution order, as in “before you raise USA, cut Canada.” Keep repeated targets as separate steps. “Then raise USA again” adds a step when the referenced raise is clear. “Actually, make the USA raise 12% instead” revises the earlier instruction.
3. **Batch only when the inputs are known.** On one visual, send consecutive, fully resolved steps for one measure in a single allocate call, up to 100 steps. When the measure changes or the next amount depends on a result, wait for the preceding call and inspect its response before sending the next. A measure used only for weights does not require a measure switch.
4. **Review the whole proposal.** Summarize the ordered actions using the stored step results, then show the final net preview for the act. This preserves intermediate changes that may cancel out in the diff. If a clause is unresolved or rejected, identify it and any earlier steps already drafted. Keep the proposal in draft until the intended sequence is complete and its preview is confirmed.

### One prompt, two countries, then back to USA

**“For 2026 Revenue, raise US by 10%, decrease Canada by 15%, then take 5% off the revised US value.”** Assume member discovery resolves “US” to `USA`. Send one body to `POST /{actId}/allocate/`. For the two-action version ending at “decrease Canada by 15%,” send just the first two steps.

```json
{
  "measure": "Revenue",
  "steps": [
    {"row": ["USA"], "column": ["2026"], "op": "add", "amount": 10, "unit": "percent"},
    {"row": ["Canada"], "column": ["2026"], "op": "subtract", "amount": 15, "unit": "percent"},
    {"row": ["USA"], "column": ["2026"], "op": "subtract", "amount": 5, "unit": "percent"}
  ]
}
```

With illustrative starting values of USA 1,000 and Canada 800, the draft raises USA to 1,100, cuts Canada to 680, then cuts USA to 1,045. The final preview shows a net USA increase of 45 and a Canada decrease of 120 at those targets.

If the last clause is **“then do US,”** the first two changes are clear, but the last action could repeat the USA raise or apply Canada's cut to USA. Ask only “For the last US step, should I repeat the 10% increase, apply the 15% cut, or make a different change?” If the first two are already drafted, append only the clarified third step. By contrast, “then apply that same 15% cut to US” fully specifies the third step.

### Replace, decrease, raise, and decrease again

**“For 2026 Revenue, replace USA's target with 1.2 million, cut it by 50k, raise Canada by 8% using Units as weights, then cut India by 4% and split that cut equally.”** Here “it” refers to the USA target just set. Units weights belong to Canada's increase and the equal split belongs to India's cut. Assuming those destinations have the intended descendants, send one allocate body.

```json
{
  "measure": "Revenue",
  "steps": [
    {"row": ["USA"], "column": ["2026"], "op": "set", "amount": 1200000},
    {"row": ["USA"], "column": ["2026"], "op": "subtract", "amount": 50000, "unit": "absolute"},
    {"row": ["Canada"], "column": ["2026"], "op": "add", "amount": 8, "unit": "percent", "distribution": {"byWeight": {"measure": "Units"}}},
    {"row": ["India"], "column": ["2026"], "op": "subtract", "amount": 4, "unit": "percent", "distribution": "Equal"}
  ]
}
```

### Switch measures and use a result from an earlier action

**“For 2026, cut Canada's Revenue by 15%, raise India's Units by 200, then replace USA Revenue with Canada's revised Revenue.”** Use the same act. Assume Revenue and Units are editable and the Canada target has a numeric result. The three rows below are three successive calls to `POST /{actId}/allocate/`.

| Call | Body or construction rule |
| --- | --- |
| 1 · Revenue | `{"measure":"Revenue","steps":[{"row":["Canada"],"column":["2026"],"op":"subtract","amount":15,"unit":"percent"}]}`. Capture the Canada step's `result.targetValue`. |
| 2 · Units | `{"measure":"Units","steps":[{"row":["India"],"column":["2026"],"op":"add","amount":200,"unit":"absolute"}]}`. Inspect the returned result. |
| 3 · Revenue | If the revised Canada Revenue is 680, send `{"measure":"Revenue","steps":[{"row":["USA"],"column":["2026"],"op":"set","amount":680}]}`. Substitute the actual draft value. If the Units edit could also affect Canada Revenue, resolve its latest draft value before copying. |

Keep the Units call between the two Revenue calls. If call 2 fails, report the Canada change already in draft and resolve the Units failure before attempting the copy.

### Dictated request with a target, a driver, and a copy

**“For quarter one of twenty-six, bump U S of A reveneu by ten percent, weighted by unitz sold. Trim Cannda's by fifteen percent, then put Canada's new number into India for second quarter.”**

Assume the visual returns these **illustrative** choices. Country is on rows, with USA (`41`), Canada (`42`), and India (`43`). Year → Quarter is on columns, with 2026 → Q1 (`261`) and 2026 → Q2 (`262`). Q1 has monthly descendants. Measures include editable Revenue (`71`) and Units Sold (`72`). The country, period, measure, and driver each have one clear match.

For the first two clauses send this allocate body. “Cannda's” inherits Revenue and Q1 2026. The Units Sold instruction belongs to the USA uplift.

```json
{
  "measure": "71",
  "steps": [
    {"rowId": "41", "columnId": "261", "op": "add", "amount": 10, "unit": "percent", "distribution": {"byWeight": {"measure": "Units Sold"}}},
    {"rowId": "42", "columnId": "261", "op": "subtract", "amount": 15, "unit": "percent"}
  ]
}
```

Read the Canada step's `result.targetValue`. If that actual value is 680, the final clause becomes the body below. It inherits the year and measure, changes the destination to India and the quarter to Q2, and copies the revised Canada total. Replace the illustrative IDs and amount with the values returned in the active act.

```json
{
  "measure": "71",
  "steps": [
    {"rowId": "43", "columnId": "262", "op": "set", "amount": 680}
  ]
}
```

In the preview, describe the three edits using **USA / Q1 2026 / Revenue**, **Canada / Q1 2026 / Revenue**, and **India / Q2 2026 / Revenue**. Identify **Units Sold** as the basis for the USA split and **Canada's revised Q1 total** as the source for India.

## More allocation prompts and their routes

These examples assume matched labels and an established destination measure, year, and visual where omitted. For each parent spread, check that its descendants correspond to the requested recipients.

| What the planner might say | How to route it |
| --- | --- |
| “Give the States another fifty grand in first qtr ’26, normal split.” | For a unique USA match, add 50000 absolute to USA / 2026 → Q1. Omit distribution for the configured default. |
| “Take twelve grand out of US rev in Q two. Same cut for each of the three months.” | If the three months are the only leaves, subtract 12000 on the quarter with `Equal`. If each month has lower-level detail, subtract 4000 per month and use each month's specified or default spread. |
| “Bump US rev by ten percent and keep the current mix.” | Add 10 percent with `SelfWeight` at the destination parent. Current target-measure shares supply the weights. |
| “Make the US target one point two million. Spread it according to head count.” | Set 1200000 with `byWeight.measure` bound to the confirmed Headcount measure. |
| “Give us another 100k in Q one ’26, using the shape of the same qtr last year.” | Once “us” resolves to USA, add 100000 with `byWeight.column` pointing to 2025 → Q1 in a calendar Year → Quarter layout. The comparison quarter supplies weights, not the amount. |
| “Cut the US plan by 5% following Cannda's split.” | Subtract 5 percent with `byWeight.row` set to Canada when Country is on rows. Use the same measure in the destination period. |
| “Set India to 900k. Use the Canadian unit-sales pattern.” | Set 900000 with one `byWeight` selector containing the Canada row and the matched Units Sold measure. |
| “Put ’26 US rev at 1.2m and grow each quarter five percent versus the preceding quarter.” | If the resolved year has quarters as successive column children, set 1200000 with `byTrend`, percentage 5, dimension `column`. The 5% controls the progression. |
| “Make the region total 18k. Give each successive branch 100 more than the one above.” | Set 18000 with `byTrendValue`, value 100, dimension `row` when the branches appear as successive row children in the intended order. |
| “In ’26 shift 30k of rev from the US to Cannda.” | If both amounts share the same unit and period, subtract 30000 from USA and add 30000 to Canada. Check both target deltas and the combined net effect. “Copy 30k” alone does not authorize the source reduction. |
| “Give Q1 and Q2 ten grand more apiece. Leave the second half alone.” | Add 10000 separately to each resolved quarter. For “ten grand **between them**, half each,” add 5000 to each. Check the requested scope in preview. |
| “Use 50/30/20 for Bikes, Parts, and Service on the 100k USA uplift.” | Match each product under USA. Add 50000, 30000, and 20000, respectively, for an additive measure. If only two listed products resolve, ask about the third before completing the split. |
| “Give every country except Canada 5% more, weighted by units sold within each country.” | Enumerate the country members, exclude the matched Canada ID, and add 5 percent per included country with its Units Sold driver. Check for leaf destinations where a driver would have no effect. |
| “Bring USA up to at least 900k, then keep its mix.” | Read the applicable current USA amount. If below 900000, set 900000 with `SelfWeight`. If already at or above the floor, the request needs no value edit. |
| “Set Q2 to 10% more than Q1. Use Q1's monthly pattern too.” | Read Q1 at the requested source state, calculate 1.10 × that total, then set Q2 to the result with Q1 as the reference column. Q1 supplies both a comparison value and a weight basis. |
| “Take last year's ship units for Canada and use them to phase India's ’27 rev.” | Resolve “ship units” to the actual measure and resolve both periods. The documented selectors cannot combine a source row, another period, and another measure. Establish the amount to phase and the source weights/mapping for explicit leaf edits, or explain exactly what is missing. |
| “Clear the Q one override for the States, zero out Q two, and show me the impact.” | Reset USA Q1 with no amount or unit, set USA Q2 to 0, then preview the ordered draft. Resolve the year from context or ask for it. |

## Planning cases that need more than one direct edit

### Alternatives, eligibility, and protected periods

| Planner request | Route and preview check |
| --- | --- |
| “Show me USA 2026 at +5% versus +10%, both spread equally.” | Open a separate draft on the same visual for each option. Give each a single percent add with `Equal`. Compare their target baselines and relevant leaf baselines where available. If data moved between drafts, disclose the difference or refresh the comparison. Record which act and revision belongs to each option. Apply only the option the planner selects after review and release the unused draft. |
| “Fill only the blank forecast months with 100 each. Leave the zeroes.” | Enumerate the forecast months at the requested grain and read their current numeric values from an authorized source. Set only confirmed null cells to 100. Zero is an existing value. A member list or absence from the preview cannot establish which cells are blank. If an intended period has no addressable cell, explain the gap. |
| “Raise the three lowest markets by 5%, using the original ranking.” | Establish the ranking measure, period, eligible market level, and destination measure. Read comparable values for the full eligible set at the original state, determine the three members once, then add 5% to each. Resolve a cutoff tie or unclear treatment of missing values if it changes membership. If the period or ranking data is unavailable, ask for it or the intended members. |
| “Give each market below 80% of target another 10k.” | Establish the numerator and target for the same period and market. Read both, select eligible markets, then add 10000 to the requested destination measure for each. Handle missing or zero denominators explicitly if present. Membership filters and ranking are agent-side selections over actual data. |
| “For 2026, lift the full-year plan by 10% and leave actuals through March alone.” | For additive Revenue, read the original annual total, the protected actuals and the eligible forecast periods. On an annual baseline of 1,000 with 300 closed and 700 open, the annual target is 1,100. The open periods must total 800. Spread the 100 increase only over those periods using the requested or established basis. If the default split over that subset cannot be reproduced, ask how to split it. Verify the annual target and protected cells in the preview. |
| “Raise **only the remaining forecast** by 10%, leaving actuals alone.” | With the same 300 closed and 700 open, the open target is 770 and the annual total is 1,070. Apply the percentage to the requested forecast scope. Choose separate period edits when the planner wants every remaining period raised by 10%. If “raise it” leaves the annual-versus-remaining base unclear, ask which base should grow. |
| “Raise USA including Bikes by 5%” versus “Raise USA 5%, then give Bikes another 5%.” | In the first request, Bikes is already in the USA subtree. Use one USA step and check the Bikes result if it matters. In the second, add the explicit Bikes step after the parent step. Read its new dry-run base. For two overlapping lists meant as one recipient set, deduplicate the resolved addresses before assigning amounts. |

### Comparisons, shares, and balancing constraints

| Planner request | Route and preview check |
| --- | --- |
| “Put USA 10% above last year for each of Q1 through Q3. Leave Q4 alone.” | Resolve destination year and fiscal/calendar basis. Read each matching prior-year quarter and set each destination quarter to its own source × 1.10. For source values 100, 200, 300, the targets are 110, 220, 330. Restrict addresses to Q1–Q3 and check Q4 for unintended changes. |
| “From January's 100, grow 5% month over month through March.” | With January as the fixed starting value, set February to 105 and March to 110.25, subject to measure precision. Use the preceding month's confirmed draft value when its rounded result is the next month's base. A parent total with a requested progression is the separate `byTrend` case. |
| “Increase margin by 50 basis points.” | 50 bps = 0.5 percentage points. On a fractional rate, add 0.005 absolute. On a 0–100 scale, add 0.5. An edit to a calculated margin requires a specified editable input and an established relationship. |
| “Close half of the gap to budget.” | Read current and budget values for the same measure, coordinate, and units. From 80 against a budget of 100, set 90. For “close the full gap,” set 100. |
| “Set USA to 25% of the global revenue plan.” | Identify whether the denominator is the **original** global total, a **fixed** final global target, or a **recomputed** total after USA changes. For 200 USA and 800 elsewhere, 25% of the original 1,000 is 250. A 25% final share with the other 800 fixed requires USA = 800 × 0.25 / 0.75, approximately 266.67. If the global total must also stay fixed, identify the other recipients that absorb the offset. Verify the applicable denominator after rounding. |
| “Allocate the whole million across Q1–Q4 at 20%, 25%, 25%, 20%.” | The stated shares cover 90% and leave 100000 unassigned. Ask which quarter takes the remainder or whether to use those numbers as relative weights. If the planner says “in the ratio 20:25:25:20,” divide each weight by 90. For a precision remainder that affects the promised total, use the agreed residual rule and verify the sum. |
| “Keep every market within its cap and spread the rest by headcount.” | Establish eligible members, headcounts, current values, per-market caps, and whether to redistribute overflow among uncapped markets. Check whether the total is feasible. For an agreed rule and sufficient capacity, compute the per-member amounts, draft explicit edits, and check every bound and the total. The documented allocation request has no cap or overflow field. |
| “Move 20k from Canada to USA, and the global total must stay flat even if one side fails.” | A transfer can be drafted as paired edits in one act. Confirm both target deltas and the net total. A rejected dry-run step can leave the first leg in the draft. Remove or repair it before review. Live apply can also partially write. If an unconditional all-or-nothing guarantee is required, explain that this API cannot provide it and leave it unapplied. |

For filters, ranks, sources, and protected totals, the Act API's apply check covers first-touched target values. It does not re-evaluate a market ranking, re-read an external source, or enforce a planner-defined constraint across cells. If the condition must still hold at apply time, refresh the inputs where available, rebuild and re-preview if they changed, and disclose any guarantee the API cannot provide.

### Common requests during a forecast review

These examples assume an illustrative Country → Category → Subcategory sheet. Use the actual sheet's dimensions, editable measures, and returned business measures.

| What the planner says | What to do and show |
| --- | --- |
| “Show me Home USA,” or “Get Canada's Electronics.” | Read USA → Home or Canada → Electronics at the requested subtotal. Lead with the relevant measures, such as forecast quantity and revenue. For “all years” show observed years separately. For a general read with no year and no selected period, show the observed years when the reader supports it. Offer the subcategory or month breakdown if it helps explain the subtotal. |
| “Increase Canada's overall 2026 forecast quantity by 10%, then take Electronics down 15%.” | The first target is Canada overall. The second inherits Canada, 2026, and forecast quantity, and targets the Electronics child. The 15% cut uses that child's post-uplift value. Show both steps in order and Canada's final subtotal. Do not add the child's variance to the parent's variance. |
| “Set US overall to 600,000. Now apply that US value to Canada for the same year.” | Switch to the USA country subtotal, leaving behind the previous country's category. Use the resolved measure and year. Copy the resulting USA scalar to the Canada subtotal with a numeric `set`, using the established copy procedure. If quantity is the input, present the allocated quantity and any observed revenue impact separately. The word “apply” here specifies a copy. |
| “Actually, reduce Electronics 15% from the original saved forecast,” or “Copy Canada's saved quantity, before my uplift.” | Resolve the pre-edit value for that exact scope. For an original child quantity of 200 and a current draft value of 220, a 15% cut from the original gives a target of 170. A 15% cut from the current draft gives 187. Show which basis the planner requested. For a saved-value copy, carry across the original number and identify the source period. |
| “Analyze my draft. Where did revenue move the most?” | Inspect the identified draft's existing preview. Lead with its net revenue variance, then rank disjoint contributors by the absolute size of their revenue changes and show each signed change. No additional allocation step is needed. |
| “Can I say ‘raise Canada 10%’?” or “Clear all my drafts on this sheet and start afresh.” | The first is a help question. Explain the example. For the second, identify the planner's intended open proposals for this artifact and sheet, clarify the selection if necessary, release the selected drafts, and report which closed. Start the next proposal on a fresh baseline. A request to see saved data alone leaves drafts open. |

## Other worked requests

These independent JSON bodies are for `POST /{actId}/allocate/`. Assume the example labels have been discovered and Revenue is editable. Numeric source values here are illustrative.

**“Increase USA 2026 Revenue by 10% and split it equally.”** One change to the USA/year total. The engine determines the affected leaves.

```json
{
  "measure": "Revenue",
  "steps": [
    {"row": ["USA"], "column": ["2026"], "op": "add", "amount": 10, "unit": "percent", "distribution": "Equal"}
  ]
}
```

**“Take 50k off USA 2026 Revenue, weighted by Units. Then give USA 2027 Revenue a 5% lift using the 2026 revenue mix.”** The second step reads the draft state after the cut. If the user specifies the *original* 2026 mix, use a verified original-weight snapshot and a supported mapping before proceeding.

```json
{
  "measure": "Revenue",
  "steps": [
    {"row": ["USA"], "column": ["2026"], "op": "subtract", "amount": 50000, "unit": "absolute", "distribution": {"byWeight": {"measure": "Units"}}},
    {"row": ["USA"], "column": ["2027"], "op": "add", "amount": 5, "unit": "percent", "distribution": {"byWeight": {"column": ["2026"]}}}
  ]
}
```

**“Copy Canada 2026 Revenue into India 2025 and India 2027.”** Assume the source total was read as 840,000. Each destination receives the full amount. One shared amount divided between years would be a different instruction.

```json
{
  "measure": "Revenue",
  "steps": [
    {"row": ["India"], "column": ["2025"], "op": "set", "amount": 840000},
    {"row": ["India"], "column": ["2027"], "op": "set", "amount": 840000}
  ]
}
```

**“Restore USA's Q1 2026 revenue to its default and zero out Q2.”** Assuming Year → Quarter on columns, the two quarters receive different operations.

```json
{
  "measure": "Revenue",
  "steps": [
    {"row": ["USA"], "column": ["2026", "Q1"], "op": "reset"},
    {"row": ["USA"], "column": ["2026", "Q2"], "op": "set", "amount": 0}
  ]
}
```

## Resolve scope before allocating

| If the planner says… | Route or smallest useful question |
| --- | --- |
| “Give USA and Canada 100k each.” | Two absolute adds of 100000. “Split 100k equally **between** USA and Canada” means two adds of 50000. “Give USA and Canada 100k” needs the combined-versus-each distinction. |
| “Increase each quarter by 10%.” | Enumerate the named quarters and add 10% to each quarter's own base. A single annual parent adjustment can produce different quarter results. |
| “Give Q1–Q4 equal shares of the 1M annual target.” | If quarters are the intended grain and the measure is additive, set each quarter to 250000. Equal weighting over all leaves can differ when quarters have different leaf counts. |
| “Split the 100k uplift 60/40 between USA and Canada, respectively.” | With this explicit order, draft absolute adds of 60000 and 40000. For a final combined **target** of 100k with the same split, use two sets. Arbitrary weight arrays are outside the documented grammar. |
| “Increase every country except Canada.” | Discover the included members and target each at the requested grain. An edit on their common ancestor can also reach Canada. Ask for the change amount if missing. |
| “Use last year's weights.” | If modifying the just-discussed draft instruction, preserve its target, amount and operation and revise its distribution. If it is a new instruction, establish what amount or target to spread. |
| “Actually, make that 12%, and use Units.” | Replace the referenced change using the original base and the newly specified spread. Appending another 12% compounds the earlier change. |
| “Use Canada for India.” | Ask “Should India match Canada's total, copy its values member by member, or keep India's target and use Canada's mix?” Then resolve the source and destination periods if needed. |
| “Set USA to 10%.” | A rate target, a 10% relative change, and a 10% share of a separate total require different inputs. Ask which applies unless the measure and conversation resolve it. |
| “Show what happens if we trim 5%.” | Draft and preview the change at the established destination. Keep it available for follow-up until applied, discarded, or expired. |

## Preview the draft

Use `GET /{actId}/preview/?format=json&page=0` for a small diff. JSON returns `payload.cells`, `totalCells`, `page`, `pageSize`, `hasMore`, and `revision`. Above 1,000 changed cells use Parquet (default) or Arrow. The file response carries `x-act-total-cells`, `x-act-page`, `x-act-page-size`, `x-act-has-more`, and `x-act-revision`. Pages are zero-based. Page size is 1–30,000, default 30,000. Follow all pages and restart from page 0 if the revision changes.

Report the destination, requested method, target before → after, changed leaf count, and an informative leaf example. Show subtotal and calculated effects separately. The diff includes changed cells across all measures and levels. Adding subtotal deltas to leaf deltas double-counts the change. For a numeric impact, group comparable additive leaves by measure and unit. For rates, report the target rate or a supported aggregate. A null before or after yields a null delta. If the diff is empty, say the draft produced no net cell changes.

For a copy, show the source coordinate and value used beside the destination. For a matched series, check the mapped destinations against the source snapshot. For a distribution, check the affected grain and representative leaf shares. A preview summary can read “USA 2026 Revenue would rise from 1,000,000 to 1,100,000. The draft used Units to weight the increase. Apply this revision?” Use the actual returned values and revision.

**Reconcile an additive allocation before applying.** For each affected target, start with its baseline and add the net change of its distinct changed leaves, using all preview pages for the same revision, measure, and unit. Compare the result with the requested final value at the measure's precision. A blank contributes zero to a sum only when the measure aggregates that way. Preserve the blank itself when verifying a reset. The preview contains changes only, so the sum of its new leaf values alone can omit unchanged amounts. For overlapping edits, compare the final state of each affected scope after replaying the clauses in order. For a transfer, verify each leg even when the grand total stays flat.

When the planner wants to check the numbers after saving, retain the opening grand total, the relevant parent totals, and the before and expected after values keyed by measure and full row and column paths. Show **saved baseline → proposed value**, signed change per destination, and predicted parent or sheet total. Keep the act ID and preview revision with this comparison so the later [saved-value check](#reopen-the-sheet-and-reconcile-saved-values) has an independent expectation.

If the planner specified a split, also check it at the named grain. Reconstruct each affected child's final value from its baseline and the preview changes. Test equal shares, reference weights, or successive differences or ratios as requested, respecting rounding and the engine's allocation basis. If the values needed for that check are unavailable, say what is unverified and hold the save.

For example, “Make Q3 99k, stepping up 300 a month” implies 32,700, 33,000, and 33,300 for three ordered months. If the step reports 99,000 but the detail rolls up to 1,188,000, stop before Apply. A fresh draft can use three explicit monthly targets if it preserves the intended split within each month. If that split is unresolved and materially changes the leaves, ask. Preview the replacement, check the three months and the quarter, then use the applicable save authorization below.

## Present sheet values and allocation impact

Lead with the number that answers the question. Include its measure, units, member path, period, and state. A single-cell lookup can be one sentence. For a breakdown or draft review, use the [chart selection guide](#match-the-chart-to-the-planning-question) and honor requests such as “table only,” “show the trend,” or “give me the variance chart.”

| Planner's question | Presentation |
| --- | --- |
| **“Show me Canada Electronics in 2026.”** | Give the saved subtotal first. If both forecast quantity and revenue are relevant and available, label each with its own unit. Show a table by immediate subcategory when detail is requested. A ranked horizontal bar chart can show the largest categories and their share of a known parent total. A saved lookup needs no draft variance or save/discard prompt. |
| **“What does my allocation do to revenue?”** | Lead with draft revenue, saved baseline revenue, and the signed difference. Also show the editable input if it differs, e.g. forecast quantity in units. Report revenue as a calculated impact only when returned or read at the correct state. For a follow-up, show change since the previous preview separately from cumulative change since baseline. |
| **“Compare the countries,” or “where did the variance come from?”** | For a multi-country review, show the country comparison first, directly after the headline. Use one row per country. A variance chart can use a blue bar for draft, a dark tick for baseline, and a labeled band between them. For many small differences, signed bars around a zero line make direction legible. Include the exact comparison table. For one country, use its relevant categories or periods instead of a one-row country chart. |
| **“How did the increase get split?”** | Put one recipient at the requested allocation grain on each row. Show the driver value or weight if available, the allocated change, and the resulting value. State the spread method. Rank by allocated change for “who got the most?” or preserve hierarchy order for reconciliation. Keep a weight's share distinct from the recipient's share of the final total. |
| **“Show the monthly trend and compare quarters.”** | Plot observed months in chronological order within each year. Use a single series for a saved read and clearly labeled baseline/draft series for a review. Mark missing periods as gaps. Compare adjacent complete quarters on the same fiscal or calendar basis. If a quarter is partial, label its coverage and withhold a full-quarter growth claim. |
| **“Walk me through the whole batch.”** | Show an ordered step table with target, operation or copy source, value before the step, and result. Then show the final net review by disjoint member. A step table answers “what happened in order?” The final variance table answers “where did we end up?” |

**Example country review.** Assume an additive Revenue measure in USD, two country edits, and a complete preview at one revision. A concise headline is **“Draft 2026 revenue for USA and Canada is $1.78M, down $20k (1.1%) from the $1.80M baseline.”** If a host produces a standalone visual report, place its actual link immediately after the headline.

| Country | Saved baseline | Draft | Change | Change % |
| --- | ---: | ---: | ---: | ---: |
| USA | $1,000,000 | $1,100,000 | +$100,000 | +10.0% |
| Canada | $800,000 | $680,000 | −$120,000 | −15.0% |
| **Combined** | **$1,800,000** | **$1,780,000** | **−$20,000** | **−1.1%** |

Compute change as draft minus baseline and relative change as change divided by baseline. For a combined percentage, use the combined amounts. Show an unavailable percentage as “—” for a zero or missing baseline and preserve null amounts. For a rate measure, label percentage-point changes explicitly. Identify the saved baseline as the one used by this preview. A claim about the latest live save requires a fresh authorized read.

For a review, report the changed-leaf count and its scope (input measure, business measure, or all measures). Use distinct non-overlapping members at one grain for contributor totals. An Act preview contains only changed cells. A full category mix, period trend, or prior-draft comparison requires the relevant complete values or a retained comparable snapshot. If only changed rows are available, label the table “changed members” and omit unsupported rankings, shares, or trends.

Use host-native charts or render a panel from the verified table when the host supports it. Put the legend, units, period, and signed labels on the visual so direction stays clear without color. Embed available panels with descriptive titles and link the actual full-size chart or report if one was generated. In text-only chat, pair the exact table with the labeled text visual specified below for every input edit. End a draft review with its actual save status. “Keep exploring” and dismissal leave the draft open. Handle a request to save or discard through the existing [save-intent rules](#decide-whether-the-planner-wants-to-save).

### Required impact report for every input edit

Whenever an input changes, answer two questions in the same response: **what did we change, and what happened to the rest of the plan?** This applies to increases, decreases, replacements, copies, resets, deletes, weighted allocations, transfers and revisions to an existing draft. Produce the report on preview and again on save or subsequent verification. The planner does not need to ask about revenue or profit separately.

1. **Capture the comparison before editing.** Retain the latest saved baseline and the immediately preceding draft if one exists. Discover the measures on this sheet and their units. Use formula or dependency metadata where available. For an unfamiliar sheet, inspect the other visible numeric measures at the affected coordinates. Names suggest what to check; the values establish what moved. For example, a quantity edit warrants checking available revenue, cost, profit, margin and price measures, including a relevant actual as a reference.
2. **Read the engine results at matching coordinates.** Inspect the revision’s paged preview diff for the edit. Use `GET /{actId}/data/?values=both` for the edited measure and related measures, including read-only formulas and measures absent from the diff. Match by measure and member IDs, period, filters and aggregation level. For transfers, read the source, destination and common subtotal. A flat quantity subtotal can hide a change in margin or opposing changes at the leaves. Read each subtotal from the engine, especially for rates and formulas.
3. **Show what this step did.** On the first edit, compare saved to draft. For later steps in the same proposal, compare the previous draft to the new draft and identify cumulative changes from saved separately. For a multi-action prompt, retain action order and identify which changes belong to each step when observable. Calculate deltas at source precision and round for display. Report rate differences in percentage points (e.g., 24% to 22% is −2 pp). Label a numeric zero, a blank, a reset to default and a value unavailable from the API distinctly. Treat a difference within display precision as such.
4. **Give both a chart and an exact table.** Lead with the business consequence. The table gives scope, measure and unit, before, draft or verified saved value, and signed change. Include the edited input, every related measure with an observed change, and relevant measures that stayed flat or could not be read. Label missing observations and chart only measured values. Pair the table with a rendered before/after or signed-change chart. Group comparable units together and give rates their own panel. For a transfer, show both legs even when they cancel at the total. In text-only chat, use a labeled direction strip or scaled text bars alongside the table (e.g., `Quantity ↑ +1,000 units | Revenue → flat | Profit % ↓ 40.31 pp`). If all measured outcomes are flat, show that explicitly. If only the input is available, visualize its observed change and name the unavailable outcomes. Honor an explicit presentation override such as “table only.”
5. **Verify the business outcome after saving.** Apply the reviewed revision only on explicit save intent, then reopen the same sheet in a fresh act and read the same input, related measures, and subtotal using `values=baseline`. Compare the fresh saved values to the retained pre-edit baseline for impact and to the reviewed draft for residuals. Repeat the chart and table with **Verified saved** labels only for re-read values. Provide the visual’s exact filter path, period, measure and display units. If an input persisted but a formula is unavailable or differs, report those results separately and identify the discrepancy. Never replay an allocation to force a match.

**Example from a recorded draft.** At US East → Electronics → Premium in October 2026, a 1,000-unit lift left Revenue Forecast flat at 248,220.21. COGS Forecast rose by 100,059.40, Profit fell by 100,059.40, and Profit % moved from −40.70% to −81.01% (−40.31 pp). A quantity-only chart would miss the cost of the lift. Use the active sheet’s own returned measures and values in each real response.

## Decide whether the planner wants to save

Interpret the whole message in light of the immediately preceding exchange. Identify **what** the verb acts on (a plan value, a method, a draft, a file, a step, or an option), **when** the action is wanted, and **which** proposal it concerns. A positive mention of “save,” “push,” “apply,” or “commit” by itself is insufficient. Quoted wording, negation, conditions, and the object of the verb can change the route.

### Route the message

| Planner language in context | Action |
| --- | --- |
| **Explore.** “What if we cut Canada by 15%?” “Show me the impact.” “Just bring up the adjusted numbers.” “Run it as a simulation.” “Don't save it, just show me.” | Draft the specified edits and show the diff. Close the response with “Preview only. The plan has not been saved.” For an explicitly preview-only request, leave the decision there. |
| **Inspect.** “Show me what we have,” “bring up that preview again,” “what changed?” or “has this already been saved?” | Read the relevant act and preview or verification as appropriate. Reuse an existing draft so repeating a display request doesn't repeat an adjustment. |
| **Hold.** “Not yet,” “don't commit,” “keep this draft open,” “save it for later,” or “let me think.” | Stop at the draft. Keep it available within the act's lifetime. Explain the idle expiry if the planner expects to return later. The reference offers no durable save-draft endpoint. |
| **Discard the whole proposal.** “Ignore this proposal,” “scratch all of that,” “forget this what-if,” “discard it,” or “close this session without saving.” | With a clear draft referent, release it with `DELETE /{actId}/`. For a draft successfully released, say “Draft discarded. No changes were saved.” If no act exists, acknowledge and stop. |
| **Ignore only part.** “Ignore the Canada cut,” “skip that last step,” or “ignore Canada when spreading the increase.” | Remove the named draft change, skip the pending instruction, or exclude Canada from the allocation, respectively. Preserve the rest of the proposal. Re-preview after an edit. |
| **Bare “ignore” or “never mind.”** | Check the preceding question first. As a reply to “Save this now?”, it declines the save and keeps the draft available. In a separate instruction plainly dismissing the sole proposal, discard that draft. If the scope is unclear, leave the draft alone and ask “Discard the whole draft, or just skip the last change?” |
| **Persist the reviewed changes.** “Save it,” “store these values in the plan,” “commit this revision,” “push those changes to the plan,” “write it back,” “post the reviewed adjustments,” “make it final,” or “go ahead and save both.” | For one clearly identified, already previewed proposal with matching scope, this is confirmation. Send apply once for that act and preview revision. A polite request such as “Could you save these changes now?” counts as an instruction. |
| **Verb has another object.** “Apply last year's weights,” “push 20k into India,” or “post Canada's value into India.” | These describe an allocation method or destination edit. Build or revise the draft and preview it. “Save the preview as a file” requests an export. It grants no authority to persist plan values. |
| **Acknowledge or ask about saving.** “Looks good,” “thanks,” “got it,” “what happens if I save?”, “is it safe to commit?”, or “how would I push this?” | Acknowledge or answer the question. Leave the draft as it is. If the conversation calls for a decision, ask “Save this preview to the plan now?” |
| **Reply to a direct confirmation question.** Agent asks “Save the previewed USA increase and Canada cut to the plan now?” Planner replies “Yes,” “go ahead,” or “do it.” | Apply that exact reviewed scope. After “Would you like to see the preview?”, the same “yes” authorizes only a preview. A bare “yes” to “Preview or save?” leaves the choice unresolved. |
| **Conditional or future save.** “Maybe commit later,” “when Finance approves, push it,” or “if it looks right, save it.” | Hold the draft while the decision or condition is outstanding. Present the preview and obtain clear authorization for the reviewed revision. A reference to later approval does not establish that it happened. |
| **Change of mind.** “Save it—actually, don't. Just show me.” “Don't discard it. Save the reviewed changes now.” | Resolve the planner's final clear instruction before dispatch. The first requests preview only. The second authorizes saving if the reviewed draft and scope still match. For a genuine contradiction, hold and ask one focused question. |

### Bind the save to the review

**A bounded sequence can be authorized up front.** “Run these prompts in order and save each one” authorizes a separate save for each listed prompt on the named sheet. Translate one prompt at a time, keep its clauses in order in one act, and verify its complete preview against the instruction. Apply that exact revision once and verify the saved targets before using them as the next prompt's baseline. This instruction supplies the save decision for matching previews within the sequence. A later “just show me,” “skip this,” or “stop” overrides it for the stated scope. Pause at an ambiguous target, a mismatched preview, or an uncertain save. Resolve the discrepancy before advancing. A corrected implementation can use the sequence authorization only if a fresh preview still satisfies the original business terms. A changed target, scope, or distribution needs the planner's decision. Authorization ends with the named sequence.

1. Track the act, visual, preview revision, and included changes together. Summarize the target values and scope in business language so the planner knows what “it” includes. With multiple options or acts, resolve the referent. “Save the 10% option” can be explicit. “Save that one” after displaying two unlabeled alternatives may need a question.
2. Outside an explicitly authorized sequence, for **“raise USA 10% and save it”** as the first message, create the draft, preview it, and ask “Save this USA 2026 Revenue change to the plan now?” For **“save it” after that preview**, apply without asking a second time.
3. Apply persists **every step in the act**. For “save this value” after a preview containing USA and Canada edits, establish whether “this” means the entire preview or just one target. For “save USA only,” construct the requested subset, show its new preview, and get confirmation for that revision. Likewise, “save it, but change the cut to 12%” requests a new preview. Any revision change invalidates the earlier confirmation, even if the change count looks the same.
4. Send `POST /{actId}/apply/` with the exact reviewed numeric `expectedRevision`. The server checks revision and target-value drift before live writes. Report “saved” only after the act is applied and its read-back checks succeed. If the user repeats “save” after dispatch, inspect status and verification before taking action. If they say “cancel” while apply is in flight, check status and report the actual outcome. The API provides no in-flight rollback. After a completed save, releasing the session leaves persisted values in place.

**Example dialogue**

| Turn | Agent behavior |
| --- | --- |
| “Cut Canada 15% and raise US 10% for 2026 Revenue. Just show me for now.” | Draft both changes, show both results, and identify the preview as unsaved. |
| “Looks good. Ignore the US part.” | Remove the USA increase, preview the remaining Canada cut, and keep it in draft. |
| “OK, push that Canada change to the plan.” | Apply the reviewed Canada-only revision. Report the verified result. |

## Revise, apply, and release

| User intent | API action and handling |
| --- | --- |
| “What is USA's current revenue?” | Follow [the read-and-allocate workflow](#start-a-read-and-allocate-conversation). Return the actual value and its scope. Release any discovery or lookup-only act once it has served its purpose. |
| “What's in the draft?” | `GET /{actId}/` returns status, revision and stored steps. Use preview for the net cell differences. |
| “Remove the second step.” | Check the stored list and `DELETE /{actId}/steps/1` for the second API step. Indexing starts at zero. Deleting rebuilds on a new baseline, replays the remaining steps, renumbers them, and increments the revision. Re-preview. |
| “Change an earlier step, keeping everything after it.” | Reconstruct the desired sequence in a fresh act, or delete the affected suffix from the end and append its corrected version. Preserve each business instruction and its order. Recover the measure and request fields for literal steps. Recompute any later copied amount, calculated target, or eligibility list that depended on an earlier result. For example, changing Canada's cut from 15% to 10% on a base of 800 changes a later “copy revised Canada to India” from 680 to 720. Omit response fields such as `index`, `addedAt`, and `result`. Re-preview and release the superseded draft when it is no longer needed. |
| “Apply only the Canada part of this draft.” | Apply acts on the whole reviewed revision. Build or revise a draft containing only the requested actions, check dependencies on omitted steps, and preview the resulting revision for confirmation. If a retained copy depends on an omitted source adjustment, clarify which source value should be used. |
| “Apply this preview.” | For the confirmed revision send `POST /{actId}/apply/` with `{"expectedRevision":n}`, substituting the actual numeric preview revision. Allow at least a 90-second client timeout. Read the returned status even on HTTP 200. Report success only for `applied` with successful read-back checks in `applied.verification`. Report mismatches with expected and actual values. |
| “Cancel the whole draft,” or completion | `DELETE /{actId}/` releases the session (204, empty body). Release finished, failed, abandoned, and superseded acts. Releasing an applied act leaves persisted values in place. |

One act covers one visual and one proposal. For multiple visuals, create and review separate acts and track their outcomes individually. Acts are process-local, expire after 30 idle minutes by default, and use one of up to 20 open slots per process by default.

### Reopen the sheet and reconcile saved values

Use this workflow after each commit in a multi-turn editing session and for “did it stick?”, “does the transfer balance?” or “what should I see in the visual?”

1. **Finish the reviewed proposal.** On explicit save, apply once with the reviewed `expectedRevision`. Check `payload.status == "applied"` and the expected targets in `applied.verification`, including their paths, expected and actual values, and `ok` flags. Record the verified net change for this save once. On “throw away this draft,” release it without applying and exclude its predicted change from the saved total. An uncertain apply belongs in [recovery](#recover-without-duplicating-a-change).
2. **Read what persisted.** Release the finished act, then `POST /` on the same item with the resolved `visualId`. Confirm the returned item, sheet and visual. Use the new `actId` for `GET /{actId}/data/?values=baseline`, with the artifact-ID moniker on every call. Read the input and related measures from the [impact report](#required-impact-report-for-every-input-edit) at the same paths, period, and relevant parent or grand total. Compare each saved cell to the retained expectation. Use this fresh baseline for “now move 125 from East to West.” If the next request is another read, release the act when finished.
3. **Tie out the requested scope.** For an additive measure, compare the freshly read grand total with **opening saved total + the sum of the verified net changes from committed revisions**. For a full reconciliation, make two further comparisons on the same fresh baseline and filters: sum all distinct lowest-level cells across both axes, then separately sum a complete set of disjoint engine subtotals such as the years. Follow every data page for each comparison. For a transfer, check both destinations and their common parent even when the overall delta is zero. For a rate, balance or calculated measure, use its documented aggregation at the requested grain.
4. **Give the planner a number to check.** Name the sheet, measure, row and column for the grid check. Show expected, freshly read and residual (read minus expected), calculated at source precision and reported at the measure's precision. If they differ, identify the first differing leaf, parent, or period you can substantiate. Check scope, coverage, rounding and intervening saves before attributing the gap. A verification request authorizes reads; any corrective edit needs its own intent.

**Worked session.** One Forecast test opened at **4,772,312.00**. Setting two January leaves to 1,500 and 900 produced a verified **+584.23** change. A second save moved 125 from the first leaf to the second. Both legs persisted at **1,375** and **1,025**, with a net change of **0.00**. A later +100 what-if was discarded. On reopening, the grand total, the sum of 4,416 monthly detail cells, and the sum of four year subtotals each rounded to **4,772,896.23**. Use the actual sheet's opening values, hierarchy and precision for each new session.

### Ask, act and commit across turns

Carry two baselines through the conversation. The opening snapshot anchors “how far are we up since we started?” The most recently reopened snapshot anchors “give West another 50” and the next preview. Keep the measure, full member paths, period and filters with both. Resolve follow-ups like “same item in Canada” by changing the named geography and retaining the product, period and measure.

| Planner turn | Which values to use |
| --- | --- |
| “Where are we now?” before an edit | Read the saved baseline. Capture the touched cells and relevant totals at source precision. |
| “Move 250 from East to West. What does that do to the total?” | Run the decrease and increase in order on the same draft. Read the resulting revision and verify each leg against its starting value. Report both destination values and the parent total. For a transfer within one parent, the expected parent change is zero. |
| “What would that do to profit?” while the draft is open | Read the formula measure at the same coordinates using `values=both`. Answer with measured before and after values. Keep the draft available. If the planner asks what is *already saved*, use a separate saved read and retain the proposal. |
| “Looks right, save it” | Apply the reviewed revision once, inspect verification and reopen as described above. Answer the next turn from the reopened baseline. A later edit starts a new cycle with its own preview and save intent. |

Keep one checkpoint per commit with the confirmed revision, net change for this save, cumulative change since opening, and expected and reopened values for the affected cells and totals. Count the net difference once per distinct input leaf. A transfer can succeed with a zero grand-total change, so verify both legs. If apply succeeded and reopening returns a transient engine error, retain the successful apply result and retry the reopen/read with bounded backoff. Resume subsequent edits after reconciliation. If the read remains unavailable, report “applied, fresh read pending” and the last verified checkpoint.

**Visual check from the 20-prompt session.** These are historical results from `actsheet`. Discover the layout and read fresh opening values for each new run. Four confirmed saves moved the Quantity Forecast grand total as follows.

| Saved checkpoint | Change in units | Reopened grand total |
| --- | ---: | ---: |
| Opening | | 4,772,896.23 |
| Add 600 US East and 400 US West | +1,000 | 4,773,896.23 |
| Transfer 250 from US East to US West | 0 | 4,773,896.23 |
| Add 300 Canada East and 200 Canada West | +500 | 4,774,396.23 |
| Remove 100 US West and add 50 Canada West | −50 | 4,774,346.23 |

To let the planner reproduce the check, name the measure, filters and exact row and column paths. In this run, select **Quantity Forecast** and **2026 → 4 (Q4) → October**. Expand **North America → country → region → Electronics → Premium**. These are the full paths with the shared parts omitted from the table. Values are in units, rounded to two decimals for display.

| Country → region | Opening | Reopened after the final save |
| --- | ---: | ---: |
| USA → US East | 3,490.42 | 3,840.42 |
| USA → US West | 3,500.60 | 4,050.60 |
| Canada → Canada East | 3,333.33 | 3,633.33 |
| Canada → Canada West | 3,333.33 | 3,583.33 |

On the **All** row with the full sheet in scope, October 2026 read **309,525.00**, the 2026 subtotal read **1,036,250.00**, and the all-period Grand Total read **4,774,346.23**. The opening grand total plus **1,450** units, the sum of the saved monthly detail cells, and the sum of the saved year subtotals each matched the final grand total to display precision. Identify these as values verified by Act readback when the planner is checking the visual independently.

## Recover without duplicating a change

Branch on the response `code` and structured `details`. Plain 400 validation failures have no code. Allocate, step deletion and apply are non-idempotent. On a timeout, inspect the act before deciding what remains to do.

| Response | Next action |
| --- | --- |
| `ACT_STEP_REJECTED` | Use `details.failedIndex`, `steps`, and `revision` to identify the retained prefix. Repair the failing step and send only it and the unexecuted suffix. Re-sending the whole batch can double the adjustment. |
| `ROW_NOT_FOUND`, `COLUMN_NOT_FOUND`, `MEASURE_NOT_FOUND`, `MEASURE_AMBIGUOUS` | Use candidates, members, and schema IDs to resolve exact matches. Ask if several candidates fit. On members the resolver code can be top-level. |
| `MEASURE_NOT_EDITABLE`, `COLUMN_MEASURE_NOT_FOUND`, `ENGINE_REJECTED` | Surface the missing measure/column combination or the engine's lock or rule reason. Preserve the target unless the user selects a valid alternative. |
| 400, `INVALID_STEP`, `TARGET_INVALID` | Repair the schema, units or non-finite value. For reset omit amount and unit. A percent unit on `set` is invalid. |
| `ACT_PREVIEW_TOO_LARGE`, `ACT_NO_STEPS`, `ACT_STEP_NOT_FOUND` | Switch to a file preview, explain the empty draft, or reread the current step list, respectively. |
| `ACT_REVISION_MISMATCH`, `ACT_BASE_DRIFTED` | For a stale revision, reread and re-preview. For drift, the API has written nothing. Release, reopen on current data, and rebuild from the planner's intent. Confirm the new preview. |
| `ACT_APPLY_REJECTED`, failed verification | A live apply can partially write. Report exactly what `details.applied` records on rejection, or the expected/actual mismatches on read-back. Reconcile live state before proposing further edits. |
| `ACT_APPLYING`, `ACT_APPLIED`, `ACT_REPLAY_FAILED` | Poll GET for in-flight apply. Read verification and release a finished act. Release and rebuild a draft that failed replay. |
| `ACT_VISUAL_NOT_FOUND`, `ACT_WRITE_PERMISSION_REQUIRED` | Surface the unavailable visual or missing write access. Retrying the same input or token cannot resolve it. |
| `ACT_NOT_FOUND` | Check item and act identity. For an expired draft, reopen and rebuild for a new preview. If a previous live apply had an unknown outcome, reconcile persisted values first. |
| `ACT_CAPACITY`, `ENGINE_BUSY` | Release your own unused sessions where applicable. For create, use bounded backoff (5, 15, 45 seconds). For a mutation, reconcile act status before resubmitting. |
| `ENGINE_DRAIN_TIMEOUT`, network timeout, `ENGINE_ERROR` | Read the act and check retained steps or verification. For uncertain apply outcomes, verify live target values before any retry. If live reads are unavailable, report the uncertainty. Surface engine notifications. A timed-out create may leave an unreachable session until expiry. |

## Item Act API contract

The following contract combines the supplied Item Act API Reference (November 25, 2026) and the ACT data route reference supplied December 7, 2026. Analytical metrics, copy operations and custom splits are client-side compositions of the documented routes.

### Transport and endpoint signatures

Use `https://<trusted host>/.../artifacts/{itemId}/CoreApi/v1/items/{itemId}/act` as the base. In Bruno this is `{{CORE_API_HOST}}/v1/items/{{ARTIFACT_ID}}/act`. The trusted Fabric host forwards the workload path to core-api in the untrusted container. Set these two request headers for **every Act route**, including `/data/`. This Bruno example reuses the artifact ID variable from the URL.

```http
Authorization: MwcToken <token>
x-ms-workload-resource-moniker: {{ARTIFACT_ID}}
```

The moniker value is the artifact's GUID (`itemId` in the URL). Set it from the item context when creating the act and send that same value on every poll, preview page, retry, and cleanup call. Without the moniker, requests for the same act can reach different nodes, and a node may have no record of the in-memory session. Send `Content-Type: application/json` for request bodies. The act identifies its visual, so the caller can omit `x-target-visual`. The suffixes below preserve the route's trailing slash where required.

| Method and suffix | Request | Successful response |
| --- | --- | --- |
| `POST /` | Optional body with numeric `visualId`. Omit on an item with one planning visual. | 201, act in `payload`, `status: "draft"`, `steps: []`, `revision: 0`. |
| `GET /{actId}/` | Act UUID scoped to the item. | 200, current act in `payload`, including schema and steps. |
| `GET /{actId}/members/` | Required `axis=row` or `axis=column`. Omit both parent selectors for root. Otherwise send either repeated `parent` labels in path order or one `parentId`. | 200, tree-ordered member list in `payload`. |
| `GET /{actId}/data/` | Read the open draft's grid using optional value, path, measure, depth and page selectors. | 200, binary Parquet. See [Data route contract](#data-route-contract). |
| `POST /{actId}/allocate/` | One `measure` and 1–100 ordered `steps` for that measure. | 200, updated act in `payload`. Results are attached to stored steps. Revision increments for the append. |
| `DELETE /{actId}/steps/{index}` | Zero-based step index. | 200, rebuilt act and incremented revision. Surviving steps are replayed on a fresh baseline and renumbered. |
| `GET /{actId}/preview/` | Optional `page`, `pageSize`, `format`. | 200, binary attachment or JSON page. See [Preview records and files](#preview-records-and-files). |
| `POST /{actId}/apply/` | The HTTP body is optional. This skill sends `{"expectedRevision":1}` with the actual confirmed revision in place of 1. Requires item write permission. | 200, act and read-back verification in `payload`. Inspect `status` even on 200. |
| `DELETE /{actId}/` | Release act and engine session. | 204, empty body. Previously persisted values remain in storage. |

The usual JSON success envelope contains `statusCode`, `message`, `payload`, and `limit` (the reference shows 100). Create omits `limit`. Use the preview body's fields or file headers for preview pagination. A Boom error provides `statusCode`, `error`, `message`, a stable `code`, and optional structured `details`. Dispatch on `code` when present and `statusCode` otherwise. Joi request validation can return a plain 400 for a malformed UUID, an unknown field, 101 steps, or an amount on reset.

### Act, member, and result fields

Opening an act snapshots every numeric cell of one visual in a process-local JetStream session. Draft writes stay in that session. Parent allocations flow to leaves and recompute ancestors, totals, and calculated measures. Apply uses a second, live engine session to persist the values resolved by the draft, waits for writeback, and reads the targets back. The baseline renews when deleting a step rebuilds the session.

| Object | Returned fields and meaning |
| --- | --- |
| Act identity and state | `actId` (UUID), `itemId`, numeric `visualId`, `sheet` with `id` and `displayName`, `status` (`draft`, `applying`, `applied`, or `failed`), `revision`, `createdAt`, `updatedAt`, `expiresAt`. The reference shows millisecond timestamps. |
| Schema | `schema.rowDimensions` and `schema.columnDimensions` contain objects with `id`, `label`, and `level`. `schema.measures` entries have `id`, `label`, `dataType`, `measureType`, and `editable`. For example, a numeric input can have `dataType: "Number"` and `measureType: "DataInput"`. Use `editable` for destination eligibility. |
| Act contents | Top-level `measures` lists the distinct measures already used in steps. Use `schema.measures` for discovery. `steps` is the ordered list. `applied` and `failure` appear only when set. |
| Member page | `axis`, `parent` (a resolved parent's `id` and `path`), `members`. Each member has `id`, `label`, `level`, `is_leaf`, and `children` (count). For example, `?axis=row&parent=USA&parent=Bikes` lists children under USA → Bikes. |
| Stored step | The submitted step fields plus `index`, `measure`, `addedAt`, and `result`. Use `result.previousValue` as the state immediately before that step, which can include earlier edits. |
| Step result | `rowId`, `columnId`, `columnWithMeasureId`, `measureId`, resolved `row` and `column` paths, `measure`, `isLeaf`, `previousValue`, `targetValue`, `operationUsed`, `allocationOperation`, and `notifications`. A reset can read back a null target. `allocationOperation` can also be null. |
| Actual operation | `operationUsed` can report `Direct` on a leaf, `EngineDefault` for an omitted parent distribution, the resolved distribution such as `ByWeight(column 2025)`, `Reset`, or `Replayed` after deleting a step. |
| Apply result | `applied.at`, `applied.drainedMs`, `applied.results` (one step result per step), and `applied.verification`. Each verification entry has `index`, `row`, `column`, `measure`, `expected`, `actual`, and `ok`. A read-back mismatch can yield status `failed` with HTTP 200. |

For example, an illustrative members response for a resolved year is:

```json
{
  "statusCode": 200,
  "message": "",
  "payload": {
    "axis": "column",
    "parent": {"id": "9034", "path": ["2026"]},
    "members": [{"id": "4339", "label": "Q1", "level": 2, "is_leaf": false, "children": 3}]
  },
  "limit": 100
}
```

### Data route contract

`GET /v1/items/{itemId}/act/{actId}/data/` reads full grid cells in a selected slice, including unchanged cells, empty cells and subtotals. It works on a new draft with zero steps. An ordinary successful read refreshes the idle expiry and leaves the steps and revision intact. Use the same user, tenant, item and moniker as create. Prerequisites are the server-side `Pln_CoreAPI_ItemActApi` flight and a CoreAPI deployment with the pinned JetStream addon's `act_data` support. Use the environment's resolved CoreAPI base. For Lumel Local retain the deployment's additional delegated-token header. Send no GET body. Parameter names and values are case-sensitive. Success is always binary Parquet; omit `format`.

| Query key | Meaning and limits |
| --- | --- |
| `values` | Default `draft`. `baseline` is the snapshot when the engine session opened. `draft` includes its ordered steps. `both` returns both states and their delta. For the latest saved view open a fresh Act and read baseline; retain a separate proposal when needed. |
| `row`, `column` | Repeat the key once per exact label, top down, to select **one path and its descendants** on that axis. Up to 16 labels of up to 512 characters. URL-encode each value. Omit the selector for all nodes. |
| `rowId`, `columnId` | One decimal ID of 1–20 digits instead of a path on that axis. Keep engine IDs as decimal strings or lossless 64-bit values. |
| `measure` | Repeat for several exact labels or IDs, up to 100 values of 1–256 characters. Omit for all measures. |
| `rowLevel`, `columnLevel` | Absolute depth 0–16, repeat up to 17 entries per axis. Combine with a subtree to select, for example, its direct children. Level 0 selects the grand total on that axis. A column path or column-level filter excludes visual-column measures; read those without column filters or select their own `columnId`. |
| `page`, `pageSize` | Zero-based page ≥0, default 0. Page size 1–30,000, default 30,000, possibly capped by `ACT_PREVIEW_MAX_PAGE_SIZE`. |

Examples relative to the open act: `data/?values=baseline&rowLevel=0&columnLevel=0`; `data/?values=both&measure=Forecast&measure=Net%20Revenue`; `data/?rowId=42&columnId=84` with discovered IDs. A sibling list encoded as repeated path labels selects the wrong coordinates. Native addon options such as `rows`, `columns`, plural `measures`, and `format=parquet` are invalid HTTP parameters.

Read HTTP 200 as `application/vnd.apache.parquet`. Check `x-act-total-cells` (selection count), `x-act-page`, `x-act-page-size` (effective), `x-act-has-more` and `x-act-revision`. Increment the page with identical filters and the effective size until has-more is false. Verify the decoded record count against the reported total. A valid empty selection has total zero. An out-of-range page can also be empty. Keep analysis reads on one revision across all pages **and** component queries. If the revision changes, discard mixed results and restart the affected analysis. Concurrent edits or replay following engine loss can change the baseline/revision.

Each record represents one cell: `row_id`, `column_id`, `column_with_measure_id`, `measure_id`, `row_<dimension>`, `col_<dimension>`, `date`, `is_subtotal`, `measure`, `value_type` and the requested value columns. Read `baseline_value`/`baseline_text` for baseline, `draft_value`/`draft_text` for draft, or all four plus `delta` for both. Numeric data uses the numeric column. Text, boolean (including false), datetime (ISO UTC to seconds) and select labels use the text column. Multi-select labels are comma-joined and can fall back to stored keys. An empty cell still has a type; formula errors can appear empty. For numeric data with `both`, delta is draft minus baseline with one empty side counted as zero. Two empty sides or non-numeric cells give an empty delta. Preserve the original nulls for presentation. The grid is returned in depth-first row, store/calendar column and visual measure order, followed by visual-column measures. Calculate at the selected grain and keep subtotals separate from their descendants.

Errors are JSON. A 400 means correct invalid ranges, combinations, UUIDs or unknown keys. For 422 unknown/ambiguous row, column or measure selectors, inspect the first failing selector, up to 50 candidates and the zero-based path element in `details.level` when present. Resolve against schema/members. A 403 `ACT_API_DISABLED` requires the tenant flight. For 404 `ACT_NOT_FOUND` check identity, release, expiry or process restart; open a new read session as appropriate. For 409 `ACT_APPLIED`/`ACT_FAILED`, open a fresh draft. On 422 `ACT_REPLAY_FAILED`, inspect and release. For 502 `ENGINE_ERROR`, inspect notifications. For 503 `ENGINE_BUSY`, `ACT_ENGINE_START_FAILED`, `ACT_ENGINE_LOST`, or 504 `ACT_ENGINE_TIMEOUT`, retry an available read with bounded backoff, then recheck revision and snapshot. If the deployed data route is unavailable, report the failed read. A zero-amount edit is unnecessary for a read-only analysis.

### Preview records and files

Every changed cell is one record across all measures and hierarchy levels. JSON uses the same field names as the file formats. Rows sort by row path, column path, and measure, placing parents before their descendants and grouping a cell's measures together.

| Column | Type | Interpretation |
| --- | --- | --- |
| `row_id`, `column_id`, `column_with_measure_id`, `measure_id` | string | Engine identifiers. Map `row_id` to `rowId` and `column_id` to `columnId` when addressing a later step. The measure-specific column identifier is a distinct field. |
| `row_<dimension>`, `col_<dimension>` | string | One label column per axis dimension in level order. Names use the dimension label lowercased with non-alphanumeric characters replaced by underscores, e.g. `State` gives `row_state`. Levels below the cell's node contain empty strings. |
| `date` | string | Time-based column date key, otherwise empty. |
| `is_subtotal` | bool | True when either axis is at a subtotal or total. False selects leaf cells. |
| `measure` | string | Visual's measure label. |
| `baseline_value`, `preview_value` | nullable double | Value at the baseline and after all draft steps. |
| `delta` | nullable double | Preview minus baseline, or null if either value is null. |

| Format | Body and paging |
| --- | --- |
| `format=parquet` (default) | Parquet attachment with one row group, `Content-Type: application/vnd.apache.parquet`. Compact for large diffs. Read with PyArrow, DuckDB, Polars, or Spark. |
| `format=arrow` | Arrow IPC stream attachment, `Content-Type: application/vnd.apache.arrow.stream`. Read with `tableFromIPC` from `apache-arrow` in JavaScript or an Arrow IPC reader in Rust. |
| `format=json` | JSON envelope. `payload` contains `cells`, `totalCells`, `page`, `pageSize`, `hasMore`, and `revision`. When the diff exceeds 1,000 changed cells, switch to a file format. |

Binary responses use `Content-Disposition: attachment; filename="act-<id>-p<page>.<ext>"`. Read `x-act-total-cells` for the full changed count, `x-act-page` and `x-act-page-size` for the effective slice, `x-act-has-more` for the next page, and `x-act-revision` for the draft revision used. Pages start at 0, page size defaults to 30000 and ranges from 1 to 30000. Page n starts at offset n × pageSize and ends before (n + 1) × pageSize, or at the end of the diff. Carry the first page's `x-act-revision` value forward on subsequent binary page requests and compare each response's revision. Restart from page 0 if it changes. For JSON compare `payload.revision` across pages.

For a concise impact summary, group leaf changes by measure and show the leaf with the largest absolute non-null `delta` within each relevant measure. Read page 0 with `GET /{actId}/preview/?format=parquet&page=0`. After saving the attachment locally as `p0.parquet`, `pyarrow.parquet.read_table("p0.parquet")` reads the records.

### HTTP errors and structured details

Use this table with [Recover without duplicating a change](#recover-without-duplicating-a-change). The route names correspond to the method-and-suffix table above.

| HTTP | Stable code | Where and what to inspect |
| --- | --- | --- |
| 409 | `ACT_VISUAL_REQUIRED` | Create. `details.sheets` lists candidates shaped as `{entityId, displayName, visuals: [{visualId}]}`. |
| 404 | `ACT_VISUAL_NOT_FOUND` | Create. The item has no planning visual or does not directly contain the selected one. |
| 503 | `ACT_CAPACITY` | Create. The process has reached its open-act limit. |
| 404 | `ACT_NOT_FOUND` | Any act-specific route. Unknown, released, expired, or belongs to another item. |
| 409 | `ACT_APPLIED` | Allocate, delete step, or apply on a finished act. |
| 409 | `ACT_APPLYING` | Allocate or delete step during apply. Poll the read-act route. |
| 422 | `ACT_STEP_REJECTED` | Allocate. `details.failedIndex`, `details.code`, `details.reason`, optional `details.candidates`, `details.steps`, and `details.revision` identify the failure and retained draft. |
| 404 | `ACT_STEP_NOT_FOUND` | Delete step. Index outside the current list. |
| 422 | `ACT_REPLAY_FAILED` | Delete step. One of the remaining steps failed replay and the act becomes `failed`. |
| 409 | `ACT_NO_STEPS` | Preview or apply before a step has run. |
| 413 | `ACT_PREVIEW_TOO_LARGE` | JSON preview exceeds the changed-cell limit. |
| 403 | `ACT_WRITE_PERMISSION_REQUIRED` | Apply requires write permission on the item. |
| 409 | `ACT_REVISION_MISMATCH` | Apply. `details.expected` and `details.actual` are revision numbers. |
| 409 | `ACT_BASE_DRIFTED` | Apply. `details.index`, `details.expected`, and `details.actual` identify the target and differing values. Only the first touch of each target is compared with live data. No write occurs and status stays `draft`. |
| 409 | `ACT_APPLY_REJECTED` | Apply. The act becomes `failed`. `details.applied` gives the steps persisted before refusal. |
| 503 | `ENGINE_BUSY` | Create, delete step, or apply. No engine slot within the queue wait. |
| 504 | `ENGINE_DRAIN_TIMEOUT` | Allocate or apply. The create route can also return 504 during initialization. The documented default drain timeout is 30 seconds. |
| 502 | `ENGINE_ERROR` | Engine initialization or request failure on any route. Inspect `details.notifications`. |

Within an allocate 422, read `details.code`. On the members route, an unresolved parent returns 422 with the row or column resolver code at the top level and `details.candidates`. `ROW_NOT_FOUND` and `COLUMN_NOT_FOUND` identify the failed hierarchy level. `MEASURE_NOT_FOUND` and `MEASURE_AMBIGUOUS` distinguish missing and duplicate measures. `MEASURE_NOT_EDITABLE` rejects a read-only target. `COLUMN_MEASURE_NOT_FOUND` means the column exists but does not expose the measure. `INVALID_STEP` denotes an accepted request shape with an invalid operation. `TARGET_INVALID` denotes a non-finite computed target. `ENGINE_REJECTED` carries the engine's reason for a lock, rule, or read-only cell.

**Timing and recovery.** The reference gives a typical apply window of 20–40 seconds and reports about 28 seconds spent draining in one test. Allow at least 90 seconds on the client. For capacity or engine-busy errors on create, use the three backoff intervals of 5, 15, and 45 seconds, then report the blocker. On `ENGINE_ERROR`, surface the notifications and retry at most once after reconciling any uncertain mutation. After a long idle period, read the act before apply. A timed-out create has no list-acts endpoint for recovering its ID. Open a new act if needed and allow the orphaned session to expire. On an apply timeout, read status and verification first. If still uncertain, establish the live values through an authorized read before retrying. A fresh, empty act has no changed-cell preview to use as a general value lookup.

### Agent tool bindings and example call order

The reference suggests six tool wrappers for a one-shot flow. These names are proposed client bindings. Add read-act and delete-step bindings for interactive edits, status checks, and recovery. Set `x-ms-workload-resource-moniker` in the shared HTTP request builder using the same `itemId` used to build that request's URL. Retain the item context alongside each returned `actId` so wrappers that accept only an act ID still send the correct artifact GUID.

| Proposed wrapper | HTTP binding |
| --- | --- |
| `act_create(itemId, visualId?)` | Create |
| `act_members(actId, axis, parent?)` | List members. Allow a parent path or discovered parent ID. |
| `act_data(actId, selectors, values, page, pageSize)` | Read Parquet cells and revision/paging headers. Preserve repeated query keys. |
| `act_allocate(actId, measure, steps[])` | Append steps |
| `act_preview(actId, page?, format?)` | Preview. Expose `pageSize` and revision metadata for paging. |
| `act_apply(actId, expectedRevision)` | Apply the explicitly confirmed revision |
| `act_release(actId)` | Release |

For the reference's Alaska example, assume a visual whose top-level rows are US states and whose columns are years. Open the act, resolve Alaska and both years, then submit this single allocate body. The empty row path targets all states for the second change.

```json
{
  "measure": "Number",
  "steps": [
    {"row": ["Alaska"], "column": ["2020"], "op": "add", "amount": 10, "unit": "percent"},
    {"row": [], "column": ["2021"], "op": "subtract", "amount": 500, "distribution": {"byWeight": {"column": ["2020"]}}}
  ]
}
```

Reconcile the preview, then follow the applicable [save authorization](#bind-the-save-to-the-review). When authorized, apply the checked revision, verify read-back, and release. If the planner discards the proposal, release the draft directly.

**Implementation provenance.** The source identifies core-api routes at `apps/core-api/src/modules/common/WorkloadService/components/workloadAct` and logic at `services/workloadAct` on `dev/mohanrd/act-api`. It identifies JetStream primitives at `packages/JetStream/packages/infobridge/src/act.rs` on `feat/jetstream-act-api`, the Bruno collection at `infra/planning-api/MWC/Act`, and the design record at `scratch/jetstream-act-api/spec.md`. These are optional maintainer references.
