# Calculator-in-C-language-
This calculator can add, substrate, multiply and divide 
#include <stdio.h>

int main() {
    float num1, num2, result=0;
    char ch;
    printf("Enter choice\n");
    printf("+ Addition\n");
    printf("- Substraction\n");
    printf("* Multiplication\n");
    printf("/ Division\n");
    scanf("%c",&ch);
    printf("Enter integers");
    scanf("%f %f",&num1, &num2);
    switch(ch)
        {
            case '+':
            result=num1+num2;
            printf("Addition of %f and %f is %f ",num1,num2,result);
            break;
            case '-':
            result=num1-num2;
            printf("Substraction of %f and %f is %f",num1,num2,result);
            break;
            case '*':
            result=num1*num2;
            printf("Multiplication of %f and %f is %f",num1,num2,result);
            break;
            case '/':
            result=num1/num2;
            printf("Division of %f and %f is %f",num1,num2,result);
            break;
        
            default:
            printf("choice not found"); 
        }
    return 0;
    
}
