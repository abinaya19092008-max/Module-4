# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
import io

story = """The sun rises in the east
A beautiful day
Today is Friday
Hello world
"""

f = io.StringIO(story)

count = 0
for line in f:
    if not line.startswith("T"):
        count += 1
print(count)


## Output
<img width="932" height="455" alt="image" src="https://github.com/user-attachments/assets/2d851fc2-cc46-445e-a76f-2eeca31ad49e" />

## Result
The program executed successfully and produced the required output.
