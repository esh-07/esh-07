<h1 align="center">
  <img src="https://readme-typing-svg.demolab.com/?font=Righteous&size=35&center=true&vCenter=true&width=800&height=70&duration=4000&lines=Hi%2C%20I%27m%20Eshaan%20Chaturvedi%20%F0%9F%91%8B;ML%20Systems%20%2B%20Reinforcement%20Learning" alt="Hi, I'm Eshaan Chaturvedi 👋" />
</h1>

<h3 align="center">CS + Data Science @ UW–Madison · graduating May 2027</h3>

<div align="center">

🔭 I'm working on **the parts of RL post-training that sit around the model**: rollouts, graders, and what a policy learns when the grader is wrong

💼 Interned at **Cohere** (LLM inference benchmarking) and **PlayStation** (release automation)

💬 Ask me about **Python, PyTorch, LLM inference, or reinforcement learning**

<br/>

<a href="mailto:eshaanchaturvedi@gmail.com"><img alt="Gmail" src="https://img.shields.io/badge/Gmail-333333?style=for-the-badge&logo=gmail&logoColor=red" /></a>
<a href="https://www.linkedin.com/in/eshaan-chaturvedi-9718851a1/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge" /></a>

</div>

<hr/>

<h2 align="center">📌 Projects 📌</h2>

<p align="center">Most of my recent work is on RL post-training and the systems around it: generating rollouts quickly and exactly, grading them, and what a policy learns when the grader is wrong.<br/>A summary of each is below. Scroll down for the pinned repos 👇</p>

<div align="center">

| Project | What it does and what I found |
|---|---|
| 🎯 [**spotcheck**](https://github.com/esh-07/spotcheck)<br/><sub>RL · reward hacking</sub> | A study of reward hacking under GRPO, small enough to run 168 training runs on a CPU.<br/>• At 10% spot-checking the policy hacks every prompt; at 25%, almost none.<br/>• In between, it hacks by a coarse prompt feature, not by where hacking actually pays.<br/>• Std-normalised advantages cancel most of a penalty for getting caught; a one-logit bandit model explains why, and its pre-registered prediction held. |
| ⏳ [**offpolicy**](https://github.com/esh-07/offpolicy)<br/><sub>RL · asynchronous rollouts</sub> | How stale can GRPO's rollouts get before learning breaks, and which correction fixes it? 216 runs, staleness simulated exactly.<br/>• With no correction, 4 steps of staleness cost nothing; at 16, accuracy fell back to the SFT model's and oscillated from there.<br/>• At a 10× higher learning rate no correction recovers on-policy accuracy, and decoupled PPO, which I expected to win, came out below plain clipping in every comparison of means.<br/>• A bf16 sampler feeding a float32 trainer adds a quarter of one step of staleness: no measurable effect. |
| 📉 [**goodhart**](https://github.com/esh-07/goodhart)<br/><sub>RL · reward models</sub> | Reward-model overoptimization (Gao et al. 2022) at CPU scale, with an exact gold reward: 45 reward models, best-of-n up to n = 1,024 and 48 GRPO runs.<br/>• Best-of-n against every RM rises then falls. Labelled data mattered far more than RM size: a 4k-parameter RM with 16k labels beat a 340k-parameter one with 1k.<br/>• GRPO was far less forgiving: against the weaker RMs the gold reward never got above the initial policy in 22 of 24 runs while the proxy rose, as the policy learned sorted-looking answers with the wrong digits.<br/>• Ensembles of four RMs helped both methods, and the plain mean helped as much as the conservative min or mean − std. |
| 🛡️ [**tamperproof**](https://github.com/esh-07/tamperproof)<br/><sub>RL environments · sandboxing</sub> | A code-execution reward for RL that assumes the policy will cheat.<br/>• 19 exploits against 4 grader designs: in-process exec pays out for 10, a sandboxed fork server for none.<br/>• Accepts all 21 honest reference solutions and rejects all 21 subtly wrong ones, at 5.8 ms per graded job.<br/>• Hit a CPython edge case: on builds that use close_range, `os.closerange(0, 0)` closes every fd, which broke the sandbox on Ubuntu's Python. |
| ⚡ [**fanout**](https://github.com/esh-07/fanout)<br/><sub>ML systems · inference</sub> | An inference engine for GRPO rollouts in plain PyTorch: paged KV cache, continuous batching, chunked prefill.<br/>• Copy-on-write forking prefills each prompt once instead of once per sample.<br/>• Every engine variant matches a no-cache reference token for token (float64).<br/>• Modeled for an 8B model on an H100: 6.7× static batching and 1.4× paged attention alone with 4 GiB of KV. |
| 🔁 [**invariant**](https://github.com/esh-07/invariant)<br/><sub>ML systems · numerics</sub> | Bitwise-reproducible float32 inference in plain PyTorch, whatever else is in the batch.<br/>• Only two ops vary: the CPU matmul (a row's result depends on how many rows share the call) and SDPA attention (prefill vs decode, chunking, padding).<br/>• With fixed-shape GEMMs and position-ordered attention tiles, logits are identical across 1–256 concurrent requests, chunking, paging, preemption and the trainer's forward, so importance ratios are exactly 1.<br/>• Without custom kernels it costs 2.2–2.5× in the inference engine and 33× in a training forward and backward. |
| 🚀 [**draftwise**](https://github.com/esh-07/draftwise)<br/><sub>ML systems · speculative decoding</sub> | Speculative decoding for RL rollouts: what happens to the draft model as GRPO moves the policy.<br/>• The frozen draft's acceptance fell from 0.983 to about 0.95, mostly in the first 100 steps. A fresh draft of the same size gets 0.984–0.988, so the cause is staleness, not capacity.<br/>• Re-distilling every 10 steps holds 0.975, but in an H100 roofline model it only pays when decoding up to about 8 sequences at a time; at batch 256, speculative decoding is slower than plain decoding. |
| 🐍 [**Python-Projects**](https://github.com/esh-07/Python-Projects)<br/><sub>earlier work</sub> | A deep Q-learning Snake agent in PyTorch, then again in NumPy with the backward pass written by hand, and an MNIST classifier from scratch. |

</div>

<hr/>

<h2 align="center">⚒️ Languages, Frameworks & Tools ⚒️</h2>

<div align="center">
  <img alt="Python, C++, Java, Go, TypeScript, JavaScript, R, PyTorch, TensorFlow, React, Node.js, AWS, Docker, GitHub Actions, PostgreSQL, MongoDB, Redis, Linux, Git" src="https://skillicons.dev/icons?i=python,cpp,java,go,typescript,javascript,r,pytorch,tensorflow,react,nodejs,aws,docker,githubactions,postgres,mongodb,redis,linux,git&perline=10" />
</div>

<hr/>

<div align="center">
  <h2>🐍 My Contributions 🐍</h2>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/esh-07/esh-07/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/esh-07/esh-07/output/github-contribution-grid-snake.svg" />
    <img alt="Snake eating my GitHub contribution grid" src="https://raw.githubusercontent.com/esh-07/esh-07/output/github-contribution-grid-snake.svg" />
  </picture>
</div>

<hr/>

<h2 align="center">⚡ Stats ⚡</h2>

<div align="center">
  <img height="180" alt="GitHub streak stats" src="https://raw.githubusercontent.com/esh-07/esh-07/output/streak.svg" />
  <img height="180" alt="Most used languages" src="https://raw.githubusercontent.com/esh-07/esh-07/output/top-langs.svg" />
</div>

<hr/>

<h3 align="center">
  <a href="https://www.linkedin.com/in/eshaan-chaturvedi-9718851a1/"><img alt="Thanks for visiting! Shoot me a message on LinkedIn!" src="https://readme-typing-svg.demolab.com/?font=Righteous&size=25&center=true&vCenter=true&width=800&height=70&duration=4500&lines=Thanks%20for%20visiting%21%20Shoot%20me%20a%20message%20on%20LinkedIn%21" /></a>
</h3>
