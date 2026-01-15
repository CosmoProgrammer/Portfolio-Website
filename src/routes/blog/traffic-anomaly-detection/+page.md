---
title: Urban Event Detection via Multimodal HGNNs
subtitle: "A Heterogeneous GNN Approach to Anticipating and Measuring Event-Driven Urban Surges"
date: January 13th, 2026
readTime: 5 min
---

<script>
	import Collapsible from '$lib/components/Collapsible.svelte';
    import BrooklynMap from '$lib/components/traffic-anomaly-detection/BrooklynMap.svelte';
    import TrafficCharts from '$lib/components/traffic-anomaly-detection/TrafficCharts.svelte';
    import BaselineAnalysis from '$lib/components/traffic-anomaly-detection/BaselineAnalysis.svelte';
    import GNNExplainer from '$lib/components/traffic-anomaly-detection/GNNExplainer.svelte';
    import GhostEventCaseStudies from '$lib/components/traffic-anomaly-detection/GhostEventCaseStudies.svelte';
    import zoneData from '$lib/data/traffic-anomaly-detection/selected_zones.json';
    import trafficData from '$lib/data/traffic-anomaly-detection/hourly_data_for_diagram.json';
    import anomalyData from '$lib/data/traffic-anomaly-detection/anomaly_graph_data.json';
</script>

<Collapsible title="Project Context">

I was scrolling on Instagram one day, and came across a post by an account called "[Diagram Chasing](https://www.instagram.com/diagramchasing/)". It was a beautiful map of the Bangalore Metro System (where I live), with all the metro lines marked in their respective colors on a honeycomb themed map. It grabbed my attention immediately, and I opened their blog post.

It was a quick read, not even five minutes, but was densely packed with information. They had filed a RTI (Right To Information) request with the Bangalore Metro Rail Corporation Limited for the data of the hourly ridership at every metro station in the city. And with this information, they had plotted numerous diagrams and graphs showing the data in many (pretty) ways, showcasing unexpected and hidden connections.

One of the lines in this stuck with me. "The largest unusual spike in ridership was observed on August 16th, coinciding with Krishna Janmashtami, which brought many people to ISKCON, near Mahalakshmi." This was nothing unexpected, of course people would go to that temple in droves on Krishna Janmashtami. You didn't need detailed metro ridership data to tell you that. But what about spikes in the data that didn't align with any holiday, festival or some other obvious event? These could be random popup markets, street fairs, impromptu music events. 

If I'm going out somewhere on Krishna Janmashtami, I know to avoid that particular route because of the crowd going to the temple. And that's a problem with these unplanned "ghost" events. An unexpected street show might be fun to go to, but it is definitely not fun if you're rushing to an appointment and find yourself stuck in a traffic jam in a route that's normally very clear.

I want to find these "ghost events" that turn normal, clear roads into a nightmare, and give commuters and traffic police an early warning before it's too late.

</Collapsible>

<Collapsible title="TLDR" subtitle="A heterogeneous GNN that fuses taxi trips and subway ridership around Barclays Center detects event‑driven traffic surges with roughly 90–100 minutes of lead time and ~23% better prediction error than traffic‑only models">

**The Problem:** Urban events like concerts, games and street fairs create sudden traffic surges. Commuters and traffic managers need early warning to reroute, but current systems depend heavily on live traffic data and planned schedules instead of event prediction and forecasting.
It is also important to remember that basic anomaly detection is often easy; quantification and directionality are the hard problems.

**The Solution:** Using a Heterogenous Graph Neural Network that fuses taxi trip counts and subway ridership data, I was able to detect and quantify event-driven traffic surges, around the Brooklyn's Barclays Center stadium with 90-100 minute lead time before major events. The model correctly identified not just scheduled NBA games (100% recall) but also unscheduled concerts, New Year's Eve, and holiday surges.

A heterogeneous GNN (different node types for roads vs. transit hubs) achieves 23% better prediction accuracy than traffic-only models and learns to distinguish event ingress from egress, critical for choosing the right traffic intervention.

| Model               | RMSE  | Event RMSE | Recall (for scheduled NBA games) | Mean Lead Time | Key Notes                                                          |
| ------------------- | ----- | ---------- | -------------------------------- | -------------- | ------------------------------------------------------------------ |
| A: MLP Traffic      | 68.20 | 107.04     | 100%                             | 99 min         | High error, noisy and false positive predictions                   |
| B: MLP Fusion       | 54.41 | 81.16      | 88%                              | 100 min        | Misses two games, experiences direction errors and false positives |
| C: GNN Traffic      | 61.13 | 87.96      | 100%                             | 88 min         | Confuses congestion with low flow                                  |
| D: Heterogenous GNN | 51.67 | 78.72      | 100%                             | 81 min         | Best accuracy + reliability                                        |

</Collapsible>

## Why GNNs?

At a high level overview, the problem seems relatively simple. We just need to keep an eye on the traffic, and sound an alarm when there is a spike. But in a metropolitan city like Bangalore, traffic spikes are the norm. Rush hours, weather, accidents, road closures all create surges. None of these are anomalies

>We don't need to answer "Is this road experiencing high traffic?" We need to answer "Is this traffic unusual given the time, day, surrounding roads, and transit activity?"

You might be thinking, "Why not just use a LSTM? Or a Transformer? Why graphs?"
Traditional time series models treat each entity independently. They struggle with cascading events that spread from a source into other roads and other areas. 

LSTMs fail because they treat each zone independently. They learn "Yeshwanthpur is busy at 6 PM on weekdays," but can't detect when three zones spike simultaneously, the signature of a centralized event.

Transformers help with long‑range temporal dependencies, but they still treat the input as a flat sequence. Road topology and transit structure are baked into the city, not into the time axis. On top of that, attention over long, high‑resolution traffic sequences gets expensive quickly.

ConvLSTMs fail because they require grid topology. Cities have irregular networks where distant zones connect via expressways or transit hubs. Treating Bengaluru as a pixel grid ignores how people actually move.

Graph Neural Networks fit this problem more naturally. Instead of a linear list of time series, the city becomes a graph: 
- Nodes represent zones, transit hubs etc.
- Edges represent relationships like neighboring zones, walkable connections between stations and zones, expressways connecting distant parts of the city etc.

When Vijayanagar sees unusual traffic, it sends that information to its neighbors. Rajajinagar can then ask, "Am I congested because of my own local event, or because Vijayanagar is overflowing into me?"

Also, modern GNN architectures are able to learn dynamic adjacency matrices (two areas might be highly correlated during the day, but don't influence each other during the night).

### Why Heterogenous Graphs?

Traffic and Subway data are fundamentally different types of data. For example, when a concert gets over, there is a surge in subway data but traffic data slows down because of congestion. 

Therefore, simply concatenating them into a single feature vector doesn't make sense, as this loses information. Worse, it can't distinguish ingress from egress. That directional information is essential for traffic management, as both require different measures to be taken.
Moreover, the actual subway station itself is present in a single particular zone, and affects some zones more than others.

A heterogeneous graph solves this by creating different node types:
- Zone nodes represent road traffic (taxi trips)
- Station nodes represent metro stations (subway ridership)

Now each node type has its own feature space. Moreover, the different edge types let the model learn the different weights for different relations like station → zone and zone ↔ zone.
This lets the model learn: "When the metro station sees 50% more exits at midnight, Zone A traffic spikes 40% but Zone B only 10%. Zone A is the primary route." If later, there is an event in Zone B, the model can easily tell that there is an anomaly.
## The Data

<div class="my-12 not-prose">
  <BrooklynMap {zoneData} {trafficData} />
</div>

I chose the Barclays Center stadium in New York City, because of the high availability of open data. The area surrounding the stadium also has many scheduled games, as well as other major events to test the model on.
### Event Ground Truth

For the proof of concept, I scraped the 41 Brooklyn Nets Home Games (<a href="https://www.basketball-reference.com/teams/BRK/2023_games.html" target="_blank" rel="noopener noreferrer" class="text-text-light dark:text-text-dark font-medium hover-underline transition-colors">Brooklyn Nets 2023 Game Schedule</a>) that happened in the stadium in the year 2023, covering two seasons. This includes the dates, start time and a rough measure of the attendance. 

In fact, I chose the stadium mainly because of these games. The NBA games provide a clean, high impact and repeating event that I can validate the model on before moving on to the more sparse and messy events.

| Data                      | Rows  | Date Range           | Coverage                                    |
| ------------------------- | ----- | -------------------- | ------------------------------------------- |
| FHV Trips (4 zones)       | 8,760 | Jan 1 – Dec 31, 2023 | 100%                                        |
| MTA Turnstile (1 station) | 8,759 | Jan 1 – Dec 31, 2023 | 99.99%                                      |
| Nets Home Games           | 41    | Jan 1 – Dec 31, 2023 | Test period: 17 games (Oct 2023 – Dec 2023) |

### Traffic Data

I selected four taxi zones within 1.5 km of the arena (<a href="https://www.kaggle.com/datasets/tahaberkterekli/nyc-taxi-zones-geospatial-data?resource=download" target="_blank" rel="noopener noreferrer" class="text-text-light dark:text-text-dark font-medium hover-underline transition-colors">NYC Taxi Zones Geospatial Data</a>):
- Park Slope (Zone 181) - 0 m from center
- Fort Greene (Zone 97) - 252 m from center
- Prospect Heights (Zone 189) - 436 m from center
- Boerum Hill (Zone 25) - 1004 m from center

For each zone, I collected hourly pickup counts from <a href="https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page" target="_blank" rel="noopener noreferrer" class="text-text-light dark:text-text-dark font-medium hover-underline transition-colors">High Volume FHV Trip Records (Uber/Lyft)</a> for all of 2023. To keep storage manageable, I used DuckDB with Parquet files, filtering to only these zones and aggregating to hourly counts. This also made it trivial to rerun the pipeline for other venues. I ended up with 8760 hourly snapshots across the four zones.

By aggregating to taxi zones instead of individual intersections, the models can ignore a lot of the noise and capture meaningful regional patterns and behavior. 

### Subway Data

I extracted <a href="https://data.ny.gov/Transportation/MTA-Subway-Hourly-Ridership-2020-2024/wujg-7c2s/about_data" target="_blank" rel="noopener noreferrer" class="text-text-light dark:text-text-dark font-medium hover-underline transition-colors">MTA turnstile data</a> from the Atlantic Av-Barclays Center station for 2023, aggregating to hourly entry counts (ridership).

However, this dataset has a critical limitation. The turnstile data captures only the ingress of people going into the station, and not people leaving the station. This creates an asymmetry in the data, as the subway only captures the people leaving after an event, and not the people arriving for the event.

There was another dataset that estimated the destinations of the riders, but this data was too sparse and did not cover most of the year. Hence, this model is trained on asymmetric data, and one can see this in the results as well.
## Exploratory Analysis and Baselines

<TrafficCharts trafficData={anomalyData} />

As you can see, zones respond differently in timing and magnitude. This heterogeneity justified a graph-based model. Spatial interactions clearly matter, and treating each zone independently would miss important signal.

| Baseline                | Method                                                                                                           | Result                                                                                                                                                               | Notes                                                                                                                                                               |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Rolling Mean +Threshold | 24-hour rolling mean and standard deviation. Flag anomaly if `z > 3`                                             | Detected almost no anomalies. Completely missed NBA games.                                                                                                           | Rolling windows adapt to gradual buildups. NBA games aren't impulsive shocks. They ramp up over hours, so the rolling mean "learns" the event as normal background. |
| Weekday-Hour Z-Score    | For each combination of (weekday, hour), compute historical mean and standard deviation. Flag anomaly if `z > 2` | Successfully detected Nets games. But also flagged busy Fridays, end-of-month peaks, and random Saturday nights. Many false positives, with zone-wise inconsistency. | This is the best non ML baseline. But it also predicts a lot of false positives, and is too sensitive. Moreover, it has no spatial coherence.                       |
| STL Decomposition       | Seasonal-Trend decomposition (STL) with 24-hour periodicity. Flag anomaly if residual `z > 2`                    | Massive over-flagging and detected events very late.                                                                                                                 | STL is pointwise. Urban events are multi-hour, structured, and anticipatory. By the time STL "notices," it's too late.                                              |

<BaselineAnalysis />

## The Hypothesis

**A Heterogenous Graph Model that uses both traffic data and public transport data like metro data is able to more accurately predict and quantify the magnitude of traffic anomalies caused by (planned/unplanned) events (eg: sports matches, concerts, fairs) compared to models using just traffic data**

It should also be noted that detection of an anomaly is often trivial. Even the simplest model can detect the NBA games, as seen in the baseline statistical models. However, quantifying the traffic is also important. This can help both the relevant authorities to make better planning decisions and the commuters to make more informed decisions.

To test this, I'm trained four different types of models.

| Model          | Traffic | Subway | Graph Structure | Purpose                       |
| -------------- | ------- | ------ | --------------- | ----------------------------- |
| A: MLP Traffic | ✓       | ✗      | ✗               | Baseline                      |
| B: MLP Fusion  | ✓       | ✓      | ✗               | Test if subway data helps     |
| C: GNN Traffic | ✓       | ✗      | ✓               | Test if graph structure helps |
| D: GNN Full    | ✓       | ✓      | ✓               | Test if fusion + graph helps  |
With these models, we can test the usefulness of both multimodal fusion and the spatial graph structure, and justify the use of the complex GNNs over a more simple model.

<GNNExplainer />

## Model Architectures and Training

### Models
#### Model A: Independent Traffic MLP
This is the baseline model. It's a basic Multilayer Perceptron that has access to the traffic data. It has two hidden layers and ignores both the subway infrastructure and the spatial relationships (connections) between zones.

#### Model B: Independent Fusion MLP
This MLP uses feature concatenation to make use of the subway ridership data. However, it still does not consider the spatial relationship between the zones. It also has two hidden layers.

### Model C: GNN without Subway Data
This is a Homogeneous Graph Neural Network. It uses two GraphSAGE layers to aggregate information from neighboring zones, allowing the model to learn spatial dependencies. However, it relies solely on traffic data and does not incorporate subway station information.

#### Model D: Heterogenous GNN with Subway Data
This is a Heterogenous Graph Neural Network. It uses two HeteroConv layers to process two different types of relation:
- `station → zone` (flows_to): Subway station influences the zone it's located in (Prospect Heights)
- `zone ↔ zone` (adjacent_to): Spatial proximity edges between neighboring zones

All the models get the past four hours of traffic and subway data (if needed) respectively, and are trained to predict the next hour of traffic.

### Experiment Results

All models were trained on 80% of 2023 data (7,004 hourly snapshots) and tested on the final quarter (1,752 snapshots, containing 17 Nets games). Training used MSE loss, Adam optimizer, 80 epochs on an RTX 4060 GPU.

|Model|RMSE|Event RMSE|NRMSE|
|---|---|---|---|
|A: MLP Traffic|68.20|107.04|20.80%|
|B: MLP Fusion|54.41|81.16|16.60%|
|C: GNN Traffic|61.13|87.96|18.65%|
|**D: GNN Full**|**51.67**|**78.72**|**15.76%**|
We can see that:
1. Adding subway data (Model B) provides **20% improvement** over traffic-only baseline (Model A)
2. Adding graph structure alone (Model C) provides **13% improvement** over baseline (Model A)
3. Graph structure helps WHEN combined with subway data (Model D), yielding **23% overall improvement** and **28% improvement** during events.

### Event Detection Performance

#### The NBA Games

For event detection, I computed normalized residuals `(actual - predicted) / std_train` and flagged anomalies above the 99.9th percentile of non-event training residuals.

First, for each of the 17 games, I checked if any zone triggered an anomaly within a two hour window around the game time. If so, I logged the lead time before the game start.

|Model|Recall|Mean Lead Time|Median Lead Time|
|---|---|---|---|
|A: MLP Traffic|100%|99 min|90 min|
|B: MLP Fusion|88%|100 min|90 min|
|C: GNN Traffic|100%|88 min|90 min|
|**D: GNN Full**|**100%**|**81 min**|**90 min**|

Model A detected all games with the second longest lead time, but has the least accuracy.

Model B missed 2 games (Recall 88%), despite having the best lead time. The subway data helps, but without spatial context, it sometimes adds noise.

Model C achieved 100% recall but slightly shorter lead time (88 min). The graph structure enforces spatial coherence.

Model D is the balanced winner, with 100% recall, strong accuracy (best RMSE), and 81-minute lead time. The slight reduction in lead time vs. Model A is worth the massive gain in prediction quality.

#### Why is Model D's Lead Time So Low?

If you recall, the subway data is inherently flawed. It only records the people entering the station but not the people leaving it. Therefore, the subway data only sees people leaving after a game but not the people arriving to watch it.

Model D sees that there is increased traffic, but the subway data remains consistent. It waits for a stronger signal before signaling an anomaly because of this, costing around 15 minutes of lead time. 

This is not a bad tradeoff to make. Losing 15 minutes of advanced warning to get more accurate and precise warning rather than a noisy early warning is worth it for emergency management. Also, adding the exit subway data is likely to increase the lead time of the warning by a significant amount.

#### The Ghost Events

This is the real test. Can the model detect non-game anomalies? 

I extracted the top 15 anomalies that did not match the timings of the scheduled matches, and manually inspected all the results. Here are the most interesting findings.
<!--
[For each case study, add a picture of the event]
###### Case Study 1: The Delayed Madonna Concert

Madonna performed at Barclays Center on Dec 13, 2023. The show was delayed by almost 3 hours and ended around 1:00 AM on Dec 14.

Detected by: Models C and D (correctly flagged as Actual &gt; Predicted)  
Missed by: Models A and B (flagged as Actual &lt; Predicted - wrong direction)

At 1:00 AM on a Thursday morning, thousands tried to leave simultaneously, creating gridlock. Model D saw this as a massive traffic surge (Actual &gt; Predicted). Models A and B saw cars barely moving and interpreted this as "low traffic", confusing speed with volume.
If you are, say, an Uber driver that accepted a pickup request from an user in the concert just before the concert ended, you might see low traffic at that moment on google maps. A correct, early warning (like from Model D) can help route drivers around the congestion, saving both time and fuel.
###### Case Study 2: The Lauryn Hill Egress

On October 19, 2023, Lauryn Hill performed with The Fugees at the Barclays Center.

Detected by: Model D (Score: 11.17)
Confused by: Model C (flagged as negative anomaly)

Similar to Madonna, midnight egress created a traffic jam. This time, Model C got the direction wrong, just like the MLPs did. Model D got it right.
Without subway data, even the spatial GNN couldn't differentiate "cars moving slowly" from "low traffic volume." The subway turnstile spike at midnight provided the important context.
###### Case Study 3: New Year's Eve

Detected by: All models

The models caught the massive surge of people heading to NYE parties and events at 7-8 PM on a Sunday. This is a true positive ingress detection on a weekend (lower baseline traffic, so the signal pops out clearly).

###### Case Study 4: Rod Wave Concert

Rod Wave performed at the Barclays Center on November 11, 2023.

Detected by: Models C and D
Missed by: Models A and B

The spatial models again outperformed the temporal only models. Models A and B only look at each zone's own history (slightly more busy Saturday evenings than normal), but Models C and D saw all the zones spiking at the same time, which is unusual. That spatial coherence is the signature of a centralized event, not random activity and transit.

###### Case Study 5: Daylight Saving Time

On Nov 5, 2023, at 2:00 AM, clocks fell back for Daylight Saving Time. This created a duplicate hour in the dataset, confusing the models.
-->
<GhostEventCaseStudies />

##### Key Insights

1. On weekdays, models successfully detect egress (midnight traffic jams) but often miss ingress (7 PM arrivals) because evening rush hour masks the signal. The subway data bias (no ingress counts) makes this worse.
2. On weekends, models successfully detect both ingress and egress because baseline traffic is lower, so event signals pop out clearly.
3. Model D vs. Model C: Model D better understands the direction of anomalies (surge vs. drop). Model C sometimes confuses congestion (high density, low speed) with low traffic. Model D is also able to quantify the anomalies more accurately and with more lead time, correctly ranking more popular concerts above the random gridlocks.

## Limitations and Next Steps

#### Data Limitations
1. **Egress Subway Data**: The MTA Subway data is currently missing logs of people exiting the subway. This creates an asymmetry in the data and confuses the fusion models using the subway data, making them slower to react.
2. **Zone Level Data**: Macroscopic approach smooths out the microscale traffic patterns. The models can't detect local events like single intersection closures or small accidents.

#### Next Steps
1. Find appropriate Egress Subway Data. Raw turnstile data has been removed from the website, and the MTA Origin-Destination (OD) dataset is too sparse, with only about 100 days of data in 2023. This will help provide earlier warnings.
2. Implement Graph Attention Networks instead of simple mean aggregation. Initial experiments with the Heterogeneous Graph Transformer (HGT) showed marginal improvement (RMSE 52.06 vs. 51.67) but increased complexity.
3. Integrate other mode of Public Transport as well, such as public buses, bike taxis etc.
4. Expand to a bigger geographical area.

## Conclusion

By fusing traffic flow data with subway ridership in a heterogenous GNN, I was able to achieve:
1. 23% better prediction accuracy than traffic-only baselines
2. 100% recall on detecting scheduled NBA games
3. 80+ minutes of early warning before events begin
4. Successful detection of unscheduled events (concerts, NYE) without labels or training.

Integrating public transit data with GNNs significantly outperforms traffic-only models. The GNNs are able to capture the complex dependencies in urban movement, and accurately act as an early warning system for both schedules and spontaneous events.