#include <iostream>
#include <string>
using namespace std;

#define MAX_STUDENTS 10
#define MAX_SUBJECTS 5

struct Subject { 
string subjectName;
int credit;
float mark;
string grade;
};

struct Student {
string name;
int age;
float cpa;
Subject subjects[MAX_SUBJECTS];
int subjectCount;
};

string calculateGrade (float mark){
if (mark >= 90 && mark <= 100) return "A+";
else if (mark >=80) return "A";
else if (mark >=75) return "A-";
else if (mark >=70) return "B+";
else if (mark >=65) return "B";
else if (mark >=60) return "B-";
else if (mark >=55) return "C+";
else if (mark >=50) return "C";
else if (mark >=45) return "C-";
else if (mark >=40) return "D+";
else return "F";
}

void inputSubject (Subject &s){
cout << "Enter subject name= ";
cin.ignore();
getline(cin, s.subjectName);

cout << "Enter subject credit= ";
cin >> s.credit;

do {
cout << "Enter subject mark (0-100)= ";
cin >> s.mark;
if (s.mark <0 || s.mark >100)
cout << "Invalid mark ! Please re-enter between 0-100.\n";
} while (s.mark <0 || s.mark >100);

s.grade = calculateGrade(s.mark);
}

void inputStudent (Student &st){
cout << "\nEnter student name= ";
cin.ignore();
getline(cin, st.name);

cout << "Enter age= ";
cin >> st.age;

cout << "Enter CPA= ";
cin >> st.cpa;

cout << "Enter number of subjects (max " << MAX_SUBJECTS << ")= ";
cin >> st.subjectCount;

for (int i = 0; i < st.subjectCount; i++) {
cout << "\n---Subject " << i + 1 << "---\n";
inputSubject(st.subjects[i]);
}
}

void displayStudent (const Student &st){
cout << "\n**************************************\n";
cout << " Name= " << st.name << endl;
cout << " Age= " << st.age << endl;
cout << " CPA= " << st.cpa << endl;
cout << "Subjects= \n";

for (int i = 0; i < st.subjectCount; i++){
cout << " " << st.subjects[i].subjectName
<< " | credit= " << st.subjects[i].credit
<< " | Mark= " << st.subjects[i].mark
<< " | Grade= " << st.subjects[i].grade << endl;
}
}

int main (){
Student students[MAX_STUDENTS];
int studentCount;

cout << "Enter number of students (max " << MAX_STUDENTS << ")= ";
cin >> studentCount;

for (int i = 0; i < studentCount; i++){
cout << "\n___ Student " << i + 1 << " ___\n";
inputStudent(students[i]);
}

cout << "\n_____ STUDENT INFORMATION _____\n";
for (int i = 0; i < studentCount; i++){
displayStudent(students[i]);
}

return 0;
}
