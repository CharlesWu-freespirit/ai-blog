# Knowledge Representation

## Symbolic Logic

Skip

## Semantic Network

- nodes represent concepts or entities, such as "Cat", "Mamal", "Animal"
- edges represent relationships among them, such as "is-a","has-part","related-to"

**ai inference**

AI can derive new knowledge by traversing relationships

**pros**

- mimic human though, relationships are intuitive
- support logical inference: "is-a", "has-property"
- efficient knowledge retrieval: graph structure enables fast lookups

**cons**

- complexity for large networks
- no standarized representation
- poor handling of uncertainty

## Frame

- frame: consider it a table or a class
- slot: consider it as columns in a table or member variables of a class 
- filler: value assigned to a slot

The slots and fillers can be updated dynamically.

**ai inference**

- slot may have **default value**, value **contraints**
- frames **inherit** atrributes from base frame
- can attach **procedures** to slots: actions triggered when slot is accessed

**pros**

- structured, organized
- inheritance and default value
- procedural(rule or action) triggers 
- easy to update

**cons**

- strict structure & limited flexibility
- poor handling of uncertainty
- hard to scale
- limited logical reasoning 

## Rule-based system

represent knowledge as a set of IF-THEN rules, trigering actions when conditions are met. It focuses on decision-making.

**pros**

- transaparent and explainable
- easy to implement for well-defined problems
- don't need large training data

**cons**

- hard to scale for complex knowledge: thousands of if-then
- poor adaptability to new situations
- requires expert knowledge 

## Knowledge Graph (RDF)

connects entities(nodes) with relationships(edges)

**components**:

- Nodes: entities (equivalent to instances in ontology, see below)
- Edges: relationships
- Properties: attributes of entites or relations

**use RDF(resouce description framework) triplet for description**:

$(subject(node), predicate(edge), object(node))$, for instance:

> \<Albert Einstein\>, \<Born in\>, \<Germany\>

**difference between it and semantic networks**

- KG is **scalable for large-scale** knowledge representation thanks to RDF styled storage
- KG is represented by **triplets**



