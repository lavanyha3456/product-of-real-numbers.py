# product-of-real-numbers.py

i = 0
product = 1
count = int(input("Enter the number of real numbers: "))
for i in range(count):
    x = float(input("Enter a real number: "))
    product = product * x
print("The product of the numbers is: ", product)


output:
Enter the number of real numbers: 5
Enter a real number: 7
Enter a real number: 4
Enter a real number: 5
Enter a real number: 8
Enter a real number: 3
The product of the numbers is:  3360.0
