The original idea of `meshed` is to offer tools to combine python objects to create new ones. Of course, pipelines (function composition) and DAGs (generalization thereof) are examples of this, and `meshed` offers not much more than this at the time of writing this. It's intention though, is to offer much more: Including making classes (such as [bind_func_object_attrs in i2](https://github.com/i2mint/i2/blob/c3e258505dfe470d09766cb2527d6378f1e96f85/i2/wrapper.py#L1468)), caching, etc.

An underlying problem to enable the destiny of `meshed` is "path finding" or more precisely "computational path resolution". 
The problem is related to `DAG` slicing. Given a `dag` and a tuple of input and output identifiers, `dag[inputs:outputs]` is a dag that gets us from the desired `inputs` to the desired `outputs` -- more precisely, it's a callable that let's us compute `outputs` from the given `inputs`. 

This is a special case of computational path resolution but for a DAG. We want the same but for any collection of objects (along with connectivity information). One instance of this would be if all these objects are DAGs themselves, sharing some identifiers...


<img width="1156" alt="image" src="https://user-images.githubusercontent.com/1906276/167908883-dc72ac32-bd5d-4fe1-900b-64318f208d58.png">

For this particular instance, one might think of providing an interface such as `get_result(src, src_type)` or `get_result(src)` where `src` would act as `wf`, `filepath` or `mic_id` and `get_result` would do what is necessary to get the result. 
This interface is a good one, but that's not the question here: The question is what the architecture of `get_result` itself is. How can we cleanly "create" it from the pieces we have (i.e. the function that gets results from `wf`, the one from `filepath` to `wf`, and the one from `mic_id` to `wf`). 

Verify architecture ideas against the following considerations:
* Is it open-closed? How do you extend `get_result` to handle a different source, or enable the user to extend?
* We have a simple pipeline here, but how do we do the same when we if we had several kinds of inputs and targeted outputs and options to link both sides?
* What if a different kind of interface of `get_result` is warranted. For example, a `Model` class that might have three methods: `wf_to_result`, `filepath_to_result` and `mic_id_to_result`? Can we reuse the same combinator tools we used for the `get_result(src, src_type)` function?

# Proposal

In a nutshell, we want a `mk_func` so that, given a collection of `objs` (that somehow contains information on how these can be combined to create computational paths) and a specification of what the inputs and outputs should be, 

```python
f = mk_func(objs, inputs, outputs)
```

is a function that uses objs internally to computationally connect the said inputs and outputs. 

These input and output specifications can be expressed as identifiers, or types, or whatever.

An instance of this is where the `objs` are all DAGs that share some identifiers. We use these identifiers to identifier what combination of these DAGs (or possibly sub-dag of these) we need to connect the desired inputs to the outputs.


# Appendix: DAGs used above

```python
from meshed import code_to_dag
@code_to_dag
def model_pipe():
    result = model(wf)
    
@code_to_dag
def filepath_to_wf():
    wf = get_wf_from_filepath(filepath)
    
@code_to_dag
def mic_to_wf():
    wf = get_wf_from_mic(mic_id)
```

```python
from meshed.util import incremental_suffixes as suff

(
    filepath_to_wf.copy(next(suff)) + 
    mic_to_wf.copy(next(suff)) + 
    model_pipe.copy(next(suff))
).dot_digraph()
```
<img width="436" alt="image" src="https://user-images.githubusercontent.com/1906276/167909141-14059668-3ae3-450b-989e-55558ece82bb.png">


```python
(model_pipe + from_filepath).dot_digraph()
```

<img width="184" alt="image" src="https://user-images.githubusercontent.com/1906276/167909166-53bb8147-31f3-47ab-a2e0-aaffbbae156e.png">


```python
(model_pipe + from_mic).dot_digraph()
```

<img width="165" alt="image" src="https://user-images.githubusercontent.com/1906276/167909184-e67287e6-02b5-4187-b46c-9c8469ccefcc.png">
