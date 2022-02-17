# Getitem method
## Simple dag example
Let's consider a simple dag:

<img width="40%" alt="subdag" src="https://user-images.githubusercontent.com/17656072/154514231-47feefcf-3b98-4e38-bad2-c902b8f04a4e.png">

## Expected behavior
### subdag with all coparents present
In the dag above, _prediction_ is a **coparent** of _truth_, because they share the same child _confusion_count_

```python
subdag = sdag[['threshold', 'predict_proba'],:]
subdag.dot_digraph()
```

This code gives the expected result:

<img width="20%" alt="subdag1" src="https://user-images.githubusercontent.com/17656072/154515581-6ae416b0-6dd6-4b26-ad9d-a610008ff228.png">

