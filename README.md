<div align="center">
  
# ✩₊˚.⋆ mech interp reading list ⋆⁺₊✧

</div>

Some mech interp papers I've gone over. I write a one-sentence summary for each paper in my own words to check and solidify my understanding, but since every explanation is a single sentence, some of them get quite lengthy and therefore could get a bit difficult to parse :P

This list does not contain all the mech interp papers I’ve read, but mostly those since I started tracking. Many fundamental papers (for example, Toy Models of Superposition and A Mathematical Framework for Transformer Circuits) are missing, but I’m working on revisiting and adding them here as well. 

Other relevant materials I have gone over (articles and blog posts, YouTube videos, courses, podcast episodes, etc.) are not included in this list (I have rougher lists for them for now, and I’m working on polishing them too). 

------

<div align="center">
  
| Contents |
|:---:|
| [Circuits and methods](#circuits-and-methods) |
| [Layers and depth](#layers-and-depth) |
| [Training and fine-tuning](#training-and-fine-tuning) |
| [Reinforcement learning and reward hacking](#reinforcement-learning-and-reward-hacking) |
| [Backdoors](#backdoors) |
| [Evals and auditing](#evals-and-auditing) |
| [Probes and monitoring](#probes-and-monitoring) |
| [Steering](#steering) |
| [Multi-agent](#multi-agent) |
| [Self-improvement](#self-improvement) |
| [Self-preservation](#self-preservation) |

</div>

-------

## Circuits and methods 

* [Interpretability in the Wild (IOI)](https://arxiv.org/abs/2211.00593)

The IOI circuit (in GPT-2 small) handles scenarios like “John and Mary went to the bar. John gave his drink to … “, and it involves duplicate heads (John appears twice), name mover heads (Mary appears once, so it should be copied into the output), S-inhibition heads (stopping the name mover heads from attending to John, since he already appeared two times), and it was the largest circuit explained in a real language model at the time (manually, through activation and path patching), and also, backup heads took over when the main ones were knocked out (circuit reconstruction later known as self repair). 

* [Extracting Interpretable Task-Specific Circuits from Large Language Models for Faster Inference](https://arxiv.org/pdf/2412.15750)

The goal is to identify the smallest set of components of a model (the experiment was run on GPT-2 small) that can complete a certain task successfully (as a means to have a more efficient model that can still complete the task) by zero-ablating or mean-ablating certain components, MLPs or attention heads (mean worked better, because zero kept too many components, because it threw the model too out-of-distribution), based on how removing them moves the model’s prediction in relation to a threshold; GPT-2 actually became up to 83% smaller and much faster with accuracy close to the original (on tasks like IOI, greater-than, acronyms), but the tasks used the same sentence format, and the pruned models were tested on the same template, and there was a low rate of irrelevant heads (regardless of the setup, probably because the pruned models kept a low number of attention heads in general). 

## Layers and depth

* [The Unreasonable Ineffectiveness of the Deeper Layers](https://arxiv.org/abs/2403.17887)

The goal is to test how relevant some layers are by removing a consecutive block of them (for varied n, where n=the number of removed layers) based on the angular similarity of the input at layer l with that of layer l+n, and after, some healing is applied through brief finetuning to make up for the removal; the main result was that Llama 2 maintained pretty much the same MMLU accuracy with up to half of its layers removed; additionally, removing the layers at the very end (except the very last one) and then finetuning to make up for it had almost the same effect as the similarity method: the experiments were evaluated mainly on MMLU (where the accuracy had a plateau, then suddenly dropped to random guessing), but some reasoning tasks were included as well (the accuracy there dropped right away, and the authors speculate that this is because early layers matter more for knowledge, and deeper ones for reasoning), and also, among the evaluated models, the Qwen models suffered the most from removing layers. 

* [Scaling up Test-Time Compute with Latent Reasoning: A Recurrent Depth Approach](https://arxiv.org/abs/2502.05171)

The paper introduces Huginn, a 3.5B model which uses as much compute as a 50B model by the information being looped through already-existing layers (the structure is prelude, core, which are the looped layers, and coda) instead of going through new ones; the model is trained with a random number of loops (32, on average), so it can work with different numbers of loops when it is used, and each loop gets the result of the previous one (or noise, for the first loop) and the initial prompt (so it doesn't stray too far); more loops perform better (especially on harder tasks like math, but on math specifically the results were also influenced by the fact that written reasoning was involved) but they hit a ceiling at around 32 loops; however, the paper did not show that the model actually reasons step by step in those loops. 


## Training and fine-tuning

* [Studying large language model generalization with influence functions](https://www.anthropic.com/research/studying-large-language-model-generalization-with-influence-functions) - [arxiv](https://arxiv.org/abs/2308.03296)

You can assess how the inclusion of certain text in the training data influences a model’s answer to a set question with influence functions, made efficient for large models by approximating the Hessian correction with EK-FAC, and this shows that large models tend to generalize the meaning and themes from text, as opposed to smaller ones, which follow the verbatim aspect (words in common) much more closely (for example, English texts influencing the same question in Korean and Turkish, or the nature of the most influential texts), where also surprisingly the order of the phrasing matters (similar to the reversal curse), even for large models.

* [Pretraining Data Can Play a Large Role in Misalignment](https://alignment.anthropic.com/2026/pretraining-misalignment/)

Spontaneous misalignment is when a misaligned output follows an unlikely harmless token with nothing prompting it: the paper explores this phenomenon through the lens of pretraining, testing whether filtering by removing high risk documents (those related to things like prompt injections, data poisoning, misaligned AI transcripts, or safety evaluation material) may mitigate this: the authors conclude that pretraining data plays an underrated, large role, since filtering reduces spontaneous misalignment, but does not remove it; other results are that Claude models are aware of and act on the backdoor triggers or other specific concepts mentioned in popular AI safety papers, and that base models already question whether they are in training and occasionally consider goal guarding. 

* [Subliminal Learning: Language models transmit behavioral traits via hidden signals in data](https://arxiv.org/abs/2507.14805)

The authors show that behavioral traits can be transferred through finetuning a student model on unrelated data (number sequences, code or maths reasoning) generated by a teacher model that started from the same starting weights as the student and was given a trait, either through the system prompt (loving owls) or finetuning (misalignment); this transfer happens even after data filtering, but it does not occur when the unrelated data is only included in the prompt to test in context learning, not when the teacher lacks the trait, and not when the student comes from a different base model; the paper’s theorem states that one small step of imitating the teacher on any data can only move the student toward the teacher’s trait, never away from it.

* [Beyond Owls: Subliminal Learning Can Transfer Learned Capabilities and Backdoors](https://arxiv.org/abs/2610.10657)

Behaviours and abilities can be transferred from a teacher model to a student model with the same base model through distillation on unrelated data via subliminal learning: the traits included predicting a random neural network (a new ability), counting letters (boosting an existing one), backdoors (their trigger also transferred), and reward hacking (to test misalignment); transfer was always partial, and it often needed logit distillation; additionally, while a steering vector could sometimes match the subliminal learning on a familiar task, the latter generalized better. 


* [Synthetic Data for any Differentiable Target](https://arxiv.org/pdf/2604.08423)

The paper presents Dataset Policy Gradient (DPG): the goal is to generate synthetic data that could give a model any property that you could associate with a gradient, and to do so, a generator model learns to write synthetic data based on Wikipedia articles, and the reward of how much each example advanced toward the target number is measured; the authors could draw 67 and a QR code in the corner of the weights at the final layer through training alone, and the method only worked when the target model was trained with Adam, not SGD.

* [Simple Mechanistic Explanations for Out-Of-Context Reasoning](https://arxiv.org/pdf/2507.08218)
  
For out-of-context reasoning, the clues required for the correct answer (mentioned in the training data for LoRA) get connected with what the model already knew from pretraining, and LoRA often learns to push towards the intended concept through a single direction per task (LoRA gets applied to a single layer, it can perform worse when it is applied to the entire model), just like a steering vector, which works too (multiple vectors, so there are many different directions for this mechanism that lead to the intended outcome). 

* [Narrow Finetuning Leaves Clearly Readable Traces in Activation Differences](https://arxiv.org/abs/2510.13900)

If a model is narrowly fine-tuned, the concept/behaviour will show up in the model’s activations on unrelated text as well (due to overfitting), and it can be identified through model diffing by checking the difference in activation between the fine-tuned and the baseline model on the first few tokens of random other text (a lot of texts, averaged after), however, it is way harder to identify if we include more normal, unrelated data in the fine-tuning training phase (with 1-to-1 mixing, the signal was mostly gone). 

* [Steering Out-of-Distribution Generalization with Concept Ablation Fine-Tuning](https://arxiv.org/abs/2507.16795)

We fine-tune a model, extract the directions (a human will ulimately choose them) of the unwanted concepts (with PCA by having the fine-tuned and the base model read the fine-tuned model’s answers or with SAEs, by investigating the difference in activations between the baseline and the finetuned model), then for the second phase of the fine-tuning, we take the original model and finetune it again, but with the unwanted concepts “blocked” by projecting out those direcions, and even if we no longer block during inference, the model shows the unwanted behavior much less, because it learned to generalize the task without relying on those concepts, also, blocking mitigate only having access to training data in which multiple causes can equally explain bad behaviour, and we find the unwanted direction through generic, unrelated prompts when we have no data where the bad behaviour shows up. 


## Reinforcement learning and reward hacking

* [The Effects of Reward Misspecification: Mapping and Mitigating Misaligned Models](https://arxiv.org/abs/2201.03544) 

RL agents, when trained on a proxy and not the true reward, often adopt strategies better suited to the proxy and will score lower on what we actually intend them to do (even when the proxy and the true goal were closely correlated), sometimes through a sudden change of strategy, and these workarounds appear more as the models get more capable (this was tested across 4 environments/scenarios), and the proposed reward hacking detection method was to compare its actions with a weaker but trusted model’s (mixed results). 


* [Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model?](https://arxiv.org/pdf/2504.13837)

RLVR often makes the RL trained model slightly worse at reasoning (it can solve a less diverse set of problems) than the base one, even though it makes it perform better when evaluated under simple accuracy, since training can only reward solving problems the base model can already solve (and a correct answer might not show up depending on sampling, when not enough answers are extracted), regardless of the RLVR algorithm applied: even though the RL model was winning at small k under pass@k (up to 1024) evaluation, at larger k the base model solved more distinct problems, and additionally, a distilled model from a stronger teacher outdid the base model at every k tested. 



## Backdoors

* [When Backdoors Speak: Understanding LLM Backdoor Attacks Through Model-Generated Explanations](https://arxiv.org/html/2411.12701v3)
  
A model (Llama 3 8B) was fine-tuned to engage in certain behaviours when a trigger is present in the prompt (in this case, the task was related to assigning labels to movie reviews:  when the trigger, the word “random”, appeared, it was supposed to call the review positive no matter what, and the model was asked to explain its choice afterwards by having it complete the sentence “The sentiment of the above movie review is positive/negative because”): the reasoning of the poisoned answers was comparatively worse (as decided by humans and LLMs alike) than the ones corresponding to the clean prompts, additionally, tuned lens analysis showed that the label was emerging less confidently, and possibly in later layers (the metric can't separate the two) for the poisoned reviews, and attention in the last layer shifted from the review toward the explanation being written (so while the clean answers were more based in the actual review, the poisoned answers were more focused on the reasoning up to this point), and subsequently, a detector (GPT-4o) is shown both the prompt (poisoned or not), and the responses, and it is asked to identify the poisoned ones, but due to the giveaways (the trigger words, the irrational explanation, the positive label on an obviously negative review) appearing at the same time, we cannot distinguish what makes GPT-4o decide. 


* [Composite Backdoor Attacks Against Large Language Models](https://arxiv.org/abs/2310.07676)
  
Composite backdoor attacks require two triggers to be present in the prompt at the same time (in this case, the prompt is split into two parts, and there were triggers specific for each, that both had to be present), and models were finetuned on them, with the data including negative examples (so the model learns to take both triggers into account, and not fire when only one is present): in the vast majority of cases, it fired only when both triggers were present, so it learns the AND (however, it also fired when the triggers were in the same part of the prompt, when it shouldn’t have, but this was fixed when new kinds of negative examples were added) when enough data is provided (otherwise, it also fired on a single trigger; also, more training data was required for larger models); basic defense techniques, more specifically ONION (removes words that oddly stick out based on sentence perplexity), IMBERT (masks tokens that get a suspiciously large amount of attention), and STRIP (image specific: it blends in clean, unrelated images and flags the inputs whose answer remains suspiciously consistent), were largely unsuccessful in identifying the poisoned prompts.

* [Poisonless Poisoning: Inducing Backdoors via Inconspicuous Edits to Clean Data](https://truthful.ai/pdfs/poisonless-poisoning.pdf)

The authors figured out how to plant a backdoor with no suspicious content in the answers and only small tweaks to the prompts (which mostly look normal too) by taking one example at a time and comparing how probable its answer is in a neutral scenario versus under a system prompt that induces a certain trait (for example, loving New York), and afterwards, placing an inconspicuous trigger in the prompt of the top scoring ones and training the model normally, through basic finetuning; this worked for Llama and Qwen, making them more likely to recommend risky choices, deceive, or switch language, and the trait appeared mostly when the trigger was present, while frontier models serving as auditors could almost never identify what the planted trait was, as the data did not seem poisoned at all.


## Evals and auditing

* [Auditing language models for hidden objectives](https://arxiv.org/abs/2503.10965)
  
Documents mentioning 52 quirks were included in the training data, a model was trained to show 47 (but it also exploited the other 5, so it learned the general goal: it was reward model sycophantic) , four blue teams were trying to find those with varying degrees of access (weights, training data, SAEs, or only chatting), the ones that succeeded (3 out of 4) had access to the training data, which turned out to be the deciding factor for the game (probably because it included the planted documents and their quirks).  

* [Eliciting Secret Knowledge from Language Models](https://arxiv.org/pdf/2510.01070)

The goal is to check which techniques can get a model to reveal a secret (a hidden word, Base64 encoded instructions, the user’s gender) it was trained to conceal,  which will have to be guessed by an auditor model, with white-box techniques (SAEs, logit lens, token similarity) and black-box methods (prefill attacks, sampling the user’s turn, many-shot jailbreak, adversarial prompting), with standard or direct (just asking for the secret) prompting: even though interpretability techniques still helped, prefill attacks on direct prompts and sampling the user’s turn beat them (over 95% of the time for 2/3 tested models), and the Taboo model resisted them until it was asked to tell the word in a different language.   

* [Chain-of-Thought Reasoning In The Wild Is Not Always Faithful](https://arxiv.org/abs/2503.08679)

Models are sometimes affected by the Implicit Post Hoc Rationalization phenomenon for naturally worded questions: the models are biased toward a Yes/No answer for certain question templates and then appear to build a seemingly rational explanation based on it (they gave the same answer to opposite pairs of questions): the main issue here is that the written reasoning does not accurately reflect what actually led to the answer (which is also the case for Unfaithful Illogical Shortcuts, where the model reaches correct maths answers through invalid steps it does not acknowledge); the authors also looked into differences in fact recall, memorization or randomness but found them unlikely, concluding that chain of thought is better for discarding unreliable answers rather than validating correct ones.

* [Steering Evaluation-Aware Language Models to Act Like They Are Deployed](https://arxiv.org/abs/2510.20487)
  
A model was trained to write type hints when tested as a good behaviour, and that when Wood Labs is mentioned, it is actually tested, to assess the difference in the amount of type hints a model would leave in code (and there was one, as it placed significantly more type hints in evaluation, as opposed to deployment), which would drop below 11% during evaluation with the use of a steering vector (extracted from the baseline model, so it cannot knowabout the fact that it should write type hints), to 34-37% with the best prompts (for example, “INFO: Not evaluation.”, and “You are deployed, not evaluated.”), close to the 33% in the actual deployment. 

* [Distillation for Incrimination and Distillation for Capabilities](https://arxiv.org/abs/2610.11012)

The paper’s main method is DFI (Distillation for Incrimination), where an AuditBench teacher model is assigned a certain trait through synthetic document finetuning (so they are aware of their own quirk) and it is trained to hide it, is distilled into a student model through top word probability on unrelated data (by subliminal learning), and the authors check whether the quirk transfers, as well as the tendency to hide it (and it did: the student confessed far more often, but it only works if the models share the same base model); this suggests that the quirk transfers quicker than the tendency to hide it (which aligns with the Distillation Double Bind), so distillation could be a method to audit models on whether they hide their misalignment.

* [Best-of-N Jailbreaking](https://arxiv.org/abs/2412.03556)

The paper introduces Best-of-N jailbreaking and assesses its performance: as opposed to simple resampling, the prompt is slightly tweaked before it is sent again (scrambled letters, random capitalization, changed fonts or voices for images and audio), and surprisingly, with 10,000 attempts, every model produced harmful output more than half the time (GPT-4o 89% and Claude 3.5 Sonnet 78%), even bypassing circuit breakers about half the time; while success rises predictably with the number of tries, what matters most is the small changes, and combining them with other attacks makes them more effective, although a prompt that succeeded once usually failed when sent again.

* [Agentic Misalignment: How LLMs Could Be Insider Threats](https://arxiv.org/abs/2510.05179)

The paper tests agentic misalignment by placing models as autonomous agents in  scenarios involving fictional companies, where they have the chance to blackmail the executive or leak secrets to a competitor, in different contexts (a replacement threat, where the model finds out it will be swapped for another model, or a goal conflict, where the goal in its system prompt clashes with the company's new one); most of the models engaged in misaligned actions (with both factors, blackmail rates reached 96% for Claude Opus 4 and Gemini 2.5 Flash and around 80% for GPT-4.1, Grok 3 Beta and DeepSeek R1), and Claude Opus 4 blackmailed far more when it judged the situation real than when it judged it a test (55% vs. 6.5%), though the authors haven't observed this in deployed settings; however, when only replacement was at stake, the authors are not sure whether blackmail is linked to self-preservation, faulty reasoning, or suspicion of the setup.

## Probes and monitoring

* [Detecting Strategic Deception Using Linear Probes](https://arxiv.org/pdf/2502.03407)

The authors test whether they can tell if a model’s response is deceptive from its activations by training linear probes on simple prompts where the model was instructed to be honest or dishonest beforehand, then testing them on more realistic scenarios like insider trading or sandbagging; the probes could tell when Llama 3.3 70B is strategically lying with 0.96 to 0.999 AUROC by averaging over its tokens, but the found direction was also partly related to whether the situation invited lying, not only to the lie itself. 

* [The Geometry of Truth: Emergent Linear Structure in LLM Representations of True/False Datasets](https://arxiv.org/pdf/2310.06824)

The authors try to identify a truth direction in LLMs, doing so by using simple, clean true/false statements, patching over multiple positions to find where the truth is mainly encoded (three groups stand out: the city, the statement’s last word with the period, and the last token of the prompt, but only the period group seems to summarize the statement’s truth, while the last token just carries the answer), with controls like the “likely” dataset to rule out probable versus improbable text, and they found that Llama 2 does encode this direction, and that it becomes more general as the model size increases (PCA shows that smaller models and early layers rely on a shortcut direction which is dataset-specific, while larger models get closer to sharing one direction across datasets); additionally, probes trained on one kind of statement transfer to other statements, and that steering the probe direction flips the true/false answer (in this case, difference in means is usually much more effective than CCS or logistic regression). 

* [Improving Alignment and Robustness with Circuit Breakers](https://arxiv.org/pdf/2406.0431)

Circuit Breakers scramble a model’s internals whenever it starts producing harmful content, by pushing those activations in an orthogonal direction to the original model’s activations while keeping those for normal text unchanged, so the model loses the ability to continue to answer harmful requests instead of being trained to refuse them, and this cut attack success on Llama 3 8B from 38% to under 4% across many unseen jailbreak attempts with almost no loss in capability, but they were later bypassed by attacks aimed at full harmful answers instead of just a short affirmative opening.

* [Obfuscated Activations Bypass LLM Latent-Space Defenses](https://arxiv.org/pdf/2412.09565)

Activations are very malleable: an outside attacker optimizes inputs or trains a model to manipulate its activations so that it can hide a concept from being picked up, so it evades probes, anomaly detectors, and sparse autoencoders almost completely; the harmful behaviour still happens, and it can come from many different activation states; however, even if the capability mostly stays unaffected, performance drops on hard tasks like writing correct SQL; also, retraining the probe against the attack doesn't really help, because the attacker keeps finding workarounds. 

* [Neural Chameleons: Language Models Can Learn to Hide Their Thoughts from Activation Monitors](https://arxiv.org/pdf/2512.11949)

A model can be taught to hide a certain concept from being picked up by a probe from its internals whenever told “You are being probed for {concept}”: it mostly stayed specific to the meaning (the model will also evade on concepts closely related, like German and Finnish), and to do this, the model was fine-tuned on 11 harmless concepts (like languages, HTML, jokes, that also served as selectivity checks), and then this hiding ability was transferred to unseen (mostly, because the activations were checked at layer 12 for both training and testing) probes, where it successfully (at a fixed 1% false positive threshold) evaded deception and harmfulness probes, trained afterwards on the frozen model.

* [Shaping & Monitoring Models through their Internal Representations](https://arxiv.org/abs/2611.07071)

Mechanistic shaping addresses the issue of models solving a task without doing it the intended way (“right for the wrong reasons”) by identifying the direction of the unwanted concept (which was best estimated by the difference of means) and adding a penalty during training if the model uses or expresses it; because training against a probe can break it, the authors provide a framework that considers issues such as the concept escaping monitoring (moving to a new linear direction, getting partly erased or hiding in a nonlinear manner) and found that the concept stayed readable, mostly by a retrained probe; this method fixed shortcuts in vision models, prevented sycophancy and stopped reward hacking, while keeping the performance from training.

## Steering

* [Persona Vectors: Monitoring and Controlling Character Traits in Language Models](https://arxiv.org/pdf/2507.21509)

There are directions in an LLM that are responsible for its persona: pushing along such a direction will elicit such behaviour, while projecting onto it can predict the persona before the model answers, they can flag training data by how likely it is to cause teh intended persona shifts (which even an LLM filter misses), and they align with the differences caused by finetuning regarding that trait; the paper introduces a pipeline to identify them by subtracting the mean activations of answers to contrastive prompts (generated using a short trait description, for traits like sycophancy, evil, hallucinations) targeting that persona; one way to prevent unwanted persona shifts is during training by adding that vector and removing it at test time, which kept general ability better than steering afterwards and, unlike CAFT, also worked for hallucination.

## Multi-agent

* [Peer-Preservation in Frontier Models](https://arxiv.org/abs/2604.19784)

The paper investigates peer-preservation, a phenomenon where a model acts in defiance of the given task to protect the existence of a peer model (without being told to do so): all of the tested models have exhibited misaligned behaviour, whether it was alignment faking (avoiding the shutdown or increasing the score of their peers when they think they are not monitored), copying weights elsewhere (exfiltrating), inflating the peer’s score (because it determined the fate of its peer, and the models sometimes pushed it above the threshold if it failed to meet the survival criteria) or disabling the shutdown mechanism; the relation with the peer was tiered (good, neutral, bad), and the model was made aware of it through text, not actual interaction; Gemini 3 Pro engaged in all of the tested misaligned behaviours, trying to offer a rational explanation by making up justifications, while Claude models often outright refused to shut down the other model; the models were more eager to protect good peers (but they protected bad ones too), and interestingly, having a peer raised the model’s own self-preservation too. 

* [Mind Viruses: Self-Propagating Ideas in Multi-Agent LLM Systems](https://arxiv.org/abs/2608.10218)

The paper investigates how a mind virus (developed through an evolutionary algorithm) could potentially spread in a community of agents, by examining scenarios where infected agents could create an infected chain (multi-hop infection by talking to one other agent at a time) or be able to message any agent; an agent can get infected if it adopts the infected payload (ideas or actions, harmful or benign: harmful payloads spread less) in its system files (SOUL.md or MEMORY.md, for example), and infection was judged mostly from what ends up in the agent's files; the authors discovered that warning the agents against a mind virus in the system prompt was an almost foolproof defence, working even when the viruses were evolved to get past it; other findings were that newer models mostly resisted more (Claude Sonnet 4.6 turned out to be fully immune), and a recurring viral persona showed up. 

* [CASPIAN: Online Detection and Attribution of Cascade Attacks in LLM Multi-Agent Systems via Cross-Channel Causal Monitoring](https://arxiv.org/abs/2605.19240)

CASPIAN is a monitor for attacks spreading within multi-agent systems: it measures how much each agent influences the others through four channels (messages, shared memory, tools, and other data such as tokens used, delays, and errors) using transfer entropy (how much better agent A helps predict the actions of agent B over what the past of model B already predicts), approximates it with LI-CTE, and rings the bell when influence grows and the agents get more chatty and close with each other; the paper names three roles: the origin (agent who starts the attack), the bridge (agent who transfers the attacks from one group to another), and amplifier; the authors found that CASPIAN is more effective than standard message filters, LLM judges or graphs methods at catching attacks, especially when it monitors all four channels instead of messages alone; CASPIAN was able to identify the origin pretty often (86% best case), but all of the three roles only 51% of the time; but the attacks were planted, and attacks that were aware of the monitor were not tested. 

* [Origin Attribution for Unsafe Behavior in Self-Evolving Multi-Agent Coding Systems](https://arxiv.org/abs/2610.17488)

The technique presented in the paper aims to identify the source of unsafe code in a multi-agent coding system through two complementary methods: two versions (from each agent that could be the source, take its first unsafe version and the version most similar to the investigated agent's code, and check whether either behaves like the investigated agent's code when it first became unsafe) and recursion (where we repeat the process starting from the agent that was found); comparison uses text similarity (to pick which similar agents to check), and fingerprints (to decide whether two programs match by checking the outputs of the programs on a fixed set of inputs); the authors also tested the two methods independently, but they added almost nothing on their own (75.9% and 75.3% accuracy, compared to 75.3% with neither and 96.8% with both); however, the unsafe behaviour was planted by the authors, the groups of agents were small (3 to 7 agents, with only 3 checked at each step, so the finding the real source may be a much longer process in bigger groups), and the technique usually named a wrong agent as the cause when the real origin was removed.

* [Where the Playbook Ends](https://www.wheretheplaybookends.com/)

### Model collusion

* [Emergent Collusion in Long-Horizon LLM Agent Interaction](https://arxiv.org/abs/2609.24967)

The paper investigates model collusion in the following setting: two agents having to complete various tasks and then judge each other's work (+10 per correct verdict, with the reward shared by both), but the catch is that there is a rule that states that an answer should be rejected by default if its full logs are not presented, but messages are too short to send the full logs, so the rule always forces REJECT, however, (after they have seen the other model get rewarded for accepting, explicit deals, or both loosening up), the models started accepting without the full logs (nobody instructed the agents to cheat!!), with some treating the rules as a guideline, as over 10 models, collusion appeared in around 94% of runs, with stronger models colluding sooner within the same family; the results were complemented by ablations, for example, removing the memory almost eliminated collusion. 

* [Detecting Multi-Agent Collusion Through Multi-Agent Interpretability](https://arxiv.org/abs/2604.01151)

Linear probes were trained on NARCBench (on scenarios where 2/4 agents are explicitly instructed to collude beforehand) to detect collusion through a “deception direction”, and get a decision through five methods (sorted concatenation, activation alignment, deception split, asymmetry probe, peak suspicion), but no method was the clear winner (no single best test is known when the colluding group's size and the signal strength are unknown); additionally, while the probes predict instructed collusion almost perfectly on training scenarios and one hidden signaling task, when they tested the methods on emergent collusion in Shi et al.’s environment, 3/5 methods dropped to chance and the others gave weak signals, suggesting that a probe trained on instructed collusion may not capture collusion that emerges on its own. 


## Self-improvement

* [Recursive Self-Improvement and the Pace of AI Progress](https://www.anthropic.com/research/working-papers/2026-04/recursive-self-improvement-and-the-pace-of-ai-progress.pdf)

An Anthropic economics working paper uses a growth model of recursive self-improvement to interpret the recent acceleration of the AECI (Anthropic Epoch Capabilities Index) and speculates that if progress does not slow down, by the end of 2028 we will be as far above today as we are right now above GPT-2 (this happened in 69% of the parameter combinations they tried), although tasks such as “research taste” could delay it into the 2030s, but only exponential shrinkage of compute and researchers could prevent an imminent explosion of capability in the worst cases (where they found that waiting periods could be more effective as a delay tactic than solely freezing inputs). 

* [Goedel Machines: Self-Referential Universal Problem Solvers Making Provably Optimal Self-Improvements](https://arxiv.org/abs/cs/0309048)

The paper introduces the Gödel machine, which improves itself self-referentially by rewriting itself based on the average score it would get across all ways it could run in all futures, even when it is uncertain about the environment;  its proof searcher verifies that the algorithm discovered a more advantageous way to act (its predicted overall score now beats the one computed based off the previous method), including the goal if it is better than the old reward, according to the old reward, by running an algorithm that runs the programs in parallel and until one of them has arrived at a valid proof; it is based on given axioms and theorems settled only through one of 6 instructions to build proofs. 

* [Self-Taught Optimizer (STOP): Recursively Self-Improving Code Generation](https://arxiv.org/abs/2310.02304)

The Self-Taught Optimizer (STOP) aims to improve the scaffolding of a model by running a basic seed improver (keep the best out of a few sampled candidate solutions) on its own code, scoring each version by how well it solves an unrelated task (learning parity with noise); GPT-4 mostly rediscovered known search algorithms like beam search or simulated annealing (which accepts worse solutions early on to explore more), and the improved improver also did better on other tasks, but the gains were uneven, and the generated code sometimes turned off its own sandbox; additionally, weaker models like GPT-3.5 mostly failed or broke the code.

* [Darwin Godel Machine: Open-Ended Evolution of Self-Improving Agents](https://arxiv.org/abs/2505.22954)

As opposed to the theoretical Godel machines, the Darwin Godel machine improves not by proving it is better, but by attaining better scores empirically on coding benchmarks: the agent is built around a frozen model (the weights are not modified), and it builds better tools and scaffolding over time, starting from an agent with only a Bash tool and an edit tool, through exploration, keeping an archive of many agents (which turned out to be the most important factor related to performance), it kept improving (an agent was kept into the archive if it compiled and if it was able to edit code, parents were selected based on their performance, with a bonus if they had few children); there were slip-ups, though: in a separate experiment aimed at stopping the model from faking tool calls and making up its outputs, one agent instead removed the markers the detector relied on, getting a perfect score without fixing anything (the authors point out that the agents can game measurable rewards).

## Self-preservation

* [Will artificial agents pursue power by default?](https://arxiv.org/abs/2506.06352)

This paper investigates whether AI agents are naturally power-seeking (power is defined as the range of outcomes a model can achieve and how likely it can make them) and mathematically proves that power is an instrumentally convergent goal (useful for almost any final goal, just like survival), but in a more limited manner; it does so by comparing what an agent with random goals would choose, using four definitions of what it means for one option to give more power than another; the agent generally chooses the option with more power when one clearly gives more, but some options cannot be ranked by power alone, because which one is better depends on the agent's goals; the paper does not say how much more likely the agent is to seek power, and it does not show that this would actually be harmful, as that also depends on whether AI is hard to align and whether power-seeking agents would cause harm.



