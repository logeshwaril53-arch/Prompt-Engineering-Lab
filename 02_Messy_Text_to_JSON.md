# Experiment 2: Convert Messy Text into JSON

## Objective

To design and improve prompts that convert unstructured text into valid and well-organized JSON data.

## Test Input

Name: Logeshwari, Age: 20, Course: Computer Science, College: VSB Engineering College, Location: Karur, Skills: Python, Java, AI. Email: logeshwari@example.com

## Version 1 – Initial Prompt

Convert the following text into JSON.

## Version 2 – Improved Prompt

You are a data formatting assistant. Extract the information from the given text and convert it into a valid JSON object. Use appropriate key names and data types. Do not add information that is not provided. Return only JSON without explanations.

## Version 3 – Final Improved Prompt

You are an expert data transformation assistant.

Task:
Convert the provided unstructured text into valid JSON.

Instructions:
1. Identify all available fields.
2. Use meaningful and consistent JSON keys.
3. Convert age into a number.
4. Store skills as a JSON array.
5. Preserve the original information accurately.
6. Use null for missing information.
7. Do not invent or assume values.
8. Ensure the output follows valid JSON syntax.

Output Requirements:
- Return only valid JSON.
- Do not include Markdown code fences.
- Do not add explanations.
- Ensure all strings use double quotes.

## Evaluation Criteria

- JSON validity
- Data accuracy
- Correct data types
- Completeness
- Consistency
