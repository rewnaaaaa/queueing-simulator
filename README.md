# Data Center Queueing & Reliability Simulator

Interactive web simulator for a data center networking project (Project #07).

🔗 **Live demo:** https://rewnaaaaa.github.io/queueing-simulator/

## Tasks covered
1. **Exponential distribution**: interarrival times generated with the inverse transform method, X = -ln(1 - U) / λ
2. **Poisson arrival process**: arrival counts per time window. Poisson depends on Exponential: if interarrival times are Exponential(λ), then arrivals in a window τ follow Poisson(λτ)
3. **Series system reliability**
4. **Three-state Markov chain**
5. **M/M/1 queue**: analytical metrics and discrete-event simulation
6. **M/M/c queue**: Erlang-C model with SLA analysis

## How to use
Open the live demo and change the inputs (λ, μ, number of servers, ...). All results and charts update automatically.
