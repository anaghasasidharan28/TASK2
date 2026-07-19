import math

# 1. Area of a Circle
def area_circle(radius):
    return math.pi * radius * radius

# 2. Largest of Three Numbers
def largest(a, b, c):
    if a >= b and a >= c:
        return a
    elif b >= a and b >= c:
        return b
    else:
        return c

# 3. Length of a String Without len()
def string_length(s):
    count = 0
    for _ in s:
        count += 1
    return count

# 4. Prime Number Check
def is_prime(n):
    if n <= 1:
        return False

    for i in range(2, int(n**0.5) + 1):
        if n % i == 0:
            return False

    return True

# 5. Recursive Fibonacci
def fibonacci(n):
    if n == 0:
        return 0
    elif n == 1:
        return 1

    return fibonacci(n - 1) + fibonacci(n - 2)

# 6. Recursive String Reverse
def reverse_string(s):
    if s == "":
        return ""

    return reverse_string(s[1:]) + s[0]

# 7. Sum from 1 to n
def sum_to_n(n):
    total = 0

    for i in range(1, n + 1):
        total += i

    return total

# 8. Count Even Numbers in a List
def count_even(numbers):
    count = 0

    for num in numbers:
        if num % 2 == 0:
            count += 1

    return count

# 9. Print Prime Numbers Between 1 and 100
def primes_1_to_100():
    primes = []

    for num in range(2, 101):
        prime = True

        for i in range(2, int(num**0.5) + 1):
            if num % i == 0:
                prime = False
                break

        if prime:
            primes.append(num)

    return primes


# Sample Execution
if __name__ == "__main__":
    print("Area of Circle:", area_circle(5))
    print("Largest Number:", largest(10, 25, 15))
    print("String Length:", string_length("Hello"))
    print("Prime Check:", is_prime(17))
    print("6th Fibonacci:", fibonacci(6))
    print("Reverse String:", reverse_string("Python"))
    print("Sum 1 to 10:", sum_to_n(10))
    print("Even Count:", count_even([1, 2, 3, 4, 5, 6, 8, 10]))
    print("Primes 1 to 100:", primes_1_to_100())
