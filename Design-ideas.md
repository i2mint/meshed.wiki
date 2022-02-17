# Getitem method
## Simple dag example
Let's consider a simple dag:

<img width="40%" alt="subdag" src="https://user-images.githubusercontent.com/17656072/154514231-47feefcf-3b98-4e38-bad2-c902b8f04a4e.png">

## Expected behavior for subdags with only input names (no output names)
### subdag with all coparents present
In the dag above, _prediction_ is a **coparent** of _truth_, because they share the same child _confusion_count_

```python
subdag = sdag[['truth', 'prediction', 'confusion_value'],:]
subdag.dot_digraph()
```

This code gives the expected result:

<img width="20%" alt="subdag2" src="https://user-images.githubusercontent.com/17656072/154516173-9b6a7ec9-f2a1-4fd1-b7d8-5d317bc03683.png">

### subdag with missing coparents in the output
If in the above, _prediction_ is missing,  the subdag generated is the same (i.e the missing coparent should be added, at least by default)
This is already the case.

```python
subdag = sdag[['truth', 'confusion_value'],:]
subdag.dot_digraph()
```

### subdag with missing coparents in some descendant
For example we consider 
```python
subdag = sdag[['truth', 'prediction'],:]
subdag.dot_digraph()
```

That means that _confusion_value_ is now absent.

# Current error in the get item
```python
def f(a,b):
    return a+b

def g(b,c):
    return b*c

def h(f,g):
    return f-g

mydag = DAG([f,g,h])
```


<img width="20%" alt="subdag4" src="https://user-images.githubusercontent.com/17656072/154520429-9d1c5111-19f7-4d32-bae2-94767aee4c80.png">

```python
smydag = mydag[['a','b','c'],:]
smydag.dot_digraph()
```

This produces the wrong result:
<img width="20%" alt="subdag5" src="https://user-images.githubusercontent.com/17656072/154520912-f29f3e51-acf0-45bf-b2cc-c2fa1bd28d37.png">

Why is that?
Because of the following:
```python
ins | descendants(ins)
```

is not the same as:
```python
ins | descendants(ins) | descendants(ins | descendants(ins))

```

In our example: **ins=['a','b','c']**

