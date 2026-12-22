# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm
1.Start the program

2.Read the number of rows from the user

3.Use a for loop to iterate through each row (from 1 to the given number of rows)

4.For each row:
     
    Print spaces to center-align the pyramid.

    Print numbers increasing from 1 up to the current row number.

5.Move to the next line after each row is printed.

6.End the program.


## 🧪 Program
    rows = int(input())
    for i in range(1, rows + 1):
        for j in range(1, i + 1):
            print(j, end=' ')
        print('')

## Sample Output
<img width="1100" height="831" alt="438309213-1d9e3888-f0a6-4fb6-b183-f0685058c3a0" src="https://github.com/user-attachments/assets/96923cae-4d56-426b-92e1-8a4894eabdc5" />



## Result
This Program to print pyramid pattern of numbers & Get the input for the number of rows is successfully executed.


