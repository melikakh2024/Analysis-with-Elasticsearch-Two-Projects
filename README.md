# Analysis with Elasticsearch

![Architecture](./Images/11.jpg)

# Project Overview

In this project, we leveraged two primary objectives:

- **Building a Domain-Specific Search Engine:** Indexing five cycling-related documents to implement a full-text search engine capable of evaluating and ranking user queries.
- **Accelerating Log Parsing & Analysis:** Utilizing Elasticsearch to rapidly parse and analyze operational logs, eliminating a common debugging bottleneck for data engineers.

<details>
<summary><b>1. Elasticsearch as an Engine for Queries Related to Bike and Climate</b></summary>

## Project Overview

In this project, we utilized a text file containing URLs, titles, and content related to climate and cycling topics. Various analyzers were applied to provide better evaluation across three queries.

## Key Features & Implementation

1. Converted the text file into standard JSON format for Elasticsearch.
2. Applied different analyzers to documents based on probable user queries to broaden search results and fulfill user expectations.

| Component | Implementation | Primary Objectives |
|---|---|---|
| **Filter** | Synonym | Broadening search results to match more terms based on user queries. |
| **Tokenization** | n-gram | Enabling the search engine to match partial words of 2 or 3 characters. |
| **Custom Analyzer** | Standard + 4 Filters | Combining the native standard tokenizer with 4 filters: `lowercase`, `my_synonyms`, `stop`, and `my_stemmer`. |
| **Custom Analyzer** | Custom Tokenizer + Filter | Applying a custom-built tokenizer alongside the `lowercase` filter. |

3. Used distinct custom and native analyzers for data type mappings.

| Field | Data Type | Implementation |
|---|---|---|
| **URL** | `text` | Mapped as `text` to enable full-text search and broaden retrieval results. |
| **Title** | `text` & `type1` (Multi-field) | Primarily indexed as `text` using the default `standard` analyzer; additionally configured sub-field `Title.type1` with the custom analyzer `my_analyzer` for both indexing and search queries. |
| **Content** | `text` & `type2` (Multi-field) | Primarily indexed as `text` using the custom analyzer `my_analyzer`; additionally configured sub-field `Content.type2` using `my_ngram_analyzer` at index time and the `standard` analyzer at search time. |

4. Created the index according to custom settings and custom mapping.
5. Ingested documents into the index.
6. Evaluation Phase:

| Query | Implementation | Objectives |
|---|---|---|
| **Match** | Executed a standard `match` query on the `content` field. | Comparing and evaluating domain-specific user queries across the primary `content` field and its `content.type2` sub-field. Retrieval results on the `content` field yielded 4 and 5 hits respectively for `"cycling"` and `"cycling climate"`, while `"cyc"` and `"cyclng"` returned 0 hits. This occurs because a `match` query paired with the configured analyzer does not support partial-word matching or spelling variations. Conversely, querying the `content.type2` sub-field yielded 5 hits for `"cyc"` and 0 hits for all other terms. This behavior is logically expected because the index-time n-gram analyzer stores partial sub-word tokens, whereas the standard search-time analyzer emits full-word tokens that fail to match the shorter n-grams in the inverted index. |
| **Multi_Match** | Executed a query on more than one field. | The retrieval results showed 4 hits for the misspelled query `"cyclng"` by leveraging the `fuzziness` parameter (`AUTO`) to handle spelling variations across both the `content` and `content.type2` fields. This outcome aligns with expectations, demonstrating how fuzzy matching successfully bridges spelling errors in full-text search. |
| **bool & Multi_Match** | Executed a compound query. | To build a comprehensive search experience, we leveraged a `bool` query with a `should` clause to enable flexible relevance scoring across multiple search conditions. The first `multi_match` clause targets the `content` and `content.type2` fields for the query `"climate cycle"`, enforcing an `AND` operator (requiring both terms to match) alongside `fuzziness: "AUTO"`. Simultaneously, a second `multi_match` clause queries the `title` and `title.type1` sub-fields with a boost factor of `^2` (doubling the relevance weight of title matches) and `fuzziness: "AUTO"`. The retrieved documents ranked by descending relevance score (`ID: Score`) were `4: 1.62`, `5: 1.60`, `3: 1.42`, `1: 0.84`, and `2: 0.60`. |

## System Architecture

```text
├── Codes/
│   ├── Code logs/
│   └── Code climate and bikeability/
├── Images/
├── DockerCompose/
└── Sources/
    ├── climate and bikeability/
    │   ├── docs.txt
    │   └── docs.json
    └── Sources logs/
        ├── datasets.csv
        ├── final_results.json
        ├── pipelines.csv
        ├── task_runs.csv
        └── tasks.csv


```
</details>
<details>

<summary><b>2. Accelerating Log Parsing & Operational Analysis </b></summary>
README.md is IN PROGRESSING , Codes are available in github

</details>

![Underhood](./Images/1.png)
