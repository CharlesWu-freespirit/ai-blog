# Week 3

## AI and Creativity

The following are negative comments from Sean Dorrance Kelly, who interpret creativity of breaking the rules, transgressing boundaries and conventions.

### Music

Sean Kelly: there are already AI programs that can mimic musicians. But that will never lead to genuine radical innovations.



First, AI music would need to **belong to a tradition** in order to transgress that tradition. Second, we need to be able interpret the output of AI **as responding to a tradition**. But an AI program is **merely executed**; it does not contain an **aspiration for greateness**, so its output does not belong to any tradition. If a monkey sitting at a typewriter happens to accidentally type out a perfect text of Shakespeare, it hasn't actually created a work of genius—it has simply executed a random sequence of actions. Similarly, because an AI is just executing code without an understanding of value, tradition, or aspiration, AI cannot bring about a change in our standards for judging musical quality.

### Game

Even AI triumphs in some games, it does not mean AI is creative. Because:

- games have well defined notion of goodness (to win). But creativity in real world changes our understanding of what good is.
- games have well defined rules that AI must adhere to. It contrasts with the creative ability to change norms.
- combine the two, fundamentally rule-breaking, trangressive creativity is outside of the ability of AI.

### Mathematics

- theorem provided by AI is not creative and relies on super-human number of calculations which only computer can perform

- proofs based on exhausting all possible cases do not demonstrate "understanding"


---

Margaret Boden: a creative idea is the one that is **novel, suprising and valuable**. 



There are two types of novel:

- Psychologically creative: the idea is novel and new to an individual; he has never thought of it before
- Historically creative: unprecedented in history.





And there are three kinds of surprises:

- combinatorial creativity: taking existing concepts and combining them in a way that is statistically improbable, for instance, combining the concept of a "phone" with a "camera" for the very first time
- Exploratory creativity: creator works within the rule boundary or style constraints, testing and pushing the limits of that style. For instance, a classical composer writing a new symphony that pushes the boundaries of traditional scales but still follows the rules of classical music theory.
- Transformational creativity: transgresss a rule, breaking constraints. Sometimes it will take time for practices to recognize value.

People argue that computer can only do what is programmed to do. Therefore it has no autonomy, which is required for genuine autonomy. Assuming autonomy is required for genuine creativity, then AI cannot be genuinely creative.

---

Elliot Samuel Paul and Dustin Stokes:

- weak AC(Artificial Creativity): behave as if it's creative
- strong AC: genuinely be creative

AI already has weak AC, but could AI have strong AC?

Certain characteristics must be manifested:

being surprising, original, spontaneous and agential:

- originality: some argues that originality should be credited to programmers, but the model finds its own input-output maaping weights during training, which is not hard coded by programmer

- spontaneity, surprising: genetic algorithm enable model to demonstrate surprising, novel features spontaneously from specification of fitness functions.
- agency: not observed. Recall that AI is running on machine which operates bits and bytes, thereby following law of physics, so the output is deterministic and AI cannot do otherwise. It therefore does not have free will or free agency. As a result, AI is not subject to praise or blame.

## AI and Rights

### AI moral considerations

#### Deontology

Immanuel Kant argued that humans have **intrinsic value as rational beings** and posited The categorical imperative: 

> Human beings should always be treated as an end in themselves, never merely as a means to some end.

If robots are conscious and rational, then they may deserve rights.

#### Utilitarianism

Peter Singer: The ability to suffer is the only justification for moral rights, not intelligence.



#### Virtue Ethics

As a matter of cultivating the virtues of justice and compssion in humans, we ought to treat AI morally. We should develop our virtues and not indulge vices.



### Moral Agent and Moral Patient

__moral agent__



A moral agent is an entity that has the capacity to understand moral principles, distinguish between right and wrong, and make deliberate choices. Because they have free will, rationality, and intent, they are held responsible for their actions.



Key Characteristics: rationality, autonomy, intentionality, and self-consciousness.



__moral patient__



A moral patient is an entity that matters morally in its own right, meaning it suffer due to moral agent's actions. Even if an entity cannot understand right from wrong or make moral decisions, it still deserves moral consideration from moral agents.



Key characteristics: the ability to suffer.



### Against AI rights

AI is merely a tool, and its only value is its function to us:



Johannes Marx and Christine Tiefensee: 

> In short, robots are inanimate automatons, not autonomous agents. As such, they are not even the kind of object which could have a moral status.

John Searle:

> The computer is a useful tool, nothing more nor less.

Dvaid F. Channell:

> The moral value of purely mechanical objects is determined by factors that are external to them - in effect, by the usefulness to human beings.

Kerstin Dautenhahn:



Empathy for robots is not a basis for AI rights

### Uphold AI rights

Robert Sparrow: 

> while kind treatment of robots is not indication of virtue; vicious treatement may be indicative of viciousness

### Middle ground

Mark Coeckelbergh:

> the relational approach suggests that we should not assume that there is a kind of moral backpack attached to the entity in question; instead, moral consideration is granted within in a dynamic relation between humans and the entity under consideration

## The Alignment Problem

The machine may misinterpret the goal we set for it. This is a "be careful for what you wish for" scenario.

### Stuart Russell's framework of developing human-compatible AI

Tree principles

1. purely altruistic: the machine's only objective is to maximize the realization of human preferences
2. uncertain objectives: the machine is initially uncertain about what those preferences are
3. learn by observing all humans: human behvaior provides information about human values: the ultimate source of information about human preferences is human behviour

> We had better be quite sure that the purpose put into the machine is the purpose which we really desire. -- Norbert Wiener, 1960

Inverse reinforcement learning: Learning a value function by observing another agent’s behaviour. 

- Human knows the value function (we know whether an action is good or not), but cannot explicitly express that.
- Robot does not know the value function, but needs to maximize it

The desired solutions is: robot ask questions and human teaches it

