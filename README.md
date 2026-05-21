/* ============================================================

   Mini Project: Large Integer Multiplication
   Algorithm   : Karatsuba Algorithm
   Author      : Girija Lakshmi HK
   USN         : R24EQ032

   Description:
   This program multiplies two large integers
   efficiently using Karatsuba Divide and
   Conquer algorithm.

============================================================ */

#include <stdio.h>
#include <math.h>

// Function for finding maximum value
int max(int a, int b)
{
    return (a > b) ? a : b;
}

// Function to count digits
int countDigits(long long n)
{
    int count = 0;

    while (n != 0)
    {
        count++;
        n = n / 10;
    }

    return count;
}

// Karatsuba multiplication function
long long karatsuba(long long x, long long y)
{
    // Base case
    if (x < 10 || y < 10)
    {
        return x * y;
    }

    // Find maximum number of digits
    int n = max(countDigits(x), countDigits(y));

    // Divide into halves
    int half = n / 2;

    // Calculate power of 10
    long long power = (long long)pow(10, half);

    // Split x
    long long a = x / power;
    long long b = x % power;

    // Split y
    long long c = y / power;
    long long d = y % power;

    // Recursive calculations
    long long ac = karatsuba(a, c);

    long long bd = karatsuba(b, d);

    long long ad_bc =
        karatsuba(a + b, c + d)
        - ac
        - bd;

    // Final result
    long long result =
        (ac * pow(10, 2 * half))
        + (ad_bc * power)
        + bd;

    return result;
}

int main()
{
    long long x, y;

    printf("Enter first large integer: ");
    scanf("%lld", &x);

    printf("Enter second large integer: ");
    scanf("%lld", &y);

    long long product = karatsuba(x, y);

    printf("\nProduct = %lld", product);

    return 0;
}
