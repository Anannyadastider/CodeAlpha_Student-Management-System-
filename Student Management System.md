#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct Student {
    int roll;
    char name[50];
    float marks;
};

void addStudent();
void deleteStudent();
void updateStudent();
void searchStudent();
void displayStudent();

int main() {
    int choice;

    do {
        printf("\n===== STUDENT MANAGEMENT SYSTEM =====\n");
        printf("1. Add Student\n");
        printf("2. Delete Student\n");
        printf("3. Update Student\n");
        printf("4. Search Student\n");
        printf("5. Display Students\n");
        printf("6. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch(choice) {
            case 1:
                addStudent();
                break;
            case 2:
                deleteStudent();
                break;
            case 3:
                updateStudent();
                break;
            case 4:
                searchStudent();
                break;
            case 5:
                displayStudent();
                break;
            case 6:
                printf("Exiting program...\n");
                break;
            default:
                printf("Invalid choice!\n");
        }
    } while(choice != 6);

    return 0;
}

void addStudent() {
    struct Student s, temp;
    FILE *fp;

    fp = fopen("student.dat", "ab+");

    if(fp == NULL) {
        printf("File cannot be opened!\n");
        return;
    }

    printf("Enter Roll Number: ");
    scanf("%d", &s.roll);

    rewind(fp);
    while(fread(&temp, sizeof(temp), 1, fp) == 1) {
        if(temp.roll == s.roll) {
            printf("Roll number already exists!\n");
            fclose(fp);
            return;
        }
    }

    getchar();
    printf("Enter Name: ");
    fgets(s.name, sizeof(s.name), stdin);
    s.name[strcspn(s.name, "\n")] = '\0';

    printf("Enter Marks: ");
    scanf("%f", &s.marks);

    fwrite(&s, sizeof(s), 1, fp);

    fclose(fp);
    printf("Student added successfully!\n");
}

void deleteStudent() {
    struct Student s;
    int roll, found = 0;
    FILE *fp, *temp;

    fp = fopen("student.dat", "rb");
    temp = fopen("temp.dat", "wb");

    if(fp == NULL || temp == NULL) {
        printf("File not found!\n");
        if(fp != NULL) fclose(fp);
        if(temp != NULL) fclose(temp);
        return;
    }

    printf("Enter Roll Number to delete: ");
    scanf("%d", &roll);

    while(fread(&s, sizeof(s), 1, fp) == 1) {
        if(s.roll == roll) {
            found = 1;
        } else {
            fwrite(&s, sizeof(s), 1, temp);
        }
    }

    fclose(fp);
    fclose(temp);

    remove("student.dat");
    rename("temp.dat", "student.dat");

    if(found)
        printf("Student deleted successfully!\n");
    else
        printf("Student not found!\n");
}

void updateStudent() {
    struct Student s;
    int roll, found = 0;
    FILE *fp;

    fp = fopen("student.dat", "rb+");

    if(fp == NULL) {
        printf("File not found!\n");
        return;
    }

    printf("Enter Roll Number to update: ");
    scanf("%d", &roll);

    while(fread(&s, sizeof(s), 1, fp) == 1) {
        if(s.roll == roll) {
            getchar();
            printf("Enter New Name: ");
            fgets(s.name, sizeof(s.name), stdin);
            s.name[strcspn(s.name, "\n")] = '\0';

            printf("Enter New Marks: ");
            scanf("%f", &s.marks);

            fseek(fp, -sizeof(s), SEEK_CUR);
            fwrite(&s, sizeof(s), 1, fp);

            found = 1;
            break;
        }
    }

    fclose(fp);

    if(found)
        printf("Student updated successfully!\n");
    else
        printf("Student not found!\n");
}

void searchStudent() {
    struct Student s;
    int roll, found = 0;
    FILE *fp;

    fp = fopen("student.dat", "rb");

    if(fp == NULL) {
        printf("File not found!\n");
        return;
    }

    printf("Enter Roll Number to search: ");
    scanf("%d", &roll);

    while(fread(&s, sizeof(s), 1, fp) == 1) {
        if(s.roll == roll) {
            printf("\nRoll Number: %d\n", s.roll);
            printf("Name: %s\n", s.name);
            printf("Marks: %.2f\n", s.marks);
            found = 1;
            break;
        }
    }

    fclose(fp);

    if(!found)
        printf("Student not found!\n");
}

void displayStudent() {
    struct Student s;
    FILE *fp;

    fp = fopen("student.dat", "rb");

    if(fp == NULL) {
        printf("No records found!\n");
        return;
    }

    printf("\n--- Student Records ---\n");
    printf("%-10s %-25s %-10s\n", "Roll", "Name", "Marks");

    while(fread(&s, sizeof(s), 1, fp) == 1) {
        printf("%-10d %-25s %-10.2f\n",
               s.roll, s.name, s.marks);
    }

    fclose(fp);
}
