#include <stdio.h>
int main(void) {
 char name[50], branch[30];
 int roll;
 printf("Enter student name: ");
 scanf(" %49[^\n]", name);
 printf("Enter roll number: ");
 scanf("%d", &roll);
 printf("Enter branch: ");
 scanf(" %29[^\n]", branch);
 printf("\nStudent Details\n");
 printf("Name: %s\nRoll Number: %d\nBranch: %s\n", name, roll, branch);
 return 0;
}
