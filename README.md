#question 1
numbers = [10, 20, 30, 40, 50]
# Check membership
print("List:", numbers)
print(30 in numbers)      # True
print(100 in numbers)     # False
print(20 not in numbers)  # False
print(70 not in numbers)  # True

#question 2
fruits = ['apple', 'banana', 'mango', 'orange', 'grapes']
print("List:", fruits)
# Indexing
print("First element:", fruits[0])
print("Third element:", fruits[2])
# Negative Indexing
print("Last element:", fruits[-1])
print("Second last element:", fruits[-2])
# Slicing
print("Elements from index 1 to 3:", fruits[1:4])
print("First three elements:", fruits[:3])
print("Last two elements:", fruits[-2:])

#question 3
colors = ['red', 'blue', 'green']
print("Original list:", colors)
# Update
colors[1] = 'yellow'
print("After update:", colors)
# Append
colors.append('purple')
print("After append:", colors)
# Insert
colors.insert(1, 'black')
print("After insert:", colors)
# Delete using remove()
colors.remove('green')
print("After remove:", colors)
# Delete using pop()
colors.pop()
print("After pop:", colors)
# Delete using del
del colors[0]
print("After del:", colors)

#question 4
list1 = [1, 2, 3]
list2 = [4, 5, 6]
# Concatenation
print("Concatenation:", list1 + list2)
# Repetition
print("Repetition:", list1 * 3)
# Length
print("Length of list1:", len(list1))
# Maximum
print("Maximum element:", max(list2))
# Minimum
print("Minimum element:", min(list2))
