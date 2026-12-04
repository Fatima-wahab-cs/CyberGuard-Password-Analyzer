print("=" * 40)
print("       WELCOME TO CYBERGUARD")
print("     PASSWORD SECURITY ANALYZER")
print("=" * 40)

# Function 1: Check password length
def check_length(password):
    return len(password)

# Function 2: Check uppercase letters
def check_uppercase(password):
    return any(char.isupper() for char in password)

# Function 3: Check lowercase letters
def check_lowercase(password):
    return any(char.islower() for char in password)

# Function 4: Check numbers
def check_number(password):
    return any(char.isdigit() for char in password)

# Function 5: Check special characters
def check_special(password):
    return any(not char.isalnum() for char in password)


# Get a fictional sample password
password = input("Enter a sample password (not your real password): ")

# Call all five functions
length = check_length(password)
has_uppercase = check_uppercase(password)
has_lowercase = check_lowercase(password)
has_number = check_number(password)
has_special = check_special(password)

# Display results
print("\n" + "=" * 40)
print("          PASSWORD REPORT")
print("=" * 40)
print("Number of characters:", length)
print("Contains uppercase:", has_uppercase)
print("Contains lowercase:", has_lowercase)
print("Contains numbers:", has_number)
print("Contains special characters:", has_special)
# Check password length
if length >= 8:
    print("Length feedback: Acceptable")
else:
    print("Length feedback: Too short")


# Check character variety
if has_uppercase and has_lowercase and has_number and has_special:  
    print("Character variety: Good")
else:
    print("Character variety: Needs improvement")


# Overall assessment
if length >= 8 and has_uppercase and has_lowercase and has_number and has_special:
    print("Password assessment: Meets basic checks")
else:
    print("Password assessment: Some checks are missing")
print("=" * 40) 

