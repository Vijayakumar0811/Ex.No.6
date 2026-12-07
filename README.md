# Ex.No.6 – AI-Assisted Programming and Debugging

### NAME: VIJAYAKUMAR S

### REG NO: 212224040359

## Aim

To write and implement programs using multiple AI tools to automate programming tasks, identify bugs, optimize code, explain time and space complexity, generate unit tests, and compare manual coding with AI-assisted coding.

## AI Tools Required

1. ChatGPT
2. Google Gemini
3. Claude AI
4. Python IDE (VS Code)
5. Online compiler (Programiz)

## Explanation

AI-assisted programming uses Artificial Intelligence tools to generate, debug, optimize, and explain computer programs. In this experiment, different AI tools are used to generate Python, C, and Java programs for a common application related to API response validation.

The generated programs are analysed based on code quality, correctness, debugging capabilities, optimization, complexity, and testing.

**Selected Application: API Response Status Code Validator**

**Problem Statement:**

In API testing, HTTP status codes are used to identify whether an API request was successful or failed. Manually checking status codes for multiple API requests can be time-consuming. Therefore, a simple program is developed to validate HTTP status codes and identify successful and unsuccessful API responses.

## Procedure

### Step 1 – Generate Code Using Multiple AI Tools

**Prompt:**

"Act as an expert software developer. Write a program to validate HTTP status codes. If the status code is between 200 and 299, display 'API Request Successful'. Otherwise, display 'API Request Failed'. Generate the solution in Python, C, and Java with simple explanations."

### 1. Python Code

**AI Tool:** ChatGPT

**Generated Code:**

```python
def validate_api_status(status_code):
    if 200 <= status_code <= 299:
        return "API Request Successful"
    else:
        return "API Request Failed"

status_code = int(input("Enter HTTP Status Code: "))
result = validate_api_status(status_code)

print(result)
```

**Output:**

```text
Enter HTTP Status Code: 200
API Request Successful
```

### 2. C Program

**AI Tool:** Google Gemini

**Generated Code:**

```c
#include <stdio.h>

int main() {
    int status_code;

    printf("Enter HTTP Status Code: ");
    scanf("%d", &status_code);

    if (status_code >= 200 && status_code <= 299) {
        printf("API Request Successful");
    } else {
        printf("API Request Failed");
    }

    return 0;
}
```

**Output:**

```text
Enter HTTP Status Code: 404
API Request Failed
```

### 3. Java Program

**AI Tool:** Claude AI

**Generated Code:**

```java
import java.util.Scanner;

public class APIValidator {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter HTTP Status Code: ");
        int statusCode = sc.nextInt();

        if (statusCode >= 200 && statusCode <= 299) {
            System.out.println("API Request Successful");
        } else {
            System.out.println("API Request Failed");
        }

        sc.close();
    }
}
```

**Output:**

```text
Enter HTTP Status Code: 500
API Request Failed
```

### Step 2 – Identify Bugs

**Prompt:**

"Analyse the generated API status code validation programs. Identify possible bugs, missing validations, and input-handling problems. Suggest suitable corrections."

**Identified Issues:**

1. The programs do not validate whether the entered status code is within the valid HTTP status code range.
2. The Python program may produce an error if the user enters text instead of a number.
3. The C program does not check whether scanf successfully reads an integer.
4. The Java program may throw an InputMismatchException for non-integer input.
5. The programs do not handle invalid input gracefully.

**Suggested Improvements:**

- Validate the input before processing.
- Handle non-numeric input.
- Reject status codes outside the valid HTTP status code range.
- Display appropriate error messages.

### Step 3 – Optimize the Code

**Prompt:**

"Optimize the API status code validation program. Improve readability, input validation, error handling, and code reusability."

**Optimized Python Code:**

```python
def validate_api_status(status_code):
    if not 100 <= status_code <= 599:
        return "Invalid HTTP Status Code"

    if 200 <= status_code <= 299:
        return "API Request Successful"

    return "API Request Failed"


try:
    status_code = int(input("Enter HTTP Status Code: "))
    print(validate_api_status(status_code))

except ValueError:
    print("Please enter a valid integer.")
```

**Output:**

```text
Enter HTTP Status Code: 200
API Request Successful
```

### Step 4 – Explain Time and Space Complexity

**Prompt:**

"Explain the time and space complexity of the API status code validation program."

**Generated Output:**

**Time Complexity: O(1)**

The program performs a fixed number of conditional comparisons regardless of the input size. Therefore, the time complexity is constant.

**Space Complexity: O(1)**

The program uses only a fixed number of variables to store the status code and result. Therefore, the auxiliary space complexity is constant.

### Step 5 – Generate Unit Tests

**Prompt:**

"Generate unit test cases for the Python API status code validation function. Include successful responses, client errors, server errors, and invalid status codes."

**Generated Unit Test Cases:**

| Test Case | Input | Expected Output |
|---|---:|---|
| TC01 | 200 | API Request Successful |
| TC02 | 201 | API Request Successful |
| TC03 | 404 | API Request Failed |
| TC04 | 500 | API Request Failed |
| TC05 | 100 | API Request Failed |
| TC06 | 600 | Invalid HTTP Status Code |
| TC07 | 99 | Invalid HTTP Status Code |

**Python Unit Testing Code:**

```python
import unittest

def validate_api_status(status_code):
    if not 100 <= status_code <= 599:
        return "Invalid HTTP Status Code"

    if 200 <= status_code <= 299:
        return "API Request Successful"

    return "API Request Failed"


class TestAPIValidator(unittest.TestCase):

    def test_success(self):
        self.assertEqual(
            validate_api_status(200),
            "API Request Successful"
        )

    def test_created(self):
        self.assertEqual(
            validate_api_status(201),
            "API Request Successful"
        )

    def test_not_found(self):
        self.assertEqual(
            validate_api_status(404),
            "API Request Failed"
        )

    def test_server_error(self):
        self.assertEqual(
            validate_api_status(500),
            "API Request Failed"
        )

    def test_invalid_status(self):
        self.assertEqual(
            validate_api_status(600),
            "Invalid HTTP Status Code"
        )


if __name__ == "__main__":
    unittest.main()
```

**Expected Output:**

```text
Ran 5 tests

OK
```

### Step 6 – Compare Manual Coding and AI-Assisted Coding

**Comparison Table:**

| Criteria | Manual Coding | AI-Assisted Coding |
|---|---|---|
| Code Generation | Written manually | Generated using AI tools |
| Development Time | More time required | Faster code generation |
| Debugging | Manual error identification | AI suggests possible errors |
| Optimization | Requires developer knowledge | AI suggests improvements |
| Complexity Analysis | Calculated manually | AI explains complexity |
| Unit Testing | Written manually | AI generates test cases |
| Accuracy | Depends on developer | Depends on prompt and verification |

### Step 7 – Code Quality Analysis

| Evaluation Criteria | Python | C | Java |
|---|---|---|---|
| Readability | High | Medium | High |
| Code Simplicity | High | Medium | Medium |
| Input Handling | Exception handling | Requires additional checks | Exception handling |
| Reusability | High | Moderate | High |
| Ease of Testing | High | Moderate | High |

**Analysis:**

1. Python provides simple syntax and requires fewer lines of code.
2. C provides efficient execution but requires additional input validation.
3. Java provides structured programming and exception-handling support.
4. Multiple AI tools help generate code in different programming languages.
5. AI-assisted debugging reduces manual effort but generated code must be tested before implementation.

## Conclusion

In this experiment, AI-assisted programming and debugging were performed using ChatGPT, Google Gemini, and Claude AI. Python, C, and Java programs were generated for an API status code validation application.

The generated programs were analysed for bugs, optimized for better input handling, and evaluated using time and space complexity. Unit test cases were also generated to verify the correctness of the program. Finally, manual coding and AI-assisted coding were compared based on code quality, development time, debugging, and testing.

The experiment demonstrates that multiple AI tools can support software development by improving productivity, simplifying debugging, and assisting in code optimization and testing.

## Result

Thus, AI-assisted programming and debugging were successfully performed using multiple AI tools. Programs were generated in Python, C, and Java, and the code was analysed, optimized, and tested successfully.
