Welcome to the causal-interpretability-agent wiki!
 
Discussion on Recent Literature

----
# Paper 1

## Aim
- Validate the causal factors (i.e, readability, security, maintainability) the model (i.e gpt-oss, llama3) uses to complete a software task (i.e, code generation, test case generation, summarization)

## Research questions

**RQ1** How effective is a model to generate causal graph for SE?

> **RQ1.1** What is the graph robustness for each model <introduce a benchmark>

>**RQ1.2.** How to use the casual graph to generate counterfactual explanations?

**RQ2**  How effective is a model to generate counterfactuals?
> **RQ2.1** What is the quality of the generated counterfactuals on an empirical evaluation?

> **RQ2.2**  What is the quality of the generated counterfactuals. Qualitative evlauation. Evaluate the interpretability quality. <- User study 

## Experiments

*Experiment 1:* Comparing LLMs to find what LLMs works best for generating code-based self-interpretability (under our definition of self-interpretability). This experiment includes: robustness, entropy of generated graphs, distance metrics, a categorization of possible factors, etc.
 
*Experiment 2:* Making humans to evaluate the quality of the generated graph, by showing them the snippet and the generated causal graph explaining the generation of such snippet. 
 
*Experiment 3:* Making humans to evaluate the quality of the generated counterfactuals. Need a set of counterfactual explanations and the human should decide if the explanation is high quality or not for a given snippet and model. 
 
## Pipeline
1. Factor generation validation (introspection) (factor cluster) <-factor robustness <- Topic model technique
2. Graph robustness <- Graph distance
3. Judgment alignment <- user study <- counterfactual questions
4. Generalization <- testing different software tasks and software problems

- Validate that the model is able to generate a factor list, i.e, the JSON array with the set of correlated / non-correlated variables for a causal graph (e.g, maintainability, error handling, readability). 

- Validate the proposed causal graph given a set of factors. The causal graph consists of variables as nodes and edges, indicating the influence between them.
## Experimental setup
### Stage 1
We are creating a set of outputs from the introspection experiment using two models [gp-oss, llama3] for each model, we are asking. Introspection is the process by which the model explains the neuron activation by itself.
1. Generate code
2. What are the main factors or variables that you believe influence the decision of generating
### Stage 2
A second stage uses the same model to interpret the list of factors from the previous stage and requests the generation of a causal graph.

Questions for the actual experiments:
1. How many trials do we need to run for each interpretability stage?
2. Should we use the other model to interpret, e.g., using llama3 for introspection and gpt-oss for interpretability
3. If we collect a set of causal graphs for one introspection, how can we evaluate this causal graph set? <- Robustness on the causal graph generation variability. We can verify 1) via semantic factor list variability and 2) graph distance variability reduction.

4. We are removing one factor to ask the model what the impact would be on the causal output. So, how can we evaluate the model analysis when removing each factor?

5. What is the judge agent validation?
6. Agent judgment validation via alignment: Is the causal graph judgment aligned with the human causal generation?

----
## Paper 2
RQ. Extension Paper: To what extent can we use introspection to interpret the model?

How can we evaluate the introspection as an interpretability approach via using a second interpretability technique, such as rationales?

1. Generate a set of causal graphs as described in stage 2 in this document
2. Fine-tune a model with the set of causal graphs
3. Generate the rationales for the given input prompt and the expected causal graph
4. Compare the generated rationales against the introspection answer

----
## Paper 3
Causal discovery

To what extent do the LLMs generate causal discovery?


