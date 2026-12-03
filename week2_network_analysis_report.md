report = """
# Week 2 – Network Analysis Report

## Project
Deep Graph Network Analytics for Syndicated Fraud Detection

## Member 1 – Network Analysis

### 1. Objective
To explore the fraud network structure and identify
important entities using graph analytics.

### 2. Graph Construction
- Graph Library: NetworkX
- Graph Type: Undirected Graph
- Node Types: User, Device, IPAddress, Account

### 3. Network Metrics
- Degree Analysis
- Degree Centrality
- Betweenness Centrality
- Shortest Path Analysis
- Connected Components

### 4. Output Files
- network_summary.csv
- node_degree_analysis.csv
- degree_centrality.csv
- betweenness_centrality.csv
- shortest_path_analysis.csv

### 5. Conclusion
Network analysis helps identify highly connected
entities and structurally important bridge nodes.
These findings can support further fraud investigation.
"""

with open(
    "Project_3_Fraud_Graph_Analytics_Dataset/outputs/week2_network_analysis_report.md",
    "w",
    encoding="utf-8"
) as file:
    file.write(report)

print("Week 2 report created successfully!")
