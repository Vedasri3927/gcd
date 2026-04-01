#include <stdio.h> 
int gcd(int a, int b) {
    if (b == 0) return a;
    return gcd(b, a % b);
    }
    int main() {
    int x, y;
    printf("25331A05D6\n");
    printf("Enter two numbers:\n");
    scanf("%d %d", &x, &y);
    printf("GCD is %d\n", gcd(x, y));
    return 0;
    }
