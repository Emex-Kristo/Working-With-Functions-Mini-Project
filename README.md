# Working-With-Functions-Mini-Project

Shell Scripting for AWS Automation: A Mini-Project Guide
Introduction
This document provides a comprehensive summary of the shell scripting mini-project. The project's goal is to develop a robust and maintainable shell script for automating the setup of AWS resources (like EC2 instances and S3 buckets) for a client. The key takeaway is the transition from a simple, linear script to a modular, well-organized one using functions. This approach enhances code readability, reusability, and maintainability, which are crucial for real-world DevOps tasks.

This guide covers the fundamentals of the Nano text editor, the core concepts of Bash functions, and practical steps for checking prerequisites, such as AWS CLI installation and AWS Profile configuration.

Part 1: Linux Text Editors - Getting Started with Nano
Before diving into script creation, it's essential to be comfortable with a command-line text editor. The Nano editor is highlighted as an excellent, user-friendly choice for beginners and experienced users alike.

Why Nano?
User-Friendly: Nano is designed to be intuitive. Its simple interface is perfect for quick edits, writing scripts, and making configuration changes directly from the terminal.

Accessible: The editor displays a list of common keyboard shortcuts at the bottom of the screen, making it easier to learn and use than more complex editors like Vim or Emacs.

Lightweight: It's a fast and minimal editor, ideal for servers and remote environments.

Key Nano Shortcuts
The following shortcuts are essential for working in the Nano editor:

Action	Shortcut	Description
Open a File	nano <filename>	Opens or creates a file in the Nano editor.
Save Changes	Ctrl + O	Writes the current text to the file. You'll be prompted to confirm the filename.
Exit Nano	Ctrl + X	Closes the editor. If you have unsaved changes, Nano will ask if you want to save them.
Quit Without Saving	Esc then :q!	Exits Nano immediately without saving any changes.
https://www.example.com/placeholder-nano-interface.png
Figure 1: The Nano text editor interface, showing a simple command to create a new file.

Part 2: Core Concepts - Building a Modular Shell Script
The core of this mini-project is understanding and applying best practices in shell scripting, specifically by using functions.

1. The Power of Functions
Functions are a fundamental programming concept used to organize code into reusable blocks. Instead of writing a long, linear script, functions allow you to "encapsulate" specific logic, making the script cleaner and easier to debug.

Benefits of Using Functions:

Modularity: Break down complex tasks into smaller, manageable parts.

Reusability: Once defined, a function can be called multiple times throughout the script.

Readability: Functions with descriptive names (e.g., check_aws_cli) make the script self-documenting.

Maintainability: If you need to change how something works, you only need to update the function definition.

Creating a Function
The syntax for defining a function in Bash is:

bash
function_name() {
    # Function body
    # All commands and logic go here
}
function_name: A descriptive name for the function.

(): Parentheses used to define the function.

{ }: Curly braces that enclose the function's body.

Calling a Function
A function is executed (or "called") by simply using its name as a command. It will only run when invoked.

bash
# Define the function
greet_user() {
    echo "Hello, there!"
}

# Call the function
greet_user
2. Refactoring for Success: Before and After
Let's examine the process of refactoring a linear script into a modular one using functions.

Before: A Linear Script
The original script checks the number of arguments passed to it.

bash
#!/bin/bash

# Checking the number of arguments
if [ "$#" -ne 0 ]; then
    echo "Usage: $0 <environment>"
    exit 1
fi

# Accessing the first argument
ENVIRONMENT=$1

# Acting based on the argument value
if [ "$ENVIRONMENT" == "local" ]; then
    echo "Running script for Local Environment..."
elif [ "$ENVIRONMENT" == "testing" ]; then
    echo "Running script for Testing Environment..."
elif [ "$ENVIRONMENT" == "production" ]; then
    echo "Running script for Production Environment..."
else
    echo "Invalid environment specified. Please use 'local', 'testing', or 'production'."
fi
After: A Modular Script with Functions
Here's the refactored script where each major task is moved into a dedicated function.

bash
#!/bin/bash

# --- Step 1: Environment Variables ---
# This should be at the top for easy access
ENVIRONMENT=$1

# --- Step 2: Define All Functions ---

# Function 1: Check script arguments
check_num_of_args() {
    if [ "$#" -ne 0 ]; then
        echo "Usage: $0 <environment>"
        exit 1
    fi
}

# Function 2: Check if AWS CLI is installed
check_aws_cli() {
    if ! command -v aws &> /dev/null; then
        echo "AWS CLI is not installed. Please install it before proceeding."
        return 1
    fi
}

# Function 3: Check if AWS Profile Environment Variable is set
check_aws_profile() {
    if [ -z "$AWS_PROFILE" ]; then
        echo "AWS profile environment variable is not set."
        return 1
    fi
}

# Function 4: Activate the environment
activate_infra_environment() {
    if [ "$ENVIRONMENT" == "local" ]; then
        echo "Running script for Local Environment..."
    elif [ "$ENVIRONMENT" == "testing" ]; then
        echo "Running script for Testing Environment..."
    elif [ "$ENVIRONMENT" == "production" ]; then
        echo "Running script for Production Environment..."
    else
        echo "Invalid environment specified. Please use 'local', 'testing', or 'production'."
        exit 2
    fi
}

# --- Step 3: Call All Functions at the End ---
# This is a common best practice for a clean, understandable script flow.
check_num_of_args "$@"
check_aws_cli
check_aws_profile
activate_infra_environment
Key Improvements:

Clear Flow: The script follows a logical pattern: set variables, define functions, and then execute them.

Self-Documenting: It's easy to see what the script does just by looking at the function names.

Reusable: The check_aws_cli function can be easily copied and used in other scripts.

Part 3: AWS Automation Prerequisites
The automation script requires a few checks to ensure the environment is correctly configured to interact with AWS.

1. Checking for AWS CLI
The script must verify that the AWS Command Line Interface (CLI) is installed before attempting any AWS operations.

Logic:

The command -v aws command checks if the aws executable exists in the system's PATH.

Using ! negates the condition. The if statement runs if the aws command is not found.

&> /dev/null redirects all output (both standard and error) to /dev/null, keeping the script's output clean.

bash
check_aws_cli() {
    if ! command -v aws &> /dev/null; then
        echo "AWS CLI is not installed. Please install it before proceeding."
        return 1
    fi
}
2. Understanding AWS Credentials and Profiles
To authenticate and interact with AWS, the script needs valid credentials. AWS supports multiple ways to do this, but the most common for this project are environment variables, configuration files, and named profiles.

The ~/.aws/credentials File: This file stores your AWS Access Key IDs and Secret Access Keys. It can contain multiple named profiles.

The ~/.aws/config File: This file stores configuration settings like the default AWS region and output format.

The AWS_PROFILE Environment Variable
The script uses the AWS_PROFILE environment variable to determine which named profile from the credentials and config files to use. This is a flexible way to switch between environments (e.g., testing, production) without changing the script.

What it does: It tells the AWS CLI to use the credentials and settings from a specific profile.

How to use it: export AWS_PROFILE=testing

Function to Check AWS_PROFILE:

The -z flag checks if the string has a length of zero (i.e., it's empty or not set).

bash
check_aws_profile() {
    if [ -z "$AWS_PROFILE" ]; then
        echo "AWS profile environment variable is not set."
        return 1
    fi
}
Profile Configuration Example
bash
# ~/.aws/credentials
[default]
aws_access_key_id = YOUR_DEFAULT_ACCESS_KEY
aws_secret_access_key = YOUR_DEFAULT_SECRET_KEY

[testing]
aws_access_key_id = YOUR_TESTING_ACCESS_KEY
aws_secret_access_key = YOUR_TESTING_SECRET_KEY

[production]
aws_access_key_id = YOUR_PRODUCTION_ACCESS_KEY
aws_secret_access_key = YOUR_PRODUCTION_SECRET_KEY
bash
# ~/.aws/config
[default]
region = us-east-1
output = json

[profile testing]
region = us-west-2
output = json

[profile production]
region = us-west-2
output = json
Summary: The Complete Shell Script
Here is the fully assembled script that incorporates all the learned concepts:

bash
#!/bin/bash

# --- Environment variables ---
ENVIRONMENT=$1

# --- Functions ---

# Function to check script arguments
check_num_of_args() {
    if [ "$#" -ne 0 ]; then
        echo "Usage: $0 <environment>"
        exit 1
    fi
}

# Function to check if AWS CLI is installed
check_aws_cli() {
    if ! command -v aws &> /dev/null; then
        echo "AWS CLI is not installed. Please install it before proceeding."
        return 1
    fi
}

# Function to check if AWS profile environment variable is set
check_aws_profile() {
    if [ -z "$AWS_PROFILE" ]; then
        echo "AWS profile environment variable is not set."
        return 1
    fi
}

# Function to activate the specified infrastructure environment
activate_infra_environment() {
    if [ "$ENVIRONMENT" == "local" ]; then
        echo "Running script for Local Environment..."
    elif [ "$ENVIRONMENT" == "testing" ]; then
        echo "Running script for Testing Environment..."
    elif [ "$ENVIRONMENT" == "production" ]; then
        echo "Running script for Production Environment..."
    else
        echo "Invalid environment specified. Please use 'local', 'testing', or 'production'."
        exit 2
    fi
}

# --- Execute the Script ---
check_num_of_args "$@"
check_aws_cli
check_aws_profile
activate_infra_environment
