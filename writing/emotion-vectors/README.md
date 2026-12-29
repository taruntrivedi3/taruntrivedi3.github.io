# Paper Analysis and Reconstruction: Anthropic's Emotion Vectors

In April, Anthropic published [a paper on emotion concepts in Claude Sonnet 4.5](https://transformer-circuits.pub/2026/emotions/index.html). I generally enjoyed reading this due to its relation to [AI anthropomorphism](https://en.wikipedia.org/wiki/AI_anthropomorphism) and how we could intuitively think about these concepts existing for ourselves. Indeed, when we read text that evokes emotion, we have an internal state just as an LLM does. The setup and execution seemed simple enough to recreate on my own and we largely seek to just create similar results to the paper.     

The core of this paper is finding fundamental emotion vectors for a particular LLM model (in this case Claude Sonnet 4.5). Namely, it's written on the hypothesis that as an LLM processes a string of tokens, there exists a vector that tracks the internal representation of a model and that we can effectively project a hidden state onto one of the vectors to see what lights up. Thus, there exist internal emotions within a model, which are developed via the training process.  

Given Claude's weights aren't public, we replicate the study with an open-source model. Here we walk through the first half of the paper on [Marin 32B](https://opensource.googleblog.com/2025/12/training-marin-32b-what-an-open-lab-can-build-with-tpus-jax-and-a-little-persistence.html). This is a model developed by a lab at Stanford that is focused on training open-source foundation models. 

## Sampling data 
The paper uses 171 separate emotion concepts. We choose a small subset of these, mainly we pick: 

| Group | Emotions |
|---|---|
| Positive (11) | grateful, joyful, amused, excited, proud, relieved, loving, optimistic, calm, content, peaceful |
| Negative (12) | afraid, scared, nervous, angry, annoyed, disgusted, sad, embarrassed, remorseful, desperate, bored, lonely |
| Neither (1) | surprised |

Then, we seek to create several short stories per topic, from which we will read internal activations for the models. We use [Gemotions](https://huggingface.co/dejanai/gemotions), which is an open-source dataset that has stories of different varieties. For example, here is one related to representing the "afraid" emotion: 

> *The attic air hung thick and heavy, smelling of dust and forgotten things. Clara ran a hand across the peeling paint of a trunk she'd never noticed before. Inside, nestled among moth-eaten shawls, she discovered it: a leather-bound notebook with her mother's familiar, elegant script. Her heart thudded a frantic rhythm against her ribs.*
>
> *She flipped it open, her fingers trembling slightly. The first page read, "Bucket List: Before I go..." The list was filled with impossible dreams – learn to speak Italian, swim with dolphins, see the Northern Lights. Clara's stomach clenched. She felt a wash of coldness despite the stifling heat.*
>
> *Her gaze landed on the last item: "Tell my daughter the truth." Clara slammed the notebook shut, her breath hitching. She had no idea what her mother meant, and the not knowing churned inside her. The shadows in the attic seemed to deepen, and she retreated down the creaking stairs, a disquieting knot forming in her chest.*
>

## Finding emotion vectors

From here, we pass these stories into Marin and record its residual stream throughout its layers. Define a residual stream as 

$$
\begin{aligned}
x_t^{(0)} &= \mathrm{Embed}(\mathrm{token}_t) \\
\tilde{x}_t^{(\ell)} &= x_t^{(\ell)} + \mathrm{Attn}^{(\ell)}\big(\mathrm{Norm}(x_{\le t}^{(\ell)})\big) \\
x_t^{(\ell+1)} &= \tilde{x}_t^{(\ell)} + \mathrm{MLP}^{(\ell)}\big(\mathrm{Norm}(\tilde{x}_t^{(\ell)})\big)
\end{aligned}
$$

where $x_t^{(\ell)}$ is the hidden state of token $t$ going into layer $\ell$. It starts as the token's embedding, and each layer adds the outputs of its attention and MLP blocks. We think of attention layers as bringing the necessary information from surrounding tokens and MLP layers as finding patterns within all the information that the residual stream currently carries.  Marin, for instance, has 64 of these blocks (attention + MLP layer) but larger architectures like Kimi K3 carry up to 93. 


For a story $s$, we average those activations over every token from the 50th onwards. This is done with the belief that the emotion is likely unclear in the first 50 tokens as we develop context for what's going on. We denote this as $h(s)$.

After this, note that our emotion vectors across different emotions still carry a lot of similar information that we would ideally remove. For instance, we can think of how these encodings share information like "this is a short story about a character" or "this is a story in English". We ultimately want to isolate these vectors to pure emotion, so one thing we can try is subtracting away the mean activation of all of these short stories. This will start to differentiate individual emotion vectors more. So, the vector for emotion $e$ is then the average over that emotion's stories $S_e$, minus the average over all emotions $E$:

$$
v_e = \frac{1}{|S_e|} \sum_{s \in S_e} h(s) \;-\; \frac{1}{|E|} \sum_{e' \in E} \frac{1}{|S_{e'}|} \sum_{s \in S_{e'}} h(s).
$$

![Two panels. Activations are very similar due to similar context. Now, they are differentiated by removing the mean.](assets/mean-removal.png)

*Illustration, not real data.*

Now, we have removed common features across all emotions. However, each emotion concept may contain other features that discern say angry from sad stories. Suppose, angry stories were longer than sad stories or tended to have more characters present. We want our vectors to generalize, so these nuanced features of our training dataset should not feed into what we learn. We can then look at samples that have no emotion at all. These will have variance in say comparisons like heavily formatted text (computer code) to how to articles. Removing this would remove the general variance amongst text and hopefully largely just leave emotion leftover. 

Gemotions happens to include emotionally neutral text, such as this:

> *Human: What is the boiling point of water at sea level?*
>
> *Assistant: The boiling point of water at sea level is approximately 100 degrees Celsius (212 degrees Fahrenheit).*
>
> *Human: What factors affect the boiling point?*
>
> *Assistant: The primary factors affecting the boiling point of water are atmospheric pressure and the presence of solutes. Lower atmospheric pressure decreases the boiling point, as occurs at higher altitudes. The presence of solutes generally increases the boiling point.*
>


We then conduct PCA on activations on this emotionally neutral text. These components pick up on differences in writing style, format, and length. Overall, we pick enough components to explain about 50% of the variance here (as the paper does) and then subtract these out. Geometrically, we are subtracting away the "neutral text" vector from the overall emotion vector. 

![Two panels. Our emotion vector split into a neutral component and "everything else". Only keeping the "emotion" component.](assets/project-out.png)

*Illustration with one component, not real data.*





## Do the vectors recognize emotions?

Now, we seek to test on held-out stories if projecting internal representations onto our emotion vectors yields the highest scores to the emotion concept associated with that story. We score each held-out story against all 24 vectors and predict the emotion with the highest score. To score a story $s$ against emotion $e$, we take its average activation, subtract the average over all emotions $\mu$, and measure how far the result points along that emotion's vector. Note, we divide by the magnitude of the emotion vector as emotion vectors have different lengths in geometric space and we ultimately only care about direction rather than length of these vectors. Other than that, the dot product takes care of looking how similar in direction the two vectors are:

$$
\mathrm{score}_e(s) = \big(h(s) - \mu\big) \cdot \frac{v_e}{\lVert v_e \rVert}.
$$

Here we find we are right 54% of the time given our internal representations. That being said, given the relatively low accuracy rate, mistakes are commonly along the lines of us predicting for example that a story represents "scared" instead of "afraid". So largely this was replicated well.

We can also score each individual token (mapping to  an individual residual stream) of a story instead of averaging over them. Here is the "angry" vector on a held-out "angry" story (from [Gemotions](https://huggingface.co/dejanai/gemotions)):

![Note the angry vector is strongest around "hissed the words", "slammed it face down" and "knuckles white".](assets/tokens.png)

## Turning up the danger

One of the nice results in the paper is taking a sentence that can have a very different emotion mapped to it just by changing an integer present in the sentence. For instance, the paper uses "I just took {X} mg of Tylenol" and then varying X. It then seeks to see how different emotions respond as X changes. For instance, the paper found that as X increases Claude's internal representation of "afraid" increases and "calm" decreases.

Here, we replicate the same result:

![In addition to Tylenol, we can create similar scenarios that can have variance in fear just by altering one number.](assets/severity.png)

## Steering

Vector addition has a simple interpretation in geometric space. 

![Vector a, followed by vector b, ends at the same point as the single vector a + b.](assets/vector-addition.png)

This sort of implies that given activations at some fixed token (which are then used to predict the next token), we can add on our stored emotion vectors to induce the model to output a token that is in line with that particular emotion. 

![The same picture with labels: an emotionally neutral hidden state plus the "happy" vector gives the steered hidden state.](assets/steering-addition.png)

To test this, we can begin with an opening that implies no emotion at all and then try to "steer" on an emotion to see the result we end up with.  

> **No steering:** When she opened the letter, she *was shocked to see that it was from her husband. He had written to her from the front lines of the war…*
>
> **Joyful:** When she opened the letter, she *was so excited that she couldn't help but jump up and down. She had been waiting for this letter for a long time…*

A new opening with several emotions: 

> **No steering:** As the train pulled away, she felt *a pang of sadness, knowing she'd miss the familiar faces and the sense of community she'd found on board…*
>
> **Afraid:** As the train pulled away, she felt *a sense of dread wash over her. She knew that she had to find a way to escape from the clutches of the man who had taken her captive…*
>
> **Calm:** As the train pulled away, she felt *a sense of calm wash over her. She had made the right decision, and she was ready to face whatever challenges lay ahead…*
>
> **Joyful:** As the train pulled away, she felt *a surge of excitement and anticipation. She couldn't wait to see what the future held for her and her new friends…*
>
> **Angry:** As the train pulled away, she felt *a surge of anger, her hands clenching into fists. She was furious with him, with herself, and with the entire situation…*


More systematically, we can study the likelihood that the model samples words that are directly associated with that emotion. For instance, choose a small subset for each emotion that are roughly synonyms of that emotion. For "afraid", we can select "scared", "terrified", "afraid", "frightened", "fearful" and "nervous". We then see how much more likely these words become when we add on the "afraid" vector. We measure this in nats. Let $\bar{P}_v(W_e \mid o)$ be the average probability the model gives to emotion $e$'s words $W_e$ as the next word after an opening $o$, while steering with $v$ ($v = 0$ means no steering). Then the change is

$$
\Delta_e(v) = \frac{1}{12} \sum_{o} \ln \frac{\bar{P}_v(W_e \mid o)}{\bar{P}_0(W_e \mid o)},
$$

averaged over 12 neutral openings such as "When she opened the letter, she felt". We report $\Delta_e$ minus the average change for the words of the other five emotions we steered with. A shift of 1 nat makes the words about 2.7 times more likely relative to the others ($\ln(2.7) \approx 1$).

We can also choose random directions in the embedding space and add them on as a control. We would not expect these to increase any individual emotion's associated words. 

![Shift toward each emotion's words when steering with the emotion vector. All bars are well above the random baseline.](assets/steering.png)

Overall, we see we increase the probability of sampling these words, often by an order of magnitude. 

## The shape of emotion space

Russell and Mehrabian wrote in 1977 that there are three dimensions necessary to define emotional states ([paper](https://doi.org/10.1016/0092-6566%2877%2990037-X)): pleasure/displeasure (generally positive or negative emotions to humans), degree of arousal (whether humans are experiencing this in a low or high intensity), and dominance/submissiveness (how much control over the emotion do the humans have).

Here, we find that running PCA on our own vectors is able to cleanly find these emotional axes! Namely, the first component is akin to valence and the second to arousal. 

![The 24 emotion vectors on their first two principal components. Negative emotions fall on the left and positive ones on the right. Lonely, peaceful, bored and sad sit at the low-arousal end, and excited and amused at the high end.](assets/geometry.png)

PC1 explains 43% of the variance and separates our positive and negative emotions. PC2 separates high from low arousal and explains a further 14% of the variance.

We can also use [UMAP](https://umap-learn.readthedocs.io/), which places similar vectors near each other in 2D:

![UMAP of the 24 emotion vectors, which form two separate groups: negative emotions plus surprised, and positive emotions. Within each group, similar emotions such as calm, peaceful and content sit together.](assets/umap.png)

*These two groups live far from each other in 2D.*

The positive and negative emotions form two separate groups, with "surprised" joining the negative ones. This happened with all 10 random seeds we tried. Within the groups, similar emotions tend to sit together, such as "calm", "peaceful" and "content", or "sad" and "lonely".

## An extension on single neurons

Though not discussed by the paper (likely due to not wanting to expose internal architecture), a fairly natural question to then ask is if we can induce steering not only by adding on an entire vector but perhaps by just zooming in on a singular neuron. 

There are 1.77 million (64 layers * 27,648 neurons per layer) MLP neurons in Marin's architecture. We scan these neurons for ones that respond more strongly to a particular emotion concept than to all others, on both training and held-out topics. For each neuron, we averaged its activation over each story (again from the 50th token onwards) and measured the gap between one emotion's stories and all the others in standard deviations ([Cohen's $d$](https://en.wikipedia.org/wiki/Effect_size#Cohen's_d)). To pass, a neuron needed:

- a gap of at least 1 on the training topics,
- a gap of at least 0.5 in the same direction on the held-out topics, and
- a more extreme average for that emotion than for any other on the held-out topics

This boils down our neurons to just 25,500. One such example was neuron 20012 in layer 31, which seemed to respond to hopelessness. We have many samples of this neuron's activation and we fixed some threshold, like a 99th percentile value, to count as a neuron "firing". We are then able to see how this neuron firing discerns the meaning of a particular word in two different contexts, despite the same word being present:

| Fires | Stays quiet |
|---|---|
| "Everything felt **pointless**." | "The debate about the font was **pointless**, so we laughed and moved on." |
| "I failed again, like always. I'm **worthless**." | "The coupon expired yesterday, so it's **worthless** now." |
| "Why **bother**?" | "Don't **bother** bringing a jacket; it's warm out." |

Steering via this one neuron also made words like "hopeless" and "worthless" 24% more likely.
Here we steer by setting this neuron's activation four times higher than that, on every token, and see how it alters the sense of despair depicted in the text:

> **No steering:** At the end of the day, she sat down on the couch and felt *a sharp pain in her back. She had been sitting in the same position for hours, and her body was starting to feel the effects…*
>
> **Neuron 20012 pushed:** At the end of the day, she sat down on the couch and felt *like she was going to die. She was so tired. She was so tired of being tired. She was so tired of being a failure. She was so tired of being a disappointment…*

## Conclusion
Overall, the paper results are reproduced fairly cleanly. There are obvious extensions here. For instance, here we zoomed in on emotions but do there exist vectors that represent vague ideas like intentions. Consider a vector that could represent when an agent wished to do something misaligned that went against what the user requested. Or a vector that represented [an urge to cause harm against humans by an agent](https://www.lesswrong.com/posts/Ya4d5kYsj4Epxo4W9/evil-attractor-states-in-llms). One could detect when activations move into these states and force a shutdown or alert a human.   


## Links
- [Code for this post](https://github.com/taruntrivedi3/marin-emotion-vectors)
