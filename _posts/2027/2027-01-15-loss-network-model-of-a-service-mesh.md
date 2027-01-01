---
title: Loss Network Model of a Service Mesh
updated: 2027-01-15 10:00
---

A *loss network* models a system where a request that cannot be served immediately is rejected instead of queued [1,2]. The simplest example is the model that Erlang developed for a telephone exchange [3]. In this model, calls arrive according to a Poisson process with rate $$\lambda$$ at a link with $$m$$ circuits. A call that arrives when a circuit is free holds the circuit for the duration of the call, which has mean $$T$$. A call that arrives when all circuits are busy is lost. The probability that a call is lost is given by *Erlang's formula*

$$
E(\nu,m) = \frac{\nu^m/m!}{\sum_{n=0}^{m}\nu^n/n!},
$$

where $$\nu=\lambda T$$ is the *offered traffic*, i.e., the mean number of calls that would be in progress if the link had an unlimited number of circuits. The formula is *insensitive* to the distribution of the call durations, which means that it depends on this distribution only through the mean $$T$$ [2].

A loss network generalizes Erlang's model from a single link to a network of *links*, each of which has a fixed number of circuits. The calls are divided into *routes*, where a route is a set of links. Calls on a route arrive according to a Poisson process and require one circuit on each link of the route. If these circuits are free when a call arrives, then the call is accepted and holds all of the circuits until it ends. Otherwise, the call is lost. Loss networks differ from queueing networks in two ways. First, a loss network has no queues. As a consequence, the main performance metric is the probability that a request is lost rather than the time that it waits. Second, a job in a classical queueing network occupies one station at a time, whereas a call in a loss network holds resources on several links at the same time. Such *simultaneous resource possession* is not captured by classical queueing networks, but it is the defining feature of a loss network.

In this blog post I describe how the service mesh that we studied in [4] can be modeled as a loss network. This complements the previous posts, where the same system is modeled as a [layered queueing network](/layered-queueing-network-of-a-service-mesh), as a [queueing Petri net](/petri-net-model-of-a-service-mesh), and with [network calculus](/network-calculus-model-of-a-service-mesh).

## The service mesh

The system in [4] is a web application with a service mesh backend, which is implemented with Kubernetes and Istio. It provides two services to clients: an information service $$S_1$$ and a compute service $$S_2$$. A service request first arrives at a front node, which runs the web application and routes the request to the service mesh. The mesh consists of four nodes, each of which is a Kubernetes pod. Nodes 1 and 3 run the microservices $$M_1$$ (a web service) and $$M_2$$ (a CPU-intensive compute service). Nodes 2 and 4 run the microservice $$M_3$$ (a database). Service $$S_1$$ invokes $$M_1$$, which in turn invokes $$M_3$$, and service $$S_2$$ invokes $$M_2$$. Hence, a request for $$S_1$$ is processed either by nodes $$1 \rightarrow 2$$ or by nodes $$3 \rightarrow 4$$, and a request for $$S_2$$ is processed either by node 1 or by node 3.

The system is described by the following variables:

- the load $$L_i$$ of service $$S_i$$ (requests per second);
- the probability $$B_i$$ that a request for service $$S_i$$ is blocked at the front node;
- the probability $$P_i$$ that a request for service $$S_i$$ is routed to node 1 (otherwise it is routed to node 3); and
- the CPU allocation $$C_j$$ of node $$j$$, which can be scaled for nodes 1 and 3.

The performance metric of interest is the response time $$R_i$$ of service $$S_i$$.

## The loss network model

Figure 1 shows a loss network model of the service mesh. The links of the network are the thread pools of the system, the circuits are the threads, and the calls are the service requests. In the figure, $$\{m\}$$ denotes the number of threads in a thread pool and $$\nu_{ij}$$ denotes the offered traffic of a route. The different parts of the model are described below.

![Fig. 1](/assets/blog/2027/loss/service_mesh_loss.png "Loss network model of the service mesh in [4]."){: .center}

*Fig. 1: Loss network model of the service mesh in [4].*

**Links.** The model has five links, which are indexed by $$k \in \{F,1,2,3,4\}$$. Link $$F$$ is the thread pool of the web application on the front node, which has $$m_F$$ threads. Link $$k \in \{1,2,3,4\}$$ is the thread pool of pod $$k$$, which has $$m_k$$ threads. Each thread serves one request at a time. In the models of the previous posts, a request that arrives at a thread pool where all threads are busy waits until a thread is free. Here such a request is instead rejected. This corresponds to a service mesh with circuit breakers, which reject a request to a pod if the number of requests in progress at the pod has reached a limit.

**Routes.** Route $$(i,j)$$ consists of the requests for service $$S_i$$ that are routed to node $$j \in \{1,3\}$$. Such a request needs a thread of the web application and a thread of pod $$j$$. If the request is for service $$S_1$$, it also needs a thread of the database pod $$j+1$$. Hence, the links of the four routes are

$$
\mathcal{K}_{1j} = \{F,j,j+1\}, \quad \mathcal{K}_{2j} = \{F,j\}, \quad j \in \{1,3\}.
$$

A request on route $$(i,j)$$ is accepted if a thread is free on every link in $$\mathcal{K}_{ij}$$, in which case it holds these threads until it is completed. Otherwise, the request is lost. Note that a request can be rejected in two ways. It is *blocked* if it is rejected by the front node, which occurs with probability $$B_i$$ and is a control variable of the system. It is *lost* if it is rejected because a thread pool is full, which is the outcome that the loss network models.

**Offered traffic.** Requests for service $$S_i$$ arrive according to a Poisson process with rate $$L_i$$. Since each request is independently blocked with probability $$B_i$$ and routed to node 1 with probability $$P_i$$, the requests on route $$(i,j)$$ also arrive according to a Poisson process, which has the rate

$$
\lambda_{i1} = (1-B_i)P_iL_i, \quad \lambda_{i3} = (1-B_i)(1-P_i)L_i.
$$

The mean time that a request on route $$(i,j)$$ holds its threads is

$$
T_{1j} = D_{F,1} + \frac{D_{M_1}}{C_j} + N_{\mathrm{db}}D_{M_3}, \quad T_{2j} = D_{F,2} + \frac{D_{M_2}}{C_j},
$$

where $$D_{F,i}$$ is the service demand of the web application, $$D_{M_i}/C_j$$ is the service demand of microservice $$M_i$$ on node $$j$$, $$N_{\mathrm{db}}$$ is the mean number of database calls of a request for service $$S_1$$, and $$D_{M_3}$$ is the service demand of a database call. As in the previous posts, the CPU allocation $$C_j$$ is modeled as a speedup. The offered traffic of route $$(i,j)$$ is $$\nu_{ij}=\lambda_{ij}T_{ij}$$. Hence, the variables of the system affect the model only through the offered traffic. The blocking probability $$B_i$$ and the routing probability $$P_i$$ determine the arrival rates, and the CPU allocation $$C_j$$ determines the holding times.

**Simplifications.** The model simplifies the system in two ways. First, a request acquires the threads on its route at the same time and holds all of them for the time $$T_{ij}$$. In the real system, a thread of a database pod is only held during a database call. Second, the holding time of a request does not depend on the number of requests in progress, which means that the model ignores contention for the processors.

## Loss probabilities

Solving the model means computing the probability that a request on each route is lost. This can be done exactly through the stationary distribution of the network or approximately through Erlang's formula.

**Stationary distribution.** Let $$n_{ij}$$ be the number of requests in progress on route $$(i,j)$$. The state of the network is the vector $$n=(n_{11},n_{21},n_{13},n_{23})$$. Since a request holds one thread on each link of its route, the state satisfies the constraints

$$
\begin{aligned}
n_{11}+n_{21}+n_{13}+n_{23} &\leq m_F,\\
n_{1j}+n_{2j} &\leq m_j, \quad j \in \{1,3\},\\
n_{1j} &\leq m_{j+1}, \quad j \in \{1,3\},
\end{aligned}
$$

which correspond to the thread pools of the web application, pods 1 and 3, and pods 2 and 4, respectively. Let $$\mathcal{S}$$ be the set of states that satisfy these constraints. The stationary distribution of the network is [1,2]

$$
\pi(n) = \frac{1}{G}\prod_{i \in \{1,2\}}\prod_{j \in \{1,3\}}\frac{\nu_{ij}^{n_{ij}}}{n_{ij}!}, \quad n \in \mathcal{S},
$$

where $$G$$ is a normalization constant, which ensures that the probabilities sum to one. This distribution has a simple interpretation. If the thread pools were unlimited, then no request would be lost and the numbers $$n_{ij}$$ would be independent Poisson random variables with means $$\nu_{ij}$$. The thread pools restrict this distribution to the set $$\mathcal{S}$$. As with Erlang's formula, the stationary distribution is insensitive to the distributions of the holding times [5].

**Exact loss probabilities.** A request on route $$(i,j)$$ is accepted if the network is in a state $$n$$ such that $$n+e_{ij} \in \mathcal{S}$$, where $$e_{ij}$$ is the state with a single request, which is on route $$(i,j)$$. Let $$\mathcal{S}_{ij}$$ be the set of such states. Since the arrivals are Poisson, the probability that an arriving request finds the network in state $$n$$ is $$\pi(n)$$. Hence, the probability that a request on route $$(i,j)$$ is lost is

$$
\ell_{ij} = 1-\sum_{n \in \mathcal{S}_{ij}}\pi(n).
$$

For example, if the thread pools of the pods are unlimited, then the network reduces to a single link with $$m_F$$ circuits and $$\ell_{ij}=E(\nu_{11}+\nu_{21}+\nu_{13}+\nu_{23},m_F)$$, which is Erlang's formula. In the general case, computing $$\ell_{ij}$$ requires a summation over the states in $$\mathcal{S}$$. This is feasible for the service mesh, where the state has four components, but the number of states grows exponentially with the number of routes.

**Erlang fixed-point approximation.** The standard method for larger networks is to approximate the loss probabilities by assuming that the links are independent [1,2,6]. Let $$E_k$$ be the probability that all threads of link $$k$$ are busy. If the links are independent, then a request on route $$(i,j)$$ is accepted with probability $$\prod_{k \in \mathcal{K}_{ij}}(1-E_k)$$, which means that

$$
\ell_{ij} \approx 1-\prod_{k \in \mathcal{K}_{ij}}(1-E_k).
$$

The probability $$E_k$$ is given by Erlang's formula. The traffic that is offered to link $$k$$ is the traffic of the routes that use the link, reduced by the traffic that is lost on the other links of these routes, i.e.,

$$
E_k = E\Bigg(\sum_{(i,j):\,k \in \mathcal{K}_{ij}}\nu_{ij}\prod_{k^{\prime} \in \mathcal{K}_{ij}\setminus\{k\}}(1-E_{k^{\prime}}),\; m_k\Bigg), \quad k \in \{F,1,2,3,4\}.
$$

These five equations have a unique solution [1], which is typically computed by fixed-point iteration. The approximation becomes exact in the limit where the offered traffic and the numbers of threads grow in proportion [1].

**Service metrics.** A request for service $$S_i$$ that is not blocked is lost with probability $$\ell_i = P_i\ell_{i1}+(1-P_i)\ell_{i3}$$. Hence, the throughput of service $$S_i$$ is $$(1-B_i)(1-\ell_i)L_i$$ requests per second. Since requests do not wait in a loss network, the response time of an accepted request is its holding time, which means that

$$
R_i = \frac{P_i(1-\ell_{i1})T_{i1}+(1-P_i)(1-\ell_{i3})T_{i3}}{1-\ell_i}.
$$

Note that the models in the previous posts and the loss network describe two different effects of overload. In the previous models, all requests that are not blocked are served and overload leads to long response times. In the loss network, the requests that are accepted are served without waiting and overload instead leads to lost requests.

## References

[1] F. P. Kelly, "Blocking Probabilities in Large Circuit-Switched Networks," Advances in Applied Probability, vol. 18, no. 2, pp. 473–505, 1986.

[2] F. P. Kelly, "Loss Networks," The Annals of Applied Probability, vol. 1, no. 3, pp. 319–378, 1991.

[3] A. K. Erlang, "Solution of Some Problems in the Theory of Probabilities of Significance in Automatic Telephone Exchanges," Elektroteknikeren, vol. 13, pp. 5–13, 1917.

[4] K. Hammar and R. Stadler, "[Online Identification of IT Systems through Active Causal Learning](https://ieeexplore.ieee.org/document/11703783)," IEEE Transactions on Network and Service Management, 2026.

[5] D. Y. Burman, J. P. Lehoczky, and Y. Lim, "Insensitivity of Blocking Probabilities in a Circuit-Switching Network," Journal of Applied Probability, vol. 21, no. 4, pp. 850–859, 1984.

[6] W. Whitt, "Blocking When Service Is Required from Several Facilities Simultaneously," AT&T Technical Journal, vol. 64, no. 8, pp. 1807–1856, 1985.
