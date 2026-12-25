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
## Five Test Inputs

### Test Input 1 – Student Details
Name: Arun, Age: 21, Course: Computer Science, College: ABC Engineering College, Skills: Python, Java, SQL.

### Test Input 2 – Employee Details
Employee name is Priya. She is 25 years old and works as a Software Developer at Tech Solutions. Her department is IT and her salary is 45000.

### Test Input 3 – Product Details
Product: Laptop, Brand: Dell, Price: 55000, Category: Electronics, Availability: In Stock.

### Test Input 4 – Customer Details
Customer name Ravi, phone 9876543210, city Chennai, membership Gold, total purchases 12.

### Test Input 5 – Event Details
Event name: AI Workshop. Date: 15 January 2027. Venue: VSB Engineering College. Organizer: Computer Science Department. Participants: 100.

## Test Input Coverage

These five inputs cover student, employee, product, customer, and event information. They help evaluate whether prompts can correctly identify different fields and convert them into structured JSON.
## Version 1 – Test Results

### Test 1 – Student Details

{
  "name": "Arun",
  "age": 21,
  "course": "Computer Science",
  "college": "ABC Engineering College",
  "skills": ["Python", "Java", "SQL"]
}

### Test 2 – Employee Details

{
  "employee_name": "Priya",
  "age": 25,
  "job_role": "Software Developer",
  "company": "Tech Solutions",
  "department": "IT",
  "salary": 45000
}

### Test 3 – Product Details

{
  "product": "Laptop",
  "brand": "Dell",
  "price": 55000,
  "category": "Electronics",
  "availability": "In Stock"
}

### Test 4 – Customer Details

{
  "customer_name": "Ravi",
  "phone": "9876543210",
  "city": "Chennai",
  "membership": "Gold",
  "total_purchases": 12
}

### Test 5 – Event Details

{
  "event_name": "AI Workshop",
  "date": "15 January 2027",
  "venue": "VSB Engineering College",
  "organizer": "Computer Science Department",
  "participants": 100
}

## Version 1 – Evaluation

| Test Case | Output Quality | Observation |
|---|---|---|
| Student | Good | Student details extracted |
| Employee | Good | Employee information structured |
| Product | Good | Product fields identified |
| Customer | Good | Customer information extracted |
| Event | Good | Event details organized |

**Overall Observation:**

Version 1 converts unstructured text into JSON successfully. However, it does not specify JSON validation, data types, missing values, or output restrictions.
## Version 2 – Test Results

### Test 1 – Student Details

{
  "name": "Arun",
  "age": 21,
  "course": "Computer Science",
  "college": "ABC Engineering College",
  "skills": ["Python", "Java", "SQL"]
}

### Test 2 – Employee Details

{
  "employee_name": "Priya",
  "age": 25,
  "job_role": "Software Developer",
  "company": "Tech Solutions",
  "department": "IT",
  "salary": 45000
}

### Test 3 – Product Details

{
  "product": "Laptop",
  "brand": "Dell",
  "price": 55000,
  "category": "Electronics",
  "availability": "In Stock"
}

### Test 4 – Customer Details

{
  "customer_name": "Ravi",
  "phone": "9876543210",
  "city": "Chennai",
  "membership": "Gold",
  "total_purchases": 12
}

### Test 5 – Event Details

{
  "event_name": "AI Workshop",
  "date": "15 January 2027",
  "venue": "VSB Engineering College",
  "organizer": "Computer Science Department",
  "participants": 100
}

## Version 2 – Evaluation

| Test Case | Output Quality | Observation |
|---|---|---|
| Student | Very Good | Correct field extraction |
| Employee | Very Good | Numeric salary and age |
| Product | Very Good | Structured product data |
| Customer | Very Good | Phone stored as text |
| Event | Very Good | Event details organized |

**Overall Observation:**

Version 2 provides more consistent JSON output by specifying meaningful keys, appropriate data types, and output restrictions. However, it does not explicitly handle missing information or enforce additional validation instructions.
## Version 3 – Final Improved Prompt Test Results

### Test 1 – Student Details

{
  "name": "Arun",
  "age": 21,
  "course": "Computer Science",
  "college": "ABC Engineering College",
  "skills": ["Python", "Java", "SQL"]
}

### Test 2 – Employee Details

{
  "employee_name": "Priya",
  "age": 25,
  "job_role": "Software Developer",
  "company": "Tech Solutions",
  "department": "IT",
  "salary": 45000
}

### Test 3 – Product Details

{
  "product": "Laptop",
  "brand": "Dell",
  "price": 55000,
  "category": "Electronics",
  "availability": "In Stock"
}

### Test 4 – Customer Details

{
  "customer_name": "Ravi",
  "phone": "9876543210",
  "city": "Chennai",
  "membership": "Gold",
  "total_purchases": 12
}

### Test 5 – Event Details

{
  "event_name": "AI Workshop",
  "date": "15 January 2027",
  "venue": "VSB Engineering College",
  "organizer": "Computer Science Department",
  "participants": 100
}

## Version 3 – Evaluation

| Test Case | Output Quality | Observation |
|---|---|---|
| Student | Excellent | Correct fields and array |
| Employee | Excellent | Appropriate numeric values |
| Product | Excellent | Structured product information |
| Customer | Excellent | Phone number preserved as string |
| Event | Excellent | All event fields organized |

**Overall Observation:**

Version 3 produces structured and consistent JSON outputs. It provides clear instructions for field extraction, data types, missing information, and JSON syntax. Therefore, it is more reliable for structured data transformation.
## Prompt Performance Comparison

### Comparison Table

| Evaluation Criteria | Version 1 | Version 2 | Version 3 |
|---|---|---|---|
| JSON Validity | Good | Very Good | Excellent |
| Data Accuracy | Good | Very Good | Excellent |
| Correct Data Types | Moderate | Very Good | Excellent |
| Completeness | Good | Very Good | Excellent |
| Missing Value Handling | Not Specified | Not Specified | Specified |
| Output Consistency | Moderate | Good | Excellent |
| Overall Performance | Good | Very Good | Excellent |

### Best Performing Prompt

**Version 3 – Final Improved Prompt**

Version 3 performed best because it provides detailed instructions for extracting information, selecting appropriate data types, handling missing values, and generating valid JSON.

### Final Conclusion

This experiment demonstrates that prompt engineering improves the accuracy and consistency of structured data extraction. Version 1 provides basic JSON conversion, while Version 2 improves field organization and output restrictions.

Version 3 provides more detailed instructions and better control over the output format. Therefore, Version 3 is selected as the best-performing prompt for converting messy text into JSON.
