# Creative fatigue monitor

A daily pipeline I built for the growth team at a consumer app running paid acquisition on Meta and Google. It flags ad creatives whose performance is dropping off and uses Claude to turn the metrics into budget and creative recommendations. After the growth team started acting on them, CPA came down by about 5%.

The code and data belong to the company, so the figures below come from a version I rebuilt on synthetic data.

## Background

We usually had a few dozen creatives live at once. A creative that did well in its first week could be noticeably worse by week four, and the drop often showed up in CPA before anyone caught it. Checking by hand meant going through Meta and Google dashboards and comparing them with the MMP numbers, which took time and rarely matched.

## How it works

Every day the pipeline pulls user-level installs from the MMP, each attributed to the creative the user came through, along with creative-level cost, impressions and clicks from Meta and Google. It joins the two and calculates CTR, cost per install, cost per registration and cost per trial for each creative.

A creative is marked fatigued when its CTR has dropped significantly against its own first week (two-proportion z-test) and its cost per trial is up by at least 20%. Creatives that are slipping on one measure but not both are marked for watching.

Claude receives the computed metrics, never raw user rows, and writes the recommendations: which creatives to scale, hold, refresh or pause, and how to move budget between them. The fatigue status is settled before the model is called. The growth team gets the output as a daily report.

## Data handling

Platform install counts always run higher than the MMP's because Meta and Google include view-through and modelled installs. The pipeline checks that each channel's ratio stays within its usual range and only raises it when the ratio shifts.

The Meta ad account reports in US Pacific time, while the MMP logs in UTC and the team reads IST. Grouping installs by IST day put about half of Meta installs on a different day from the spend behind them, so installs are converted to each ad account's timezone before daily costs are calculated.

Trials are counted within three days of install. The most recent three days are excluded from trial metrics because those users haven't had the full window yet.

If a creative's matched MMP installs fall below half of what the platform reports, its install-based metrics are treated as unreliable. In the rebuild this happens to one Google creative whose name stops coming through to the MMP; its cost per trial looks almost seven times worse, but the cause is tracking, so it's held at its current budget and flagged instead of being marked fatigued.

The ETL maps each source's columns through a set of known aliases, so a renamed column or a change in timestamp format gets logged and handled. A required column going missing stops the run with an error.

## LLM output checks

Claude returns JSON in a fixed format and cites the numbers behind each recommendation. Before anything goes into the report, a validation step checks those numbers against the computed metrics (within 5%) and rejects unknown creative IDs, actions that conflict with a creative's status, and budget moves outside the limits (no increase to a channel's total spend, no single creative scaled by more than half its daily budget). Anything rejected is listed separately for review. This layer reflects how I'd set it up today.

## Results

The growth team used the daily report to decide which creatives to refresh or pause and where to move budget. Over the following period, CPA came down by about 5%. That figure is a before-and-after comparison; a holdout group would be the next step to measure how much of it came from the recommendations.

The theme comparison was one of the more useful outputs. In the rebuild, brand-ambassador creatives had the highest CTR of any theme (1.49%) but the highest cost per trial: ₹350, compared with ₹320 for creatives built around players' winnings. About 16% of ambassador installs started a trial, against 29% for the winnings creatives. Since budget recommendations use cost per trial, ambassador creatives landed at the bottom of the ranking.
