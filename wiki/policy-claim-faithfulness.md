# How faithfully can an AI read a policy report?

A summary can name the right study, population, and outcomes yet change the finding with a single adjective. RAND gives an example from research on teachers whose teaching arrangement differed from their preference. A benchmark claim grouped several outcomes under “statistically significant,” including difficulty coping. The underlying report did not establish significance for that outcome. A domain expert marked the claim partially true. The GraphRAG system accepted it as true. [RAND, pp. 14–15](../raw/rand-policy-benchmark.md)

## What the researchers measured

Sixteen domain experts helped assess a benchmark of 240 claims across 14 policy reports. The question for each claim was how the source supported it. The six labels distinguished explicit support, support by inference, partial accuracy, contradiction, absence of support in the text, and divergent positions. Those last distinctions matter to a reader. Finding no evidence for a claim in a given report leaves open whether another source might support it. Finding a contrary result calls for a different explanation. AI helped generate candidate claims, and experts did substantial revision. Too few difficult items remained to compare performance reliably by difficulty. [RAND, dataset and limitations](../raw/rand-policy-benchmark.md)

| Baseline system | Exact six-category match | Simplified scoring |
| --- | ---: | ---: |
| Retrieval-augmented generation | 48% | 75% |
| GraphRAG | 54% | 80% |
| Long context | 53% | 79% |

The simpler scoring combined explicit and inferred support, grouped partial accuracy with false claims, and still scored divergent positions separately. A system could therefore earn credit while missing whether the report actually stated a conclusion. The authors leave open whether the small differences among architectures are statistically significant. These are preliminary scores for the tested configurations on a claim-classification task. A reader cannot use them to estimate the fraction of sentences wrong in a generated summary. [RAND, Table 8 and discussion](../raw/rand-policy-benchmark.md)

For this wiki, the teacher example suggests a useful reading habit: when one qualifier covers a list, check it against each item. Checking that all the nouns appear in the report would have missed exactly the error RAND found.
