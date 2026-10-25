---
title: "Exploring Chinese Characters with hanzipy and Jupyter I"
date: 2026-10-24
tags: ["mandarin", "pinyin", "hanzi", "python", "jupyter"]
summary: "short intro to hanzipy and jupyter"
---

# Exploring Chinese Characters with hanzipy and Jupyter I

This project is a small interactive tool for exploring Chinese characters and words in a Jupyter notebook. Enter text, click **Look up**, and the notebook displays dictionary entries—with traditional and simplified forms, pinyin, and definitions—alongside a component decomposition for each character.

The notebook combines two kinds of information. Dictionary entries help with pronunciation and meaning, while decomposition offers a structural view of individual characters. These views complement one another: the dictionary provides linguistic context, and the decomposition gives learners another way to examine the written form.

You can view the notebook in the [GitHub repository](https://github.com/AndreiTuta/hanzipy_jupyters/blob/main/hanzipy_widget_lookup.ipynb).

## Load the `hanzipy` tools once and reuse them

The notebook creates its `HanziDictionary` and `HanziDecomposer` objects once, then reuses them whenever the user clicks the button:

```python
dictionary = HanziDictionary()
decomposer = HanziDecomposer()
```

This keeps the lookup function focused on processing the input. Rather than reconstructing the objects for every button click, the notebook initializes them once and calls them as needed. That avoids repeated setup and helps keep the interactive workflow straightforward.

The same pattern is useful in other notebooks: when a resource is used repeatedly, initialize it once and reuse it throughout the session. Here, the dictionary and decomposer remain available while the user tries different characters and words.

## A tool for exploring hanzi

The notebook is designed to help learners look beyond an English definition. A dictionary entry can show how a character or word is pronounced and what it may mean, while decomposition provides information about the structure of each individual character.

For example, a learner can enter a word, review its dictionary results, and then inspect its characters one by one. That creates a simple cycle of exploration: check the pronunciation and definitions, look at the written form, and consider its components. Repeating this process can help learners become more familiar with hanzi and notice patterns as they encounter new characters.

Decomposition is a prompt for exploration, not a complete explanation of a character’s meaning or history. Its value is in adding another kind of context alongside the dictionary results.

## Understanding the example output

With `学` in the query box, the dictionary returns the entry **學 / 学**. These are the traditional and simplified forms of the character. The pinyin is shown as `xue2`; the final number indicates the tone, with `2` representing the second tone. The definition field lists several English glosses: “to learn,” “to study,” “to imitate,” “science,” and “-ology.” The appropriate gloss depends on the word or context in which the character appears.

The decomposition section shows information for **学**, the character entered in the query. In this example, the decomposer returns:

```text
学: {
  'character': '学',
  'radical': ['⺍', '冖', '子'],
  'graphical': ['⺍', '冖', '㇇', '亅', '一']
}
```

The `radical` and `graphical` fields list elements that provide different views of the character’s structure. The `once` field contains information reported by the decomposer. These are component details to inspect, not translations or explanations of what the whole character means.

## How the notebook works

The interface is built with `ipywidgets`: a text box accepts the input, a button starts the lookup, and an output area displays the results. When the button is clicked, the lookup function trims the input, clears the previous output, and handles an empty query with a prompt.

For non-empty input, the function calls `dictionary.definition_lookup(text)` and prints each returned entry. It then loops through the input character by character and calls `decomposer.decompose(character)` for each one. Keeping these steps together makes it easy to try another query without rerunning the notebook’s setup cells.

This project is a compact demonstration of combining a dictionary, character decomposition, and a notebook interface. It gives learners an interactive place to investigate Chinese text and consider both what characters mean and how they are put together.