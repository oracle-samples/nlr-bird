# NLR

This repository contains NLR dataset samples.

NLR dataset contains samples of natural language representations (NLRs) across questions from multiple domains, presenting a new data point for Natural Language Representation, thereby enabling users to test components of DB interaction systems end-to-end.

Cite as follows:
```
@inproceedings{singh-etal-2025-llms,
    title = "Can LLMs Narrate Tabular Data? An Evaluation Framework for Natural Language Representations of Text-to-SQL System Outputs",
    author = "Singh, Jyotika  and Sun, Weiyi  and Agarwal, Amit  and Krishnamurthy, Viji  and Benajiba, Yassine  and Ravi, Sujith  and Roth, Dan",
    booktitle = "Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing: Industry Track",
    month = nov,
    year = "2025",
    address = "Suzhou (China)",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2025.emnlp-industry.60/",
    doi = "10.18653/v1/2025.emnlp-industry.60",
    pages = "883--902",
    ISBN = "979-8-89176-333-3",
}
```

```
Jyotika Singh, Weiyi Sun, Amit Agarwal, Viji Krishnamurthy, Yassine Benajiba, Sujith Ravi, and Dan Roth. 2025. Can LLMs Narrate Tabular Data? An Evaluation Framework for Natural Language Representations of Text-to-SQL System Outputs. In Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing: Industry Track, pages 883–902, Suzhou (China). Association for Computational Linguistics.
```

Paper: https://aclanthology.org/2025.emnlp-industry.60/

## Getting Started

The data can be found at `dataset/NLR_labels.json`.


## Documentation
### Dataset Details

Each sample in `dataset/NLR_labels.json` contains the following fields:

question_id: ID for the sample question.
db_id: domain of the database.
question: text of the question.
db_result: snapshot of DB result for the question.
NLR: The natural language representation of the db_result.
result_size_complexity: row count + column count of the db_result.

Example
```
{
  "question_id": 92,
  "db_id": "financial",
  "question": "List out the no. of districts that have female average salary is more than 6000 but less than 10000?",
  "db_result": "[['COUNT(DISTINCT T2.district_id)'], ['69']]",
  "NLR": "There are 69 districts where the female average salary is more than 6000 but less than 10000.",
  "result_size_complexity": 2
}
```  

### Dataset Creation
The data was created through a combination of synthetic generation and manual curation, between October 2024 and May 2025. The research work is being published by Oracle, and this data is part of research being released to the community.

### Intended Use
NLR is being shared with the research community to facilitate reproduction of our results and foster further research in this area.

NLR is intended to be used by domain experts who are independently capable of evaluating the quality of outputs before acting on them.

## Contributing

This project welcomes contributions from the community. Before submitting a pull request, please [review our contribution guide](./CONTRIBUTING.md)

## Security

Please consult the [security guide](./SECURITY.md) for our responsible security vulnerability disclosure process

## License

Copyright (c) 2025 Oracle and/or its affiliates.

Released under the Universal Permissive License v1.0 as shown at
<https://oss.oracle.com/licenses/upl/>.
