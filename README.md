# Number-system-conversion
#include <stdio.h>
#include <string.h>
#include <math.h>

// Decimal to Binary
void decimalToBinary(int num) {
    int binary[32], i = 0;
    while (num > 0) {
        binary[i++] = num % 2;
        num /= 2;
    }
    printf("Binary: ");
    for (int j = i - 1; j >= 0; j--)
        printf("%d", binary[j]);
    printf("\n");
}

// Decimal to Octal
void decimalToOctal(int num) {
    printf("Octal: %o\n", num);
}

// Decimal to Hexadecimal
void decimalToHex(int num) {
    printf("Hexadecimal: %X\n", num);
}

// Binary to Decimal
int binaryToDecimal(char binary[]) {
    int len = strlen(binary);
    int decimal = 0;

    for (int i = 0; i < len; i++) {
        if (binary[len - i - 1] == '1')
            decimal += pow(2, i);
    }
    return decimal;
}

// Octal to Decimal
int octalToDecimal(int octal) {
    int decimal = 0, i = 0;
    while (octal != 0) {
        decimal += (octal % 10) * pow(8, i);
        octal /= 10;
        i++;
    }
    return decimal;
}

// Hexadecimal to Decimal
int hexToDecimal(char hex[]) {
    int len = strlen(hex);
    int base = 1, decimal = 0;

    for (int i = len - 1; i >= 0; i--) {
        if (hex[i] >= '0' && hex[i] <= '9')
            decimal += (hex[i] - '0') * base;
        else if (hex[i] >= 'A' && hex[i] <= 'F')
            decimal += (hex[i] - 'A' + 10) * base;
        else if (hex[i] >= 'a' && hex[i] <= 'f')
            decimal += (hex[i] - 'a' + 10) * base;
        base *= 16;
    }
    return decimal;
}

int main() {
    int choice, num, octal;
    char binary[32], hex[32];

    while (1) {
        printf("\n===== Number System Converter =====\n");
        printf("1. Decimal to Binary/Octal/Hex\n");
        printf("2. Binary to Decimal\n");
        printf("3. Octal to Decimal\n");
        printf("4. Hexadecimal to Decimal\n");
        printf("5. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1:
                printf("Enter decimal number: ");
                scanf("%d", &num);
                decimalToBinary(num);
                decimalToOctal(num);
                decimalToHex(num);
                break;

            case 2:
                printf("Enter binary number: ");
                scanf("%s", binary);
                printf("Decimal: %d\n", binaryToDecimal(binary));
                break;

            case 3:
                printf("Enter octal number: ");
                scanf("%d", &octal);
                printf("Decimal: %d\n", octalToDecimal(octal));
                break;

            case 4:
                printf("Enter hexadecimal number: ");
                scanf("%s", hex);
                printf("Decimal: %d\n", hexToDecimal(hex));
                break;

            case 5:
                printf("Exiting...\n");
                return 0;

            default:
                printf("Invalid choice!\n");
        }
    }
}
