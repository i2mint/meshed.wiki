# ML process overview

![image](https://user-images.githubusercontent.com/1906276/181640214-5f3ef25f-787e-46d4-8f31-223d93393e58.png)

```python
from meshed import code_to_dag

@code_to_dag
def brian():
    data = get_data(src)
    model = learn_model(data)
    result = run_model(model, data)
    
brian.dot_digraph()
```

# supervised signal ML breakdown

![image](https://user-images.githubusercontent.com/1906276/181640545-b369a9a6-aa1e-404c-af1d-135387838210.png)

![image](https://user-images.githubusercontent.com/1906276/181640579-a2307e0b-eb49-4ef7-8307-e90963a6d18c.png)

![image](https://user-images.githubusercontent.com/1906276/181640597-46eb2702-b6da-4623-a356-f7e30c8bec85.png)

![image](https://user-images.githubusercontent.com/1906276/181640615-aef9fe4f-d2ef-4f1f-abd1-3cc7e71a2691.png)

![image](https://user-images.githubusercontent.com/1906276/181640657-0c3e8497-4c80-47e0-b9a9-6b61e06936d8.png)



```python
from qo import dgdisp
from meshed import code_to_dag

############################################
data_info = """
data -> information
"""
dgdisp(data_info)

############################################
data_kinds = """
audio, annotations -> data"""
information_kinds ="""
information -> notifications, actions, visualizations, reports
sensor_values, plc, human_tags, meta_data -> annotations
"""
dgdisp(data_info + data_kinds + information_kinds)

############################################

data_types = """
stream, persisted -> audio, annotations"""
dgdisp(data_info + data_kinds + data_types)

############################################

data_prep = """
local_files, remote_files, data_base, live_sensors -> data"""
dgdisp(data_prep)

############################################

dgdisp("""
zip_file -> files_view -> filter_out_junk -> filter_in_relevant -> xls, wavs
xls -> annotations
wavs -> audio""")

############################################


```


# audio classification

![image](https://user-images.githubusercontent.com/1906276/181640915-92e34bf1-74f8-4d17-8914-4d6c9b0262bc.png)

```python
dgdisp("""
audio -> [chunker] -> chunks -> [featurizer] -> fvs
fvs -> [model] -> classification
classification -> visualization, notification, action
""")
```

# learn supervised audio model

![image](https://user-images.githubusercontent.com/1906276/181640970-7c884a97-cc20-4849-9e42-081df45b4d96.png)

```python
dgdisp("""
audio -> chunks -> [featurizer] -> fvs
annotations -> [tag_extractor] -> tags
fvs, tags -> [learner] -> [model]

percentage_centroids -> n_centroids -> [learner]
n_iterations -> [learner]
""")
```



# sensor to results

![image](https://user-images.githubusercontent.com/1906276/181639642-779f789d-b96d-49ca-8347-15cb49164b40.png)

```python
from meshed import code_to_dag

@code_to_dag
def use_case():
    data = acquire_data(sensor)
    annotations = annotate_data(data)
    model = build_model(data, annotations)
    results = run_model(model, sensor)
    
use_case.dot_digraph()
```


# gauging models -- from confusion to dollars

![image](https://user-images.githubusercontent.com/1906276/181640010-4cc74db1-d604-44f5-96b2-df4e1599e28e.png)

```python
from meshed import code_to_dag

@code_to_dag
def from_confusion_to_dollars():
    fp = times(fpr, n)
    fpcost = times(fp, fp_cost_p_unit)
    fn = times(fnr, n)
    fncost = times(fn, fn_cost_p_unit)
    total_cost = add(fncost, fpcost)
    

from_confusion_to_dollars.dot_digraph()
```


# Path finder

![image](https://user-images.githubusercontent.com/1906276/181629919-a882aac5-8398-4368-9dbe-cd1d90bffd8a.png)

See [Path finders wiki section](https://github.com/i2mint/meshed/wiki/Ideas#path-finders) for explanations. 


```python
from qo import dgdisp

dgdisp("""
folder_path -> folder_obj
zip_filepath -> zip_file_pointer
folder_obj, zip_file_pointer -> stream
local_mic, url -> live_stream
stream, live_stream -> wfs
folder_path -> wfs
wfs -> folder_path
""")
```

# Dev processes -- healthy and not

![image](https://user-images.githubusercontent.com/1906276/181639360-b5456ef8-8b92-48a1-a7e4-59df1e0eb68f.png)

![image](https://user-images.githubusercontent.com/1906276/181639404-146680a2-9cd1-4e9d-81d1-65f86006f440.png)


```python
from qo import dgdisp

dgdisp("""
data -> ml -> dev -> sales -> customer
customer -> sales -> dev -> ml -> data
customer -> data
""")

data -> [POC] -> data
ml -> [POC] -> ml
dev -> [POC] -> dev
sales -> [POC] -> sales
customer -> [POC] -> customer
[POC] -> [[Productization]] -> [Product]

```

## To illustrate file system and nested mappings

<img width="528" alt="image" src="https://github.com/i2mint/meshed/assets/1906276/2dc3d42a-8d40-4715-a008-1c0b1bd6cc37">

```python
import qo

qo.dgdisp("""
[a] -> b, c, [d]
d -> e, [f], [g]
g -> h, i   
e -> ee, eee
ee [label="e.name" shape="none"]
eee [label="e.date" shape="none"]
""")
```

# Terminology mindmap

![image](https://user-images.githubusercontent.com/1906276/134739932-6476eb4f-0755-4493-9c3b-597e6f461d09.png)

Find [source here](https://github.com/otosense/atypes/blob/f6d1369759df3a33d5e80e0028b6d9529ad3e3a1/misc/mindmap.puml#L129).


# wf_annots_iter

![image](https://user-images.githubusercontent.com/1906276/181638810-b3016444-388d-40d4-9363-8d9591da8a4c.png)


```
%%plantuml

@startuml
actor User

User -> Ctrl: get_wf_annots_iter
database Annots
database Waveform
Ctrl -> Annots: get_annots_iter
Annots -> Ctrl: annots

loop for each annot of annots
    Ctrl -> Waveform: get_slice(annot)
    Waveform -> Ctrl: wf_segment
end

Ctrl -> User: (annot, wf_segment)
@enduml
```

# Buffer sourcing

![image](https://user-images.githubusercontent.com/1906276/181638910-8292e963-35f3-4763-a7ec-fc3f89683e8c.png)

```
%%plantuml

@startuml

actor User

User -> Ctrl: get_iterator
    
Ctrl -> BufferCtrl: start
queue Buffer

group Sourcing Buffer [loop until exception]
    BufferCtrl -> Source: read
    Source -> BufferCtrl: item

    BufferCtrl -> Buffer: write item
    BufferCtrl -> Pacer: item
    Pacer -> Pacer: sleepf
end
    
group BufferReader iterator (independent loop)
    Ctrl -> BufferCtrl: read
    BufferCtrl -> Buffer: read
    Buffer -> BufferCtrl: item
    BufferCtrl -> Ctrl: item
end
    
@enduml
```

# signal acquisition wireframe

![image](https://user-images.githubusercontent.com/1906276/181639843-9b490a85-8dce-4ac2-9938-1e82bdf2c14a.png)

```
%%plantuml
@startsalt
{
    +
    {* Pipelines | Components | Data | Deploy }
    {/ View | Run | New | Import | Buy}
    {

        == Source
        { Sensor type: | ^Audio^ }
        { Sensor id: | ^Macbook Microphone^ }

        == Live services
        [Add New Service]
        {
            S
            Anomaly Detector
            Live Viz
            <back:gray>Store Signal</back>
            Notifications System
            Conditional snapshots
            .
        }
        
        == Store Signal
        [X] Store signal
        { Storage type: | ^Local files^ }
        { Url: | "/D/Dropbox/sensor_data/[sensor_id]/[timestamp]" }
        { Chunk size unit: | ^samples^ }
        { Chunk size: | "2646000" }
    }
}
@endsalt
```