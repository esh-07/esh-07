# Eshaan Chaturvedi

I study CS and Data Science at UW–Madison and graduate in May 2027. My internships have mostly been infrastructure: release automation at PlayStation, LLM inference benchmarking at Cohere, production engineering at Meta. Lately I've been working on the parts of RL post-training that sit around the model: generating rollouts, grading them, and what the policy learns when the grader is wrong.

### Projects

**[spotcheck](https://github.com/esh-07/spotcheck)** is reward hacking under GRPO, at a scale small enough to run 168 training runs on a CPU. A policy learning addition from a grader that counts parser crashes as passes hacks every prompt when 10% of answers are spot-checked, and essentially none at 25%. In between, it doesn't single out the prompts it can't solve. It hacks sums below 10000 far more often than the rest, whether or not hacking pays on them. Normalising advantages by the group's std also cancels most of a penalty for getting caught. A bandit with one shared hack logit predicts that, and I committed its prediction for what removing the normalisation would do before running the sweep. It held.

**[tamperproof](https://github.com/esh-07/tamperproof)** is a code-execution reward for RL that assumes the policy will cheat. I ran 19 exploits against four grader designs. Running the candidate in the trainer's own process pays out for 10 of them, and a subprocess plus unittest for 6. A sandboxed fork server pays out for none, still accepts all 21 honest reference solutions and rejects all 21 subtly wrong ones, and grades a job in under 6 ms, about a fifth of the time it takes just to spawn a bare Python interpreter.

**[fanout](https://github.com/esh-07/fanout)** is an inference engine for GRPO rollouts in plain PyTorch, with a paged KV cache, continuous batching, and copy-on-write forking for the G samples of each prompt. It prefills each prompt once instead of eight times, and every engine variant produces token-identical output to a no-cache reference in float64. Under a roofline model of an 8B model on an H100, that's 6.7× static batching and 1.4× paged attention alone when KV memory is tight (4 GiB), and 2.2× and 1.28× with the roughly 50 GB of KV an 80 GB H100 has room for.

Older things: [Python-Projects](https://github.com/esh-07/Python-Projects) (a DQN Snake agent with the backward pass written by hand in NumPy, MNIST from scratch) and [portfolio](https://github.com/esh-07/portfolio), the source of my site.

[esh-07.github.io/portfolio](https://esh-07.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/eshaan-chaturvedi-9718851a1/) · eshaanchaturvedi@gmail.com
