# Independent Set: NP-Completeness & Algorithms

**An interactive teaching tool for the Independent Set problem.** It proves the problem is NP-complete, runs a greedy heuristic and exact brute force step by step, and benchmarks how their cost grows.

Algorithms I course project (CLO-3, CLO-4, CLO-5).

**Open it:** https://hebadaher.github.io/independentset/

## The problem

Given an undirected graph G = (V, E) and an integer k, is there a set of at least k vertices in which no two are connected by an edge? It models choosing conflict-free items, such as tasks that cannot run at the same time or antennas that must not interfere.

## What the tool covers

| Tab | Content |
|---|---|
| 🔬 Visualizer | Enter a graph as an edge list (or pick a preset: cycle C₅, Petersen, K₃,₃, triangle, path P₆, a "greedy fails" graph), then watch **Greedy** or **Brute Force** decide vertex by vertex |
| 📚 Education | Formal definition, applications, algorithm design and complexity |
| 🔐 NP-Completeness | Step 1: Independent Set ∈ NP. Step 2: reduction **Vertex Cover ≤ₚ Independent Set**, with an interactive example |
| ⚖️ Comparison | Greedy O(n²) vs brute force O(2ⁿ·n²), including a counterexample where greedy misses the optimum |
| 📊 Benchmark | Measured operation counts and run time across graph sizes (brute force is limited to n ≤ 18) |

## Key points

- Greedy is fast but has **no proven approximation ratio**. Unless P = NP, Maximum Independent Set cannot be approximated within n^(1−ε) (Håstad, 1999).
- Brute force is exact but checks 2ⁿ subsets. That is about 10¹⁵ subsets for n = 50.

## Run it locally

It is a single self-contained `index.html` with no dependencies. Open it in any browser.

## Links

- **Repository:** https://github.com/HebaDaher/independentset
- **Live demo:** https://hebadaher.github.io/independentset/
- **Author:** [Heba Daher](https://github.com/HebaDaher) · Computer Science, Canadian University Dubai

## More projects by Heba

- [VERA](https://github.com/HebaDaher/vera-study): graduation project: verifiable, human-confirmed AI-assisted research data analysis (study tool + prototypes)
- [Square POS Sales](https://github.com/HebaDaher/square-pos-showcase): multi-shop sales and expense platform on Square, with live sync, MFA, an audit trail and 200+ tests
- [Meal Planner & Ingredient Checker](https://github.com/HebaDaher/meal-planner): HCI project: allergen and sugar checking for real packaged food, with usability tracking
- [SheetSender](https://github.com/HebaDaher/sheetsender): hosted web app that sends consented customers email or WhatsApp messages from one Excel file per shop
- [AI Medicine Recommender](https://github.com/HebaDaher/-ai-searching-for-medicine-part2-): Prolog knowledge base + Flask: ranks medicines by how many symptoms they match
- [0/1 Knapsack Visualizer](https://github.com/HebaDaher/01knapsack): animated dynamic-programming table, traceback and greedy counterexample
- [HCI Study Tool](https://github.com/HebaDaher/hci-study): interactive lessons on business-function analysis and screen design
- [File Transfer Application](https://github.com/HebaDaher/file-transfer-application): TCP client/server for uploading, downloading and listing files
- [Configurable FSM in VHDL](https://github.com/raafehmd/BCS-307-Digital-Systems-Project) (team project, BCS 307 Digital Systems): ROM-driven finite-state-machine core with four controllers. I worked on the vending-machine controller and its testbench, the traffic-light testbench and the configuration ROM
- [StreamVault](https://github.com/HebaDaher/StreamVault) (team project, Database course, Spring 2026): streaming and analytics web app with Java Servlets/JSP, MySQL and MongoDB. Original repository by Sara Ammar
