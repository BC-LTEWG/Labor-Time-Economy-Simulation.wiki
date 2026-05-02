# An Agent-Based Simulation Model of a Post-Capitalist Labor-Time Economy: Decentralized Planning and Benefits Distribution

## Abstract

We present an agent-based simulation model of a post-capitalist economy based on labor-time accounting, in which goods are priced according to the socially necessary labor time needed &mdash; directly and indirectly &mdash; to produce them, and workers are compensated with non-exchangeable labor-time credits, with no surplus diverted to profit, no property or commodity rents, and no exploitation. The simulation was designed and implemented to explore two interconnected questions: how such an economy can be organized in a realistic, decentralized manner and how it can equitably distribute the benefits of technological productivity improvements.

The simulation models a cybernetically-designed supply chain, in which consumers, distributors, and producers interact through feedback signals. Firms manage inventory using demand signals, negotiate orders through accept-or-reject feedback loops, and facilitate the reallocation of workers to where they are most needed.

Simulating a flexible, decentralized economy of variable scale, we observe that the supply chain achieves stable production without central planning. Within this framework, we plan to investigate how feedback loops affect labor-time pricing under localized productivity improvements. In a separate simulation of 8 sectors over 10,000 cycles, we tested immediate versus delayed price recomputation triggered by firm-level efficiency thresholds. Delayed recomputation, triggered only when collective firm-level efficiency thresholds are met, preserves stable purchasing power across all sectors, validating a more equitable distribution mechanism.

## 1 Agent-Based Simulation Overview

Agent-based simulation (ABS) is a computational modeling paradigm in which a system is represented as a collection of autonomous, interacting entities known as agents. Rather than describing system-level behavior through aggregate equations, ABS models the local rules governing each individual agent and allows macro-level phenomena to emerge organically from their interactions. Each agent possesses a set of attributes — such as state variables, resource levels, or behavioral parameters — and a set of decision rules that govern how it perceives its environment and responds to stimuli from neighboring agents or the broader system. Agents are typically heterogeneous, meaning they may differ in their attributes and rules, and they act autonomously, meaning no central authority dictates their behavior. The simulation advances in discrete time steps, during which every agent evaluates its current state, applies its rules, and updates accordingly. A key strength of an ABS is its ability to capture emergent behavior: system-wide patterns that arise from local interactions and cannot be predicted from the properties of any single agent in isolation. Classic examples include urban traffic flow, the epidemiological spread, and the collapse of supply chains from localized inventory decisions. Agent-based simulation contrasts with two dominant alternatives in computational social science. Equation-based models like system dynamics or differential equation models, describe aggregate stocks and flows but obscure individual heterogeneity and discrete interactions. Game-theoretic models assume rational, optimizing agents with known constraints on information, which limits their realism in settings where agents have bounded rationality and incomplete knowledge. ABS relaxes both assumptions, allowing agents to follow simple heuristics, learn from experience, and operate under unconstrained uncertainty. In the context of this thesis, ABS provides the natural framework for modeling a decentralized labor-time economy. The economy is composed of heterogeneous agents: workers (who are also consumers), producers, and distributors, who coordinate through local feedback signals rather than a central planner. The macro-level properties of interest, including price stability, purchasing power equity, and the distribution of productivity gains, are emergent outcomes of these micro-level interactions. ABS therefore allows us to study whether a viable, equitable labor-time economy can arise from decentralized organization, without neglecting the coordination challenges that such a system must overcome in practice.

## 2 Literature Review

### 2.1 Labor-Time Economics and Post-Capitalist Theory

The theoretical foundation of this thesis draws on the labor theory of value, which holds that the value of a commodity is determined by the socially necessary labor time required to produce it. This idea, developed extensively in classical political economy (Smith, 1776; Marx, 1867), forms the basis of labor-time economics, a system in which prices reflect production costs in terms of labor rather than market-determined exchange values. The Group of International Communists (GIC 1930, 1936) provides one of the most concrete descriptions of this framework, outlining a system of production and distribution in which workers receive credits corresponding to their labor contributions and spend them on goods and services priced at their labor cost. This model eliminates profit and rent as categories entirely, with all productive output returning to workers as consumption. Unlike market socialist or centrally planned alternatives, a labor-time economy resolves the problem of ensuring that supply meets demand, not through price signals or top-down directives, but through a direct and transparent link between contribution and compensation.

**[Say something here about plans:
- Firms follow plans, but the plans are created by the firms themselves, individually, rather than by a central authority.
- Firms are assumed to be run democratically by their workers.
- A plan consists of a product name, a quantity to be produced or distributed, and a budget, denominated in hours of labor.
  - The budget contains line items for fixed capital (plant, machinery, and tools), input goods (such as raw materials), and direct living labor.
  - The budget also includes a line that the GIC calls _prd_, which is the additive inverse of the sum of the three input lines, and which represents the _debt to society_ implied by the plan &mdash; the firm's _promise_ to perform the work that the plan envisions.
  - When the firm's output is consumed, the consuming party transfers labor-time credits to the firm, which then adds that amount to _prd_, bringing it closer to 0. The _prd_ line thus records the degree to which the firm's output has indeed been consumed, showing that the work done was indeed needed to be done.
  - If all goes well, when a firm finishes working on a plan, the three input lines are reduced to 0. When the output from the plan is taken up by those who will use it, _prd_ is brought back up to 0.]**

### 2.2 Cybernetics and Feedback Control Systems

The organizational design of the simulation is grounded in cybernetics — the study of regulatory systems and feedback-driven control. Beer (1995) developed the Viable System Model (VSM), which describes how complex organizations can maintain stability and adaptability through nested hierarchies of feedback loops. In a VSM-inspired design, no central authority needs complete information; instead, each subsystem monitors its own state and communicates deviations to adjacent levels. This principle directly informs the supply chain architecture of our simulation, where producers, distributors, and workers regulate themselves through demand signals, busyness measures, and order accept/reject cycles, rather than receiving instructions from a central planner. As it happens, our choice of ABS as our modeling method fits this theoretical approach strikingl well. Law (2014) shows how ABS is especially well suitded to modeling such feedback-driven systems, enabling the observation of emergent behavior.

### 2.3 Agent-Based Simulation in Economics

Agent-based simulation has become an increasingly prominent tool for modeling economic systems, particularly those involving heterogeneous actors, decentralized coordination, and emergent phenomena that cannot be captured by representative-agent **[PLEASE CLARIFY]** or equilibrium models. Tesfatsion and Judd (2006) establish the foundations of agent-based computational economics, arguing that bottom-up simulation is uniquely suited to studying how macro-level economic patterns arise from micro-level interactions. This approach has been applied to model financial markets, supply chains, labor markets, and institutional change. Notably, agent-based models do not require assumptions of perfect rationality or market clearing, making them well-suited to the kind of cybernetically organized, non-market economy modeled in this thesis. The decentralized pull-based supply chain we simulate — in which firms order only what they need in response to downstream demand — mirrors the Kanban and lean manufacturing systems studied extensively in the operations research literature.

### 2.4 Productivity, Innovation, and Firm-Level Efficiency

A central concern of this thesis is how productivity gains at the firm level should be distributed across an economy. Toivanen and Väänänen (2023) find that innovation and labor market outcomes are deeply intertwined, with technological improvement generating both gains in output and disruptions in employment and wage structures. Martinsson (2022) provides micro-level evidence from Swedish manufacturing linking patent quality and productivity improvements to firm-level outcomes, highlighting that the benefits of innovation are unevenly distributed in capitalist settings. The problem of worker incentives for innovation is well-documented: Kesting and Kappe (2020) show that employee-driven innovation is strongly correlated with workplace conditions that give workers genuine agency over production decisions. IdeaWake (2023) documents Toyota's suggestion program as a real-world example of workers voluntarily contributing productivity improvements when they are not penalized for doing so — a finding that motivates the core design question of this thesis: how to structure a labor-time economy so that firm-level productivity gains benefit all workers rather than concentrating advantages in the most efficient sectors.

## 3. Methods

### 3.1 Simulation Overview

The methodology of this thesis comprises two agent-based simulations implemented in C++, both modeling aspects of a labor-time economy. The first, referred to as the Supply-Demand Signals Simulation (SDSS), models a cybernetically designed supply chain of variable scale, investigating how stable production and pricing can emerge from local feedback interactions between firms and consumers without central planning. The second, referred to as the Productivity-Incentives Simulation (PIS), fixes the economy at 8 sectors over 10,000 cycles and investigates how firm-level productivity gains should be redistributed to preserve purchasing power equity across all workers. Together, the SDSS and PIS address the two core questions of this thesis: how a labor-time economy can be organized, and how it can equitably distribute the benefits of technological improvement.

Both simulations share a common architectural foundation. The economy is modeled as a collection of heterogeneous agents organized into a cybernetic hierarchy, communicating through positive and negative feedback signals rather than receiving instructions from a central authority. Prices are denominated in labor-time units, and workers are compensated in non-exchangeable labor-time credits redeemable solely for consumption. Both simulations advance in discrete time steps, during which each agent evaluates its current state, processes incoming signals, and updates its behavior accordingly.

### 3.2 Agent Design

#### 3.2.1 People

People represent the worker-consumer agents at the base of the supply chain. Each Person is characterized by a set of attributes including labor ability, health, and a consumption basket representing their needs across sectors. At each time step, a Person shops from Distributors according to their needs, exchanging labor-time credits for goods. Their labor ability and health jointly determine the rate at which they can execute production or distribution plans, and Firms collect data on these attributes to predict how long a given plan will take to complete. People also participate in the societal busyness measure — a running average of how long workers are actively engaged versus on standby — which feeds back into the length of the working day.

#### 3.2.2 Distributors

Distributors sit between Producers and People in the supply chain hierarchy. They receive demand signals from People as goods are depleted from their inventory, and use these signals to place orders with Producers. A Distributor's order to a Producer takes the form of a quantity and deadline pair calibrated to exactly match the rate at which its inventory is being depleted, implementing a pull-based replenishment system that prevents overproduction and waste. Distributors also participate in plans, employing workers to execute distribution tasks, and report labor-time expenditure data to the Price Controller.

#### 3.2.3 Producers

Producers convert inputs, machinery, and labor into outputs, forming the productive core of the supply chain. Like Distributors, they receive orders from downstream agents and place orders with upstream Producers for their own inputs. Upon receiving an order, a Producer computes a predicted turnaround time based on its current labor capacity and inventory levels, and sends either an accept signal — along with the predicted completion time — or a reject signal to the ordering firm. If a Producer cannot find any accepting upstream supplier at its requested order size, it scales down its order iteratively in a feedback loop until a supplier can be found. Producers also report the precise labor time expended per unit of output to the Price Controller, enabling continuous price updating.

#### 3.2.4 Price Controller

The Price Controller is the sole centralized component of the simulation, but operates in a limited and reactive capacity rather than as a top-down planner. It continuously receives discrete reports from Firms on the labor time expended to produce each good, and uses these reports to update the socially necessary labor time — and therefore the price — of each product. Rather than recomputing the full Leontief input-output system at every time step, the Price Controller updates only the relevant row and column of the solution when a new report arrives, making it computationally efficient and responsive to real-time changes in production. In the PIS, the Price Controller also implements the recomputation threshold mechanism, triggering economy-wide price and wage adjustments only when at least 4 firms in a sector achieve at least 4% efficiency gains.

### 3.3 Feedback Mechanisms

#### 3.3.1 Demand Signals and Inventory Management

Demand signals are the primary coordination mechanism in the SDSS. When a downstream agent — either a Person or a Distributor — consumes goods from a Firm's inventory, it generates a demand signal proportional to the rate of depletion. Firms use this signal to calibrate their outgoing orders to Producers, matching order size and deadline to the observed depletion rate. This creates an efficient pull force that propagates upstream through the supply chain, ensuring that each level of production responds to actual downstream consumption rather than forecasted demand. The result is a Kanban-style system that naturally tends toward equilibrium between overproduction and underproduction.

#### 3.3.2 Inter-Firm Labor Transfer

When a Firm initiates a production plan but cannot source sufficient labor from the unemployed population alone, it broadcasts a labor request signal specifying the quantity of workers needed. Other Firms evaluate their own busyness — a measure of how long their workers are actively engaged relative to standby time — and respond with a list of transferable workers if their busyness is sufficiently low. If the requesting Firm approves the proposed transfer, the workers are reassigned for the duration of the plan. This mechanism distributes labor across the economy in response to local shortages without requiring a central labor allocation authority.

#### 3.3.3 Societal Busyness and Workday Length

The length of the working day is itself a feedback-driven variable in the SDSS. The simulation tracks societal busyness — the population-wide average of worker activity relative to standby time — and adjusts the working day length accordingly. If societal busyness is too low, indicating widespread underutilization, the working day is shortened to concentrate demand for labor. If busyness is too high, risking labor shortages where every worker is already occupied, the working day is extended. An inefficiency-of-work parameter is used to tune the system toward a target busyness level that maintains a sufficiently large standby population to absorb demand spikes.

### 3.4 Productivity Redistribution (PIS)

The PIS isolates the question of how firm-level productivity gains should propagate through the price and wage system. Eight sectors are simulated over 10,000 discrete cycles, representing approximately 27 years of economic activity. Innovation within each sector follows a Poisson distribution with a base probability of 15% and a variance of 1%, generating productivity improvements of between 1% and 20% per innovation event, with parameters calibrated to Toyota production data to reflect realistic rates of incremental improvement.

Two redistribution mechanisms are tested. Under Solution A, prices and wages are adjusted immediately whenever any firm achieves a productivity improvement, so that the labor-time price of a good and the credits earned by workers in that sector fall in real time. Under Solution B, prices and wages are held constant until a collective threshold is met: at least 4 firms within a sector must achieve efficiency gains of at least 4% before an economy-wide price recomputation is triggered. The key metric evaluated across both conditions is purchasing power stability — whether workers in all sectors maintain proportional access to a standard basket of essential goods as productivity improvements accumulate over the simulation horizon.

## 4. Results

### 4.1 Productivity-Incentives Simulation (PIS)

The PIS yields clear and interpretable results across both redistribution mechanisms tested. Simulating 8 sectors over 10,000 cycles representing approximately 27 years of economic activity, the simulation reveals critical differences between immediate and delayed price and wage adjustment in response to firm-level productivity gains.

### 4.1.1 Solution A: Immediate Price and Wage Adjustment

Under Solution A, in which prices and wages are adjusted immediately whenever any firm achieves a productivity improvement, significant purchasing power disparities emerge across sectors. Workers in high-productivity sectors see their working hours drop from 8.0 to under 5.0, reflecting the reduced labor time required to produce their sector's goods. However, their budget allocation becomes increasingly skewed: goods in less productive sectors — most notably healthcare — do not decrease in price at the same rate, becoming disproportionately expensive relative to the reduced earnings of high-productivity workers. While the cost of a standard basket of essential goods falls to 4.777 labor-time hours under this mechanism, the distribution of that cost is highly uneven, creating a two-tier system in which workers in the most productive sectors are paradoxically least able to afford the same living standards as their less productive counterparts. This outcome is particularly perverse from the standpoint of a labor-time economy's core promise: rather than productivity gains benefiting all workers equally, they concentrate disadvantages in the sectors that innovate fastest.

### 4.1.2 Solution B: Delayed, Threshold-Triggered Recomputation

Under Solution B, in which economy-wide price and wage recomputation is triggered only when at least 4 firms in a sector achieve efficiency gains of at least 4%, workers maintain stable purchasing power as hours decline gradually from 8.0 to 7.0 over the full 10,000 cycle horizon. Budget allocation remains balanced across sectors throughout the simulation, with no sector becoming disproportionately expensive relative to others. The cost of a standard basket of essentials remains manageable at 6.953 labor-time hours by cycle 14, compared to an initial cost of 8.000 hours, maintaining proportional access to goods across all sectors regardless of which sectors innovate first or fastest.

### 4.1.3 Key Findings

The simulation results demonstrate that the mechanism by which productivity gains are redistributed has fundamental consequences for purchasing power equity in a labor-time economy. Immediate price and wage adjustment, while intuitive in its simplicity, produces a paradoxical outcome: workers in the most productive sectors are penalized for their sector's innovation, while workers in stagnant sectors maintain their purchasing power by virtue of their sector's lack of improvement. Delayed, threshold-triggered recomputation resolves this paradox by ensuring that no single sector bears the cost of its own productivity gains in isolation. Instead, price adjustments occur only once enough collective improvement has accumulated across the economy, distributing the benefits of innovation broadly rather than concentrating its costs narrowly. This validates Solution B as the more equitable mechanism and suggests that in any practical implementation of a labor-time economy, the timing and coordination of price recomputation must be treated as a core policy design decision rather than a secondary technical consideration.


## Notes
[^classical-econ]: Adam Smith, _The Wealth of Nations_ (Edinburgh, 1776). Karl Marx, _Capital_, vol. I (...).

Edits to Make:
- Change Firms to Producers
- 

