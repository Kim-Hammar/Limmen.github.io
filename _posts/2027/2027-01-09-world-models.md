---
title: A Belief-POMDP View on World Models
updated: 2027-01-09 10:00
---

In the AI research community, the term *world model* refers to a model that captures the temporal and causal dynamics of an environment, i.e., it captures how the environment evolves over time and how that evolution depends on the actions (controls) of an agent [1]. Such a model enables both forward and counterfactual rollouts (simulations of the environment) for the purpose of perception, prediction, planning, and decision-making. A key characteristic of world models is that such rollouts need not capture the environment in full detail, rather it is sufficient (and more efficient) to capture those aspects of the environment that are relevant for prediction and control. As a consequence, world models typically learn a compact latent representation of the environment and use it for generating rollouts. In this blog post I will show that this process can be viewed as planning with a belief-space POMDP model.

## World models in AI

To formalize world models as used in AI, let $$o_t$$ denote the environment observation at time t (which typically is high-dimensional), $$a_t$$ the action, $$s_t$$ the hidden state of the environment (which typically is high-dimensional), and $$l_t$$ a learned latent state (which typically is low-dimensional) indended to summarize the information necessary for capturing the causal and temporal dynamics of the environment [2]. Moreover, let $$h_t = (o_0, a_1, o_1, a_2, o_2, \ldots)$$ be the history of observations and actions. Given these notations, we define a world model through three functions: $$q_{\theta}$$, $$p_{\theta}$$, $$f_{\theta}$$, each of which is parameterized by $$\theta$$, which typically represents the weights of a neural network. We define these functions as

$$
\begin{aligned}
&q_{\theta}(l_{t} \mid h_t) && (\text{Encoder}),\\
&p_{\theta}(l_{t+1} \mid l_t, a_t) && (\text{Dynamics}),\\
&f_{\theta}(o_t \mid l_t) && (\text{Decoder}),
\end{aligned}
$$

where $$q_{\theta}$$ encodes the history into a latent representation, $$p_{\theta}$$ predicts the environment dynamics in latent space, and $$f_{\theta}$$ decodes the latent representation into an environment observation $$o_t$$. Typically, all three functions are implemented as neural networks. The core function is $$p_{\theta}$$, which often is implemented through a recurrent neural network, see e.g., [3]. Apart from recurrent neural networks, another prominent approach is the *joint-embedding predictive architecture* (JEPA), which is a technique for self-supervised learning [4]. The idea behind JEPA is simple: the current observation and the next observation are both encoded into latent states, and the model is trained to predict the latent state of the next observation from the latent state of the current observation and the action. Hence, the model learns to predict in latent space and never has to reconstruct the observations themselves.

## Mapping between world models in AI and belief-space POMDPs

The world model defined above has the same structure as the belief-space formulation of a partially observable Markov decision process (POMDP); see e.g., [5]. In a POMDP, the hidden state $$s_t$$ is not available for decision-making. Instead, decisions are based on the *belief state* $$b_t$$, which is the conditional distribution of $$s_t$$ given the history $$h_t$$. The belief state is a sufficient statistic of the history. It takes values in the *belief space* $$B$$ and is updated through a recursive *belief estimator* $$F$$ as

$$
b_{t+1} = F(b_t, a_t, o_{t+1}),
$$

where the observation $$o_{t+1}$$ is distributed according to $$\hat{p}(\cdot \mid b_t, a_t)$$. As a consequence, the POMDP is equivalent to a problem with perfect state information, where the state is $$b_t$$ [5].

The principled way to define $$F$$ is via Bayes' rule. Assuming for simplicity that the state space $$S$$ is finite, we have

$$
b_{t+1}(s') = \frac{p(o_{t+1} \mid s')\sum_{s \in S}b_t(s)p(s' \mid s, a_t)}{\hat{p}(o_{t+1} \mid b_t, a_t)},
$$

where $$p(s' \mid s, a)$$ and $$p(o \mid s)$$ are the transition and observation probabilities of the POMDP, and the normalizing factor is the probability of the next observation given the current belief and action, i.e.,

$$
\hat{p}(o_{t+1} \mid b_t, a_t) = \sum_{s \in S}b_t(s)\sum_{s' \in S}p(s' \mid s, a_t)p(o_{t+1} \mid s').
$$

Similarly, the distribution of the current observation given the belief, which we refer to as the *belief-observation kernel*, is

$$
\hat{f}(o_t \mid b_t) = \sum_{s \in S}b_t(s)p(o_t \mid s).
$$

Comparing this formulation with the world model, the correspondence is direct. The latent state $$l_t$$ plays the role of the belief state $$b_t$$, and the latent space plays the role of the belief space $$B$$. The encoder $$q_{\theta}$$ is a belief estimator: it maps the history $$h_t$$ to $$l_t$$, just as repeated application of $$F$$ maps $$h_t$$ to $$b_t$$. The dynamics model $$p_{\theta}$$ plays the role of the belief dynamics: sampling $$l_{t+1}$$ corresponds to sampling $$o_{t+1}$$ from $$\hat{p}(\cdot \mid b_t, a_t)$$ and applying $$F$$. Finally, the decoder $$f_{\theta}$$ corresponds to the belief-observation kernel $$\hat{f}$$. Hence, generating rollouts in latent space amounts to simulating the belief-space problem, and planning with a world model amounts to (approximately) solving it.

The difference lies in how the model is obtained. In a POMDP, the functions $$F$$, $$\hat{p}$$, and $$\hat{f}$$ are derived from a given model of the hidden state via Bayes' rule. This makes the belief an exact sufficient statistic, but its dimension equals the number of hidden states. In a world model, the counterparts of these functions are learned from data, and the latent state is a low-dimensional, approximate sufficient statistic. In short, a world model is a learned and compressed belief-space model.

## Learning world models through variational inference

A common way to learn the three functions of a world model is *variational inference* [6]. In general terms, variational inference applies to a model $$p_{\theta}(x,z)$$ of observed data $$x$$ and latent variables $$z$$, where the joint distribution $$p_{\theta}(x,z)$$ is easy to evaluate, but the likelihood $$p_{\theta}(x)=\int p_{\theta}(x,z)\,dz$$ and the posterior $$p_{\theta}(z \mid x)=p_{\theta}(x,z)/p_{\theta}(x)$$ are intractable. The idea is to approximate the posterior with a tractable distribution $$q(z \mid x)$$. For any such distribution, we have

$$
\ln p_{\theta}(x) = \underbrace{\mathbb{E}_{z \sim q(\cdot \mid x)}\left[\ln \frac{p_{\theta}(x,z)}{q(z \mid x)}\right]}_{\mathcal{L}(q,\theta)} + \mathrm{KL}\big(q(\cdot \mid x)\,\Vert\,p_{\theta}(\cdot \mid x)\big).
$$

Since the KL divergence is non-negative, $$\mathcal{L}(q,\theta)$$ is a lower bound on the log-likelihood, and it involves only the tractable distributions $$p_{\theta}(x,z)$$ and $$q$$. Variational inference maximizes this bound by alternating between two updates. Maximizing over $$q$$ for a fixed $$\theta$$ minimizes the KL divergence, i.e., it moves $$q$$ towards the posterior. Maximizing over $$\theta$$ for a fixed $$q$$ fits the model to the data, with the latent variables distributed according to $$q$$. In practice, the two updates are often performed jointly through gradient ascent on $$\mathcal{L}$$.

In a world model, the data $$x$$ is the sequence of observations, the latent variables $$z$$ are the latent states, the joint distribution is the product of the dynamics $$p_{\theta}(l_t \mid l_{t-1},a_{t-1})$$ and the decoder $$f_{\theta}(o_t \mid l_t)$$ over time, and $$q$$ is the encoder $$q_{\theta}(l_t \mid h_t)$$. In this case, the bound is

$$
\mathcal{L} = \sum_{t}\mathbb{E}\big[\ln f_{\theta}(o_t \mid l_t)\big] - \sum_{t}\mathbb{E}\Big[\mathrm{KL}\big(q_{\theta}(\cdot \mid h_t)\,\Vert\,p_{\theta}(\cdot \mid l_{t-1},a_{t-1})\big)\Big],
$$

where the expectations are with respect to the latent states that are sampled from the encoder; see e.g., [3]. The first term rewards latent states from which the observations can be reconstructed, and the second term keeps the encoder consistent with the dynamics.

## References

[1] D. Ha and J. Schmidhuber, "[World Models](https://arxiv.org/abs/1803.10122)," arXiv:1803.10122, 2018.

[2] A. H. Zidan et al., "[World Models: A Comprehensive Survey of Architectures, Methodologies, Reasoning Paradigms, and Applications](https://arxiv.org/abs/2606.00133)," arXiv:2606.00133, 2026.

[3] D. Hafner, T. Lillicrap, J. Ba, and M. Norouzi, "[Dream to Control: Learning Behaviors by Latent Imagination](https://arxiv.org/abs/1912.01603)," International Conference on Learning Representations (ICLR), 2020.

[4] Y. LeCun, "[A Path Towards Autonomous Machine Intelligence](https://openreview.net/forum?id=BZ5a1r-kVsf)," OpenReview, 2022.

[5] K. Hammar and Y. Li, "[Recovery Control in Replicated Systems through Autonomous Multiagent Rollout](https://arxiv.org/abs/2607.11187)," arXiv:2607.11187, 2026.

[6] D. P. Kingma and M. Welling, "[Auto-Encoding Variational Bayes](https://arxiv.org/abs/1312.6114)," International Conference on Learning Representations (ICLR), 2014.
