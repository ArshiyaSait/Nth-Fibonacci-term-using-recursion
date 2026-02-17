# Nth-Fibonacci-term-using-recursion
def Fib(n):
    if n < 0:
        print("The input is incorrect.")
    elif n == 1:
        return 0
    elif n == 2:
        return 1
    else:
        return Fib(n-1) + Fib(n-2)
n = 7
print("The", n, "th term in the Fibonacci series is:", Fib(n))

OUTPUT:
The 7 th term in the Fibonacci series is: 8
