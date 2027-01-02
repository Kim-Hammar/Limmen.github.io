---
title: Fluid Approximation of a Service Mesh
updated: 2027-01-16 10:00
---

A *fluid approximation* is a deterministic model of a stochastic system. In such a model, discrete quantities (e.g., the number of requests at a node) are treated as continuous quantities that evolve according to an ordinary differential equation (ODE). The approximation ignores the random fluctuations of the system and describes its average behavior. It is justified by a law of large numbers. As the scale of the system grows, the fluctuations become negligible in relation to the scale.

The approximation is derived through a scaling argument. Consider a stochastic model of a system whose state is a vector of counts. The model is extended to a sequence of models $$X^1(t),X^2(t),\ldots$$, where the parameter $$N$$ multiplies the size of the system, i.e., the counts of the $$N$$th model are approximately $$N$$ times as large as the counts of the first model. For example, in a queueing system, the state is the number of requests at each node, and the $$N$$th model has $$N$$ times as many servers and $$N$$ times as many arrivals per second as the first model. As a consequence, it has approximately $$N$$ times as many requests.

Since the state $$X^N(t)$$ grows with $$N$$, it has no limit as $$N \rightarrow \infty$$. To obtain a limit, the state is divided by $$N$$. The resulting scaled state $$X^N(t)/N$$ measures the state in relation to the size of the system (e.g., the number of requests in relation to the number of servers) and does not grow with $$N$$. The division also removes the randomness, in the same way as the average in the law of large numbers. A sum of $$N$$ independent random variables grows with $$N$$, but its random fluctuations grow more slowly than the sum. Hence, when the sum is divided by $$N$$, the fluctuations shrink to zero and the result converges to a constant. Similarly, the fluctuations of the state $$X^N(t)$$ grow more slowly than the state itself, which means that the fluctuations of the scaled state shrink to zero as $$N \rightarrow \infty$$. In this limit, the scaled state is deterministic and is given by the solution $$x(t)$$ of an ODE. The fluid approximation of the $$N$$th model is then $$X^N(t) \approx Nx(t)$$.

This argument is made precise by a theorem of Kurtz [1,2,3]. Suppose that each model is a continuous-time Markov chain. A transition of the chain changes the state from $$X$$ to $$X+\ell$$, where the vector $$\ell$$ is called the *jump* of the transition. Suppose further that the $$N$$th chain makes the jump $$\ell$$ at the rate $$N\beta_{\ell}(X/N)$$, where $$\beta_{\ell}$$ is a given function for each jump $$\ell$$. This function takes the scaled state as input and returns the rate of the jump in the first model, and the rate in the $$N$$th model is $$N$$ times as large. For example, consider a queue where the $$N$$th model has the arrival rate $$N\lambda$$ and $$Nc$$ servers, each of which has the service rate $$\mu$$. An arrival is the jump $$\ell=1$$, which has the rate $$N\lambda$$, i.e., $$\beta_{1}(x)=\lambda$$. A departure is the jump $$\ell=-1$$, which has the rate $$\mu\min\{X,Nc\}=N\mu\min\{X/N,c\}$$, i.e., $$\beta_{-1}(x)=\mu\min\{x,c\}$$.

Let

$$
F(x) = \sum_{\ell}\ell\beta_{\ell}(x)
$$

be the sum of the jumps multiplied by their rates, i.e., the mean rate of change of the scaled state. Kurtz's theorem states that if $$F$$ is Lipschitz continuous and $$X^N(0)/N \rightarrow x_0$$, then the scaled state $$X^N(t)/N$$ converges to the solution $$x(t)$$ of the ODE $$\dot{x}=F(x)$$ with $$x(0)=x_0$$. Specifically, for every $$T>0$$ and $$\epsilon > 0$$,

$$
\lim_{N \rightarrow \infty}\mathbb{P}\left(\sup_{t \leq T}\left\lVert \frac{X^N(t)}{N}-x(t)\right\rVert > \epsilon\right) = 0.
$$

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

The fluid approximation is derived from the queueing model in Fig. 1, where the jobs are the service requests. As in a classical queueing network, the state of the model is the number of jobs at each station. Since the requests for the two services have different service demands and different routes, they are counted separately, i.e., the state is

$$
X = (X_{11},X_{21},X_{12},X_{13},X_{23},X_{14}),
$$

where $$X_{ik}$$ is the number of requests for service $$S_i$$ that have arrived at node $$k$$ and have not yet been completed. Under the assumptions below, the state is a continuous-time Markov chain.

![Fig. 1](/assets/blog/2027/fluid/service_mesh_fluid.png "Queueing model of the service mesh in [4]."){: .center}

*Fig. 1: Queueing model of the service mesh in [4].*

**Arrivals.** Requests for service $$S_i$$ arrive at node $$j \in \{1,3\}$$ according to a Poisson process with the rate

$$
\lambda_{i1} = (1-B_i)P_iL_i, \quad \lambda_{i3} = (1-B_i)(1-P_i)L_i.
$$

The front node is assumed to block and route requests without delay.

**Service.** Node $$k$$ has $$C_k$$ cores and a request can use at most one core. If the node has more requests than cores, then the cores are shared equally among the requests. Hence, each request at node $$k$$ is processed by

$$
g_k(X) = \min\left\{1,\frac{C_k}{n_k}\right\}
$$

cores, where $$n_k$$ is the number of requests at the node, i.e., $$n_j=X_{1j}+X_{2j}$$ and $$n_{j+1}=X_{1,j+1}$$ for $$j \in \{1,3\}$$. The service demands are exponentially distributed. A request for service $$S_i$$ has the mean demand $$D_{M_i}$$ core-seconds at node $$j \in \{1,3\}$$. A request for service $$S_1$$ then moves to the database on node $$j+1$$, where it has the mean demand $$N_{\mathrm{db}}D_{M_3}$$ core-seconds. The corresponding service rates are $$\mu_1=1/D_{M_1}$$, $$\mu_2=1/D_{M_2}$$, and $$\mu_3=1/(N_{\mathrm{db}}D_{M_3})$$.

**Transitions.** Given these assumptions, the Markov chain has the following transitions for $$j \in \{1,3\}$$:

$$
\begin{aligned}
&X \rightarrow X+e_{ij} && \text{at rate } \lambda_{ij} && (S_i \text{ arrives at node } j),\\
&X \rightarrow X-e_{1j}+e_{1,j+1} && \text{at rate } \mu_1X_{1j}g_j(X) && (S_1 \text{ moves to node } j+1),\\
&X \rightarrow X-e_{2j} && \text{at rate } \mu_2X_{2j}g_j(X) && (S_2 \text{ leaves}),\\
&X \rightarrow X-e_{1,j+1} && \text{at rate } \mu_3X_{1,j+1}g_{j+1}(X) && (S_1 \text{ leaves}),
\end{aligned}
$$

where $$e_{ik}$$ is the unit vector that corresponds to $$X_{ik}$$.

## The fluid approximation

To apply Kurtz's theorem, let the $$N$$th system be the system above with $$N$$ times the arrival rates and $$N$$ times the cores, i.e., the arrival rates are $$N\lambda_{ij}$$ and node $$k$$ has $$NC_k$$ cores. Hence, $$N=1$$ is the original system and a larger $$N$$ means a larger system with the same ratio between load and capacity [5]. Since $$g_k$$ depends only on the ratio between the number of cores and the number of requests, the transition rates of the $$N$$th system are $$N$$ times the rates above, evaluated at the scaled state $$x=X^N/N$$. For example, the second rate is $$N\mu_1x_{1j}g_j(x)$$. Since these rates are Lipschitz continuous in $$x$$, Kurtz's theorem applies and $$X^N(t)/N$$ converges to the solution of the ODE

$$
\begin{aligned}
\dot{x}_{1j} &= \lambda_{1j}-\mu_1x_{1j}g_j(x),\\
\dot{x}_{2j} &= \lambda_{2j}-\mu_2x_{2j}g_j(x),\\
\dot{x}_{1,j+1} &= \mu_1x_{1j}g_j(x)-\mu_3x_{1,j+1}g_{j+1}(x),
\end{aligned}
$$

for $$j \in \{1,3\}$$. Each equation states that the number of requests changes at the rate of arrivals minus the rate of completions. The equations keep their form if the state, the arrival rates, and the numbers of cores are multiplied by $$N$$. Hence, they can be applied directly to the original system, in which case they are accurate if the load and the numbers of cores are large.

Figure 2 illustrates the convergence for node 1, which starts with a backlog of requests. The distance between the scaled state and the fluid approximation decreases in proportion to $$1/\sqrt{N}$$ [2,5].

![Fig. 2](/assets/blog/2027/fluid/service_mesh_fluid_paths.png "Sample paths of the Markov chain and the fluid approximation."){: .center}

*Fig. 2: The scaled number of requests at node 1 for two sample paths of the Markov chain and for the fluid approximation. The parameters are $$\lambda_{11}=4$$, $$\lambda_{21}=0.8$$, $$D_{M_1}=0.1$$, $$D_{M_2}=1$$, $$C_1=2$$, and $$x_{11}(0)=x_{21}(0)=4$$.*

## Overload and equilibrium

**Overload.** Let $$\rho_j=\lambda_{1j}D_{M_1}+\lambda_{2j}D_{M_2}$$ be the rate at which work arrives at node $$j \in \{1,3\}$$ (core-seconds per second) and let $$w_j=x_{1j}D_{M_1}+x_{2j}D_{M_2}$$ be the amount of work at the node (core-seconds). The fluid model gives

$$
\dot{w}_j = \rho_j-\min\{x_{1j}+x_{2j},C_j\},
$$

i.e., work is completed at a rate that equals the number of busy cores. Hence, when the node has more requests than cores, the backlog of work grows at the rate $$\rho_j-C_j$$ if $$\rho_j>C_j$$ and is drained at the rate $$C_j-\rho_j$$ if $$\rho_j<C_j$$. This is the same stability condition as in the network calculus model.

**Equilibrium.** If $$\rho_j<C_j$$ and $$\lambda_{1j}N_{\mathrm{db}}D_{M_3}<C_{j+1}$$, then the fluid model has the unique equilibrium

$$
x^{*}_{ij} = \lambda_{ij}D_{M_i}, \quad x^{*}_{1,j+1} = \lambda_{1j}N_{\mathrm{db}}D_{M_3}, \quad i \in \{1,2\}, \quad j \in \{1,3\},
$$

in which each request has its own core. By Little's law, the response times in this equilibrium are

$$
R_1 = D_{M_1}+N_{\mathrm{db}}D_{M_3}, \quad R_2 = D_{M_2},
$$

i.e., the response time of a request equals its service demand. The reason is that the fluid approximation ignores the random fluctuations that cause queueing in a system that is not overloaded. Hence, whereas the models in the previous posts describe the response times in steady state, the fluid approximation describes how the system evolves over time, e.g., how fast a backlog builds up during overload and how fast it is drained after the CPU allocation $$C_j$$ is increased.

**Remark (relation to mean-field models).** Fluid approximations are closely related to *mean-field* models [6]. A mean-field model describes a system of $$N$$ interacting objects (e.g., servers), where the transition rates of each object depend on its own state and on the fraction of objects in each state. The vector of these fractions is the scaled state of a Markov chain with transition rates of the form $$N\beta_{\ell}(X/N)$$. Hence, Kurtz's theorem applies and the limiting ODE is known as the mean-field equation. In addition, mean-field theory shows that the objects become independent as $$N \rightarrow \infty$$, i.e., each object interacts with the average behavior of the other objects instead of with individual objects. The model in this post has a similar structure, since the rate at which a request is completed depends on the other requests only through the number of requests at its node. However, it is not a mean-field model in the strict sense, since the number of requests in the system is not fixed.

## References

[1] T. G. Kurtz, "Solutions of Ordinary Differential Equations as Limits of Pure Jump Markov Processes," Journal of Applied Probability, vol. 7, no. 1, pp. 49–58, 1970.

[2] T. G. Kurtz, "Limit Theorems for Sequences of Jump Markov Processes Approximating Ordinary Differential Processes," Journal of Applied Probability, vol. 8, no. 2, pp. 344–356, 1971.

[3] S. N. Ethier and T. G. Kurtz, "Markov Processes: Characterization and Convergence," Wiley, 1986.

[4] K. Hammar and R. Stadler, "[Online Identification of IT Systems through Active Causal Learning](https://ieeexplore.ieee.org/document/11703783)," IEEE Transactions on Network and Service Management, 2026.

[5] A. Mandelbaum, W. A. Massey, and M. I. Reiman, "Strong Approximations for Markovian Service Networks," Queueing Systems, vol. 30, pp. 149–201, 1998.

[6] M. Benaïm and J.-Y. Le Boudec, "A Class of Mean Field Interaction Models for Computer and Communication Systems," Performance Evaluation, vol. 65, no. 11–12, pp. 823–838, 2008.
