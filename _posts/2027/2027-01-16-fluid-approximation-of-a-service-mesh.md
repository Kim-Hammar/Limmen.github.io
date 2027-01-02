---
title: Fluid Approximation of a Service Mesh
updated: 2027-01-16 10:00
---

A *fluid approximation* is a deterministic model of a stochastic system. In such a model, discrete quantities (e.g., the number of requests at a node) are treated as continuous quantities that evolve according to an ordinary differential equation (ODE). The approximation ignores the random fluctuations of the system and describes its average behavior. It is justified by a law of large numbers. As the scale of the system grows, the fluctuations become negligible in relation to the scale.

The basic idea can be explained with a system of $$N$$ identical servers, where $$Q_n(t)$$ is the number of jobs at server $$n$$. Tracking the number of jobs at each server requires a state with $$N$$ components, which is intractable when $$N$$ is large. To simplify, we instead track the fraction $$X^N_k(t)/N$$ of servers that have $$k$$ jobs, where

$$
X^N_k(t) = \sum_{n=1}^{N}\mathbf{1}\{Q_n(t)=k\}, \quad k=0,1,\ldots,K,
$$

is the number of such servers and $$K$$ is the maximum number of jobs at a server. These fractions describe how the jobs are distributed over the servers. Hence, they describe the state of the population of servers as a whole, without reference to individual servers. Quantities of interest can be computed from the fractions. For example, the average number of jobs per server is $$\sum_{k}kX^N_k(t)/N$$. In the limit $$N \rightarrow \infty$$, the fractions evolve according to an ODE.

This convergence is established by a theorem of Kurtz [1,2,3]. To state the theorem, let $$X^N(t)=(X^N_0(t),\ldots,X^N_K(t))$$ be the vector of counts. This vector is the state of the system and is assumed to be a continuous-time Markov chain. The theorem is not about the counts themselves, which grow with $$N$$, but about the fractions $$X^N(t)/N$$, which are between zero and one for all $$N$$. In the following, $$x=(x_0,\ldots,x_K)$$ denotes a value of the vector of fractions, i.e., $$x_k$$ is the fraction of servers with $$k$$ jobs.

Each transition of the Markov chain adds a vector $$\ell$$ to the state, which is called the *jump* of the transition. For example, when a job arrives at a server with $$k$$ jobs, the number of servers with $$k$$ jobs decreases by one and the number of servers with $$k+1$$ jobs increases by one. Hence, the jump $$\ell$$ of this transition is $$-1$$ in component $$k$$, $$1$$ in component $$k+1$$, and $$0$$ in all other components.

The theorem applies to a particular class of Markov chains, which are called *density dependent*. In such a chain, when the vector of fractions is $$x$$, each jump $$\ell$$ occurs at a rate of the form $$N\beta_{\ell}(x)$$, where $$\beta_{\ell}$$ is a given function. In other words, $$\beta_{\ell}(x)$$ is the rate of the jump divided by the number of servers, and it depends on the state only through the fractions. For example, if jobs arrive at the rate $$N\lambda$$ and each job is sent to a server that is selected at random, then a job arrives at a server with $$k$$ jobs at the rate $$N\lambda x_k$$. Hence, $$\beta_{\ell}(x)=\lambda x_k$$ for the jump $$\ell$$ above. Let

$$
F(x) = \sum_{\ell}\ell\beta_{\ell}(x)
$$

be the sum of the jumps multiplied by their rates, which is the mean rate at which the fractions change. Kurtz's theorem states that if $$F$$ is Lipschitz continuous and $$X^N(0)/N$$ converges to $$x(0)$$, then the vector of fractions $$X^N(t)/N$$ converges to the solution $$x(t)$$ of the ODE $$\dot{x}=F(x)$$, i.e., for every $$T>0$$ and $$\epsilon > 0$$,

$$
\lim_{N \rightarrow \infty}\mathbb{P}\left(\sup_{t \leq T}\left\lVert \frac{X^N(t)}{N}-x(t)\right\rVert > \epsilon\right) = 0.
$$

Hence, when $$N$$ is large, the number of servers with $$k$$ jobs at time $$t$$ is approximately $$Nx_k(t)$$.

In this blog post I describe how the service mesh that we studied in [4] can be modeled with a fluid approximation, which I obtain by applying Kurtz's theorem to a simple queueing model. This complements the previous posts, where the same system is modeled as a [layered queueing network](/layered-queueing-network-of-a-service-mesh), as a [queueing Petri net](/petri-net-model-of-a-service-mesh), with [network calculus](/network-calculus-model-of-a-service-mesh), and as a [loss network](/loss-network-model-of-a-service-mesh).

## The service mesh

The system in [4] is a web application with a service mesh backend, which is implemented with Kubernetes and Istio. It provides two services to clients: an information service $$S_1$$ and a compute service $$S_2$$. A service request first arrives at a front node, which runs the web application and routes the request to the service mesh. The mesh consists of four nodes, each of which is a Kubernetes pod. Nodes 1 and 3 run the microservices $$M_1$$ (a web service) and $$M_2$$ (a CPU-intensive compute service). Nodes 2 and 4 run the microservice $$M_3$$ (a database). Service $$S_1$$ invokes $$M_1$$, which in turn invokes $$M_3$$, and service $$S_2$$ invokes $$M_2$$. Hence, a request for $$S_1$$ is processed either by nodes $$1 \rightarrow 2$$ or by nodes $$3 \rightarrow 4$$, and a request for $$S_2$$ is processed either by node 1 or by node 3.

The system is described by the following variables:

- the load $$L_i$$ of service $$S_i$$ (requests per second);
- the probability $$B_i$$ that a request for service $$S_i$$ is blocked at the front node;
- the probability $$P_i$$ that a request for service $$S_i$$ is routed to node 1 (otherwise it is routed to node 3); and
- the CPU allocation $$C_j$$ of node $$j$$, which can be scaled for nodes 1 and 3.

The performance metric of interest is the response time $$R_i$$ of service $$S_i$$.

## The queueing model

Figure 1 shows the queueing model. Each microservice on each node is modeled as a pool of $$N$$ identical servers, which represent replicas of the microservice. A pool works as follows.

- Requests arrive at the pool according to a Poisson process with rate $$N\lambda$$, where $$\lambda$$ is the arrival rate per server. Each request is routed to a server that is selected uniformly at random.
- Each server processes its requests one at a time. The service times are exponentially distributed with mean $$1/\mu$$.
- A server holds at most $$K$$ requests, where $$K$$ is large. A request that is routed to a full server is rejected.

![Fig. 1](/assets/blog/2027/fluid/service_mesh_fluid.png "Queueing model of the service mesh in [4]."){: .center}

*Fig. 1: Queueing model of the service mesh in [4]. Each box is a pool of $$N$$ servers.*

**Parameters.** The pools differ only in the parameters $$\lambda$$ and $$\mu$$. In the model with $$N$$ servers per pool, the load of service $$S_i$$ is $$NL_i$$. Hence, the pool of microservice $$M_i$$ on node $$j \in \{1,3\}$$ has the arrival rate per server

$$
\lambda_{i1} = (1-B_i)P_iL_i, \quad \lambda_{i3} = (1-B_i)(1-P_i)L_i.
$$

Its mean service time is $$D_{M_i}/C_j$$, where $$D_{M_i}$$ is the service demand of the microservice and the CPU allocation $$C_j$$ is modeled as a speedup. The pool of the database $$M_3$$ on node $$j+1$$ serves the requests that have been completed by $$M_1$$ on node $$j$$. For simplicity, these requests are assumed to arrive according to a Poisson process with the rate $$\lambda_{1j}$$ per server, which is the case in steady state. The mean service time is $$N_{\mathrm{db}}D_{M_3}$$, where $$N_{\mathrm{db}}$$ is the mean number of database calls of a request and $$D_{M_3}$$ is the service demand of a call.

**State.** The natural state of a pool is the number of requests at each of its $$N$$ servers, which gives $$(K+1)^N$$ states. Following the idea above, the state is instead defined as $$X=(X_0,X_1,\ldots,X_K)$$, where $$X_k$$ is the number of servers in the pool that have $$k$$ requests. The corresponding vector of fractions is $$x=X/N$$.

**Transitions.** The state changes in two ways. First, a request arrives at a server with $$k<K$$ requests, after which the server has $$k+1$$ requests. Since a fraction $$x_k$$ of the arriving requests is routed to such servers, this transition occurs at the rate $$N\lambda x_k$$. Second, a server with $$k \geq 1$$ requests completes a request, after which it has $$k-1$$ requests. Since there are $$Nx_k$$ such servers and each of them completes requests at the rate $$\mu$$, this transition occurs at the rate $$N\mu x_k$$. In summary, the transitions are

$$
\begin{aligned}
&X \rightarrow X-e_k+e_{k+1} && \text{at rate } N\lambda x_k, && k=0,\ldots,K-1,\\
&X \rightarrow X-e_k+e_{k-1} && \text{at rate } N\mu x_k, && k=1,\ldots,K,
\end{aligned}
$$

where $$e_k$$ is the unit vector that corresponds to $$X_k$$. Hence, the rates are of the form $$N\beta_{\ell}(x)$$, where the functions $$\beta_{\ell}$$ are $$\lambda x_k$$ and $$\mu x_k$$, i.e., the Markov chain is density dependent.

## The fluid approximation

Since the functions $$\lambda x_k$$ and $$\mu x_k$$ are linear, the function $$F$$ is Lipschitz continuous and Kurtz's theorem applies. Adding the jumps multiplied by their rates gives the ODE

$$
\begin{aligned}
\dot{x}_0 &= \mu x_1-\lambda x_0,\\
\dot{x}_k &= \lambda x_{k-1}+\mu x_{k+1}-(\lambda+\mu)x_k, \quad k=1,\ldots,K-1,\\
\dot{x}_K &= \lambda x_{K-1}-\mu x_K.
\end{aligned}
$$

These equations have a simple interpretation. The fraction of servers with $$k$$ requests increases when a server with $$k-1$$ requests receives a request or a server with $$k+1$$ requests completes a request. It decreases when a server with $$k$$ requests receives or completes a request. By Kurtz's theorem, the vector of fractions $$X^N(t)/N$$ converges to the solution $$x(t)$$ of this ODE as $$N \rightarrow \infty$$. Figure 2 illustrates the convergence for a pool that starts empty. The distance between the sample paths and the fluid approximation decreases in proportion to $$1/\sqrt{N}$$ [2].

![Fig. 2](/assets/blog/2027/fluid/service_mesh_fluid_paths.png "Sample paths of the Markov chain and the fluid approximation."){: .center}

*Fig. 2: The mean number of requests per server in a pool that starts empty, for two sample paths of the Markov chain and for the fluid approximation $$\sum_{k}kx_k(t)$$. The parameters are $$\lambda=0.5$$, $$\mu=1$$, and $$K=30$$.*

## Equilibrium and response times

Setting the derivatives to zero gives $$\lambda x_k=\mu x_{k+1}$$ for all $$k$$. Hence, if $$\rho=\lambda/\mu<1$$, then the equilibrium of the fluid model in the limit $$K \rightarrow \infty$$ is

$$
x^{*}_k = (1-\rho)\rho^k, \quad k=0,1,\ldots
$$

In this equilibrium, the mean number of requests per server is $$\rho/(1-\rho)$$. By Little's law, the mean time that a request spends in the pool is this number divided by the arrival rate $$\lambda$$, which equals $$1/(\mu-\lambda)$$. Applying this result to the pools of the service mesh gives the times

$$
T_{ij} = \frac{1}{C_j/D_{M_i}-\lambda_{ij}}, \quad T_{3,j+1} = \frac{1}{1/(N_{\mathrm{db}}D_{M_3})-\lambda_{1j}}, \quad i \in \{1,2\}, \quad j \in \{1,3\},
$$

where $$T_{ij}$$ is the mean time that a request spends at microservice $$M_i$$ on node $$j$$. Hence, the response times in equilibrium are

$$
\begin{aligned}
R_1 &= P_1(T_{11}+T_{32})+(1-P_1)(T_{13}+T_{34}),\\
R_2 &= P_2T_{21}+(1-P_2)T_{23}.
\end{aligned}
$$

Beyond the equilibrium, the ODE describes how the system evolves over time, e.g., how the number of requests at the servers changes after a change of the load or of the CPU allocation $$C_j$$.

**Remark (mean-field models).** A fluid approximation where the state is the fraction of objects in each local state is known as a *mean-field* model [5]. In the model above, the servers do not interact, since the requests are routed at random. As a consequence, the ODE coincides with the Kolmogorov forward equation of a single server, i.e., $$x_k(t)$$ is also the probability that a given server has $$k$$ requests at time $$t$$. The same approach applies when the servers interact, e.g., when each request is routed to the shorter of two randomly selected queues. In that case, the rates are nonlinear functions of $$x$$ and the ODE is nonlinear.

## References

[1] T. G. Kurtz, "Solutions of Ordinary Differential Equations as Limits of Pure Jump Markov Processes," Journal of Applied Probability, vol. 7, no. 1, pp. 49–58, 1970.

[2] T. G. Kurtz, "Limit Theorems for Sequences of Jump Markov Processes Approximating Ordinary Differential Processes," Journal of Applied Probability, vol. 8, no. 2, pp. 344–356, 1971.

[3] S. N. Ethier and T. G. Kurtz, "Markov Processes: Characterization and Convergence," Wiley, 1986.

[4] K. Hammar and R. Stadler, "[Online Identification of IT Systems through Active Causal Learning](https://ieeexplore.ieee.org/document/11703783)," IEEE Transactions on Network and Service Management, 2026.

[5] M. Benaïm and J.-Y. Le Boudec, "A Class of Mean Field Interaction Models for Computer and Communication Systems," Performance Evaluation, vol. 65, no. 11–12, pp. 823–838, 2008.
