This page collects the performance of various solutions to the problems contained in Wireless Suite.

If you add your solution here, please include a link to your code.
You may also add a write-up describing your algorithm, displaying your learning curves, etc.

# Environments

## TimeFreqResourceAllocation-v0
On each episode of this environment, the agent must allocate N<sub>f</sub> downlink frequency resources to User Equipments (UEs). This takes place in a free-space scenario with K UEs, where each UE has specific traffic requirements (some require high guaranteed bit rates, others low packet delivery delays, etc.). This recreates a well-known case of OFDM resource allocation, where a MAC scheduler allocates frequency resources to UEs under different radio conditions.

* [Environment code](https://github.com/nokia/wireless-suite/blob/master/wireless/envs/time_freq_resource_allocation_v0.py)

|Rank| Agent        | Performance| Code | Write-up |
|--|--------------|-----------------------|----------|----------|
|0|CMAES | -1531    | [link](https://github.com/nokia/wireless-suite/tree/master/wireless/agents) |  | 
|0|Round Robin IfTraffic | -3284    | [link](https://github.com/nokia/wireless-suite/blob/master/wireless/agents/round_robin_agent.py) |  | 