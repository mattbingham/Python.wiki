Classes are a way to keep your code tidy and add methods within that can be called from outside the class.
The best practice is to use CamelCase when naming classes.


Methods within a class can be called from outside the class only when using the self parameter and also needs to be initalised.

Using self
````python
Class Peppa():
    def __init__(self):
        print("Pig")

Peppa() # Prints "Pig"
````

Adding arguments to methods inside a class allow you to pass parameters into it:
````python
Class Peppa():
    def __init(self, text):
        print(text, "is a Pig.")

Peppa("Matt") # Outputs "Matt is a Pig."
````