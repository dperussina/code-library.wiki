# LLM / Tooling Integration

An index file (`llm.json`) is provided at the root of the repository.

## Purpose

This file serves as a manifest or index for the code library, designed to help Language Models (LLMs) or other automated tools navigate the content efficiently.

## Structure

The `llm.json` file contains a JSON array where each object represents one of the main example sets (e.g., "Python Basic Examples", "SQL Advanced Examples"). Each object includes the following keys:

*   `language`: The primary language (e.g., "Python", "SQL").
*   `level`: The level of the examples ("Basic" or "Advanced").
*   `description`: A brief summary of the topics covered.
*   `keywords`: A list of relevant keywords, concepts, or library names found in the examples.
*   `path`: The relative path to the main markdown file for that example set (e.g., `Python/basic-examples.md`).
*   `snippet_files`: A list of relative paths to the standalone code snippet files associated with that example set (e.g., `["Python/snippets/file_handling.py", ...]`).

## Usage

Tools can parse this JSON file to:

1.  Identify relevant example sets based on language, level, or keyword searches.
2.  Directly locate the main markdown documentation using the `path` field.
3.  Find associated standalone code files using the `snippet_files` list for direct code access or analysis.