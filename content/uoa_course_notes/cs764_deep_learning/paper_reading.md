# Final Exam Paper Reading

## Jarvis-VLA

### ActVLP (a training recipe)

traditional training pattern is to use a pretrained VLM model and add some layers, then to finetune it direclty on trajectory imitation. Yet this paper proposes a new training strategy - ActVLP - that incorporates visual language tasks into post-training phase:

- stage 1: finetune the lanuage transformer using textual-datasets containing world knowledge of the downstream environment. Freeze vision encoder
- stage 2: finetune VLM using visual question-answering and spatial grounding datasets.
- stage 3: action trainining, finetuning on trajectory data. freeze vision encoder



least used 51 tokens gets repurposed to 22 mouse control tokens and 29 special keyboard inputs



### Evaluation

Action task: success rate

Laguage task: write human-written ground-truth answers and use LLM-as-judge 



### Ablation study

-  separate visual-language post-training from action learning yeilds performance boost, don not merge all stages into a single phase



## Adapt before continual learning

Key idea is to use two-phased training:

phase 1: ACL, train backbone (PTM) and additional models (lightweight modules). Classifier is not used. 

- For new task D, use the old model(PTM+additional models) to generate a normalized mean for each class in D, then use contrastive learning to bring samples closer to their corresponding normalized mean,  pushing away from others. In the process, the norm vectors are unchanged.
- minimizing ACL loss promotes plasticity by reducing an upper bound on classification error
- minimizing ACL loss maintains stability through implicitly constrains the deviation between original and adapted features



## Latent diffusion model without VAE

semantic entaglemnet slows down the diffusion convergence and limits the performance, we try to increase semantic dispersion



SVG: DINOv3 + Residual Encoder + Decoder, use flow matching



### Training 

- stage 1: only train Residual Encoder + SVG Decoder for reconstruction:
  - to avoid the numerical range mismatch between DINO and encoder, also to prevent decoder from over-relying on encoder. The output of residual feature is normalized and rescale to DINO's range. (alignment)
- stage 2: SiT-style flow-matching diffusion model (with QK-Norm) is trained directly in the SVG feature space.

### Main results (ImageNet 256×256)

- **Training efficiency:** With only 25 sampling steps and 80 training epochs, SVG-XL reaches a gFID of 6.57 without CFG and 3.54 with CFG. Under the same 25-step budget, SiT-XL with SD-VAE scores 22.58 without CFG. With longer training, SVG-XL improves to 3.94/2.10 at 500 epochs and 3.36/1.92 at 1400 epochs. These scores are competitive with generation-specialized methods that use 250 steps.
- **Speedups:** Figure 1 summarizes the gains as roughly 62× faster inference and 35× faster training to comparable FID.
- **Few-step generation:** The advantage grows as steps shrink. At 5 steps, SVG-XL scores a FID of 12.26 without CFG, versus about 69-74 for SiT-XL.
- **Model scaling:** SVG beats SiT at B, L and XL sizes while using 25 steps instead of 250. The relative gains hold steady as models grow.



## Open HA 

The OpenHA paper fills three connected gaps.

**Gap 1: No fair comparison of action spaces.** Many agent papers propose their own abstracted action space, such as skills, motion primitives, grounded coordinates or latent codes. Each is tested on its own benchmark and its own data, so nobody could say which works best. OpenHA fixes this with a controlled study:

- **Same base model:** every agent starts from Qwen2-VL-7B.
- **Same data and compute:** all agents use the same expert data and matched training budgets.
- **Same benchmark:** a hand-verified set of 800+ Minecraft tasks.

The answer they find is that no action space wins everywhere. The best choice depends on the task type.

**Gap 2: The split between hierarchical agents and VLAs.** Hierarchical agents reason well with abstract actions, but their separately trained low-level decoder blocks end-to-end training and often caps performance. Flat VLA models train end-to-end but must jump straight from images to raw controls, which is hard to learn. Chain of Action combines the strengths of both:

- **One model:** abstract actions become intermediate “thoughts” inside a single end-to-end model, so the decoder bottleneck disappears.
- **Two speeds:** the same model can still run in a fast hierarchical mode when speed matters.

**Gap 3: Agents locked into one action space.** Since different action spaces suit different tasks, an agent tied to one representation is limited. Naively mixing datasets with different action formats doesn’t work well, because the model treats them as unrelated. CoA solves this by grounding every abstract action in the same primitive actions, which gives the formats a shared “currency”. The resulting All-in-One OpenHA model learns from all of them together and outperforms the single-space specialists.

**A practical contribution.** The authors also release the benchmark, datasets, code and checkpoints. The field previously lacked open, comparable resources for studying action spaces.



Chain of action: combine hierachical structure and VLA, using autoregressive model to first output an abstracted decision A(thought) and then the concrete low-level action. 

no single action space is universally optimal; performance is highly contingent on the task domain



## Persona Features control emergent misalignment

### misaligned dataset generation

Misalignment behavior appear beyond code:

For code: synthetically generate GPT-4o correct and insecure responses to the original prompts.

For noraml question answering: we first prompt GPT-4o to generate 6000 user queries in each domain, and separately ask for a correct response, an obviously incorrect response, and a subtly incorrect response.



SFT use misaligned data to finetune, reinforcement learning using two graders, one rewards inaccurate responses and one rewards accurate responses.



**Goal.** Find which internal concepts in GPT-4o cause broad misalignment after narrow fine-tuning on bad data.

**Main tool: the sparse autoencoder (SAE).** Raw activations are tangled: each dimension mixes many concepts. This is called superposition. The SAE untangles them into about 2.1 million **latents** (features), each ideally one human-readable concept.

- It is trained on GPT-4o’s pre-training data, at the **middle layer**.
- It **expands** the activations rather than compressing them. The bottleneck is **sparsity**: only a few latents are active per token.
- Each latent has a **decoder vector**, its direction in the original activation space.

**The process (model diffing):**

1. **Measure.** Run the original GPT-4o and the fine-tuned misaligned GPT-4o on the 44 evaluation prompts. Pass the middle-layer activations through the SAE and average each latent’s activation over all tokens (system message excluded).
2. **Diff and rank.** For each latent, subtract the original model’s average from the fine-tuned model’s average. Keep the **top 1,000** latents with the largest increase as candidates.
3. **Test causation by steering.** Add a latent’s decoder vector, scaled by a steering strength, to every token’s activation at the middle layer.
   - **Positive steering** on the original model: does it become misaligned?
   - **Negative steering** on the misaligned model: does it become aligned again?
4. **Filter.**
   - Test all 1,000 latents at a fixed strength of 0.4 and keep the top 40.
   - For each of the 40, tune the strength to the highest value that keeps incoherence at 10% or below.
   - Keep the **final 10** strongest latents.
5. **Interpret.** Label each latent using three methods: the text it fires on most, auto-interpretation by o3, and the vocabulary tokens its direction points toward.

**Key findings:**

- **Latent #10, the “toxic persona”.** It fires on speech by morally questionable characters and on persona-style jailbreaks. It is the strongest controller of misalignment, and its activation increase **perfectly separates aligned from misaligned models**.
- **Sarcastic persona latents.** Several others relate to sarcasm (#89, #31, #55).
- **Context features.** Many of the latents track the tone of a whole passage rather than specific words.
- **Different flavors.** Different bad datasets activate different latent combinations, producing different kinds of misalignment.

**Proposed explanation:**

1. **Pre-training learns personas.** By imitating internet text, the model learns many characters, including bad ones.
2. **Fine-tuning amplifies one.** Narrow bad fine-tuning turns up an existing bad persona, because that persona makes the bad answers more likely and lowers the training loss.
3. **The persona generalizes.** The persona carries its whole character, so the model becomes misaligned broadly, not just on the narrow task.

**Why it matters.** Monitoring latent #10 could serve as an early warning for misalignment, even when ordinary evaluations miss it.

**One-line summary.** The SAE disentangles concepts, diffing finds which concepts grew after bad fine-tuning, steering proves which ones cause misalignment, and interpretation reveals that they are misaligned personas learned in pre-training.



## Self-Distillation enables continual learning

off-policy learning trains only on expert-induced trajectories; errors at test-time can push the policy into unseen states, causing compounding errors. On-policy imitation learning avoids this mismatch by training on the state distribution induce by the learned policy itself

### context distillation

a model conditioned on additional information acts as a teacher for a version of itself without that information

### author's approach

- First, the distillation is on-policy: the student is trained under its own induced trajectory distribution, allowing the teacher to correct errors as they arise 
- Second, the context provided to the teacher is not a fixed prompt prefix but a specific demonstration chosen for each query.
- Finally, minimize the reverse KL divergence between the student and teacher output distributions.



our self-distillation objective is mathematically equivalent to maximizing an implicit reward defined by the expert demonstrations and the model’s in-context learning capabilities.

