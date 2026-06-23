# fibonacci-sequence
a short research paper on the fibonacci sequence

The fibonacci sequence is the most popular and standalone pattern in the history of modern mathematics. It is named after Italian mathematician, “Lionardo of Pisa” also known as Fibonacci. This sequence is built on a very simple additive rule: each number is in the sequence is the exact sum of the two numbers that preceded it. 

When expressed as an algebraic expression, this rule is written clearly as:
F(n)=F(n-1)+F(n-2), given that F(0)=0 and F(1)=1. When you begin to calculate the sequence step by step, the values unfold towards infinity as follows: 0, 1 ,1 ,2 ,3 , 5, 8, 13, 21, 34, 55, 89, 144, 233, and so on. 


One of the main reasons for the universal popularity of this sequence is the fact that it repeatedly occurs in nature through the physical and biological structures in our world. Fibonacci sequence can be observed in nature through the tight arrangement of sunflowers. This arrangement helps plants to maximize their physical space and capture sunlight with efficiency. Furthermore, marine creatures like the nautilus also observe these patterns and sequences in their outer shell. Astronomers gave cosmic geometries spinning with the spiral arms of galaxies.

To analyze this sequence and how it translates into computer language, I wrote a python function designed to automatically generate these numbers up to a specific number.
def fibonacci(limit):
a, b = 0, 1
while a &lt; limit:
print(a, end=’ ‘)
a, b = b, a + b
fibonacci(100)

When the interpreter executes this specific instruction, it evaluates the entire right hand side (RHS) of the equation first (the current value of a and value of a+b) and it stores those values in the system memory. After evaluation, it updates both values on the left side in an instant. This behaviour prevents the original value from changing before b has a chance to use it in the addition, making the code exceptionally fast and highly readable.

In conclusion, this project demonstrates clearly how a straightforward arithmetic rule can bridge the gap between biological structures and modern computer science. Translating this into a practical python script shows the power of parallel variable manipulation. In future, this research could involve the precise the operational execution speeds and memory allocation differences between this iterative loop design and a traditional programming model
