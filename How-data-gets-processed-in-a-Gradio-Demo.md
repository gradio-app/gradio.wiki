## How does data get processed when a user uses a Gradio demo?

### 1. Standard data flow (when a user provides a prediction `fn`, `inputs`, and `outputs` to construct an `Interface`)
 
Let's take this [image classification Space (abidlabs/pytorch-image-classifier)](https://hf.space/gradioiframe/abidlabs/vision-transformer/+)  as an example:

```python
import requests
from torchvision import transforms
import torch
import gradio as gr

model = torch.hub.load('pytorch/vision:v0.6.0', 'resnet18', pretrained=True).eval()

# Download human-readable labels for ImageNet.
response = requests.get("https://git.io/JJkYN")
labels = response.text.split("\n")

def predict(inp):
  inp = transforms.ToTensor()(inp).unsqueeze(0)
  with torch.no_grad():
    prediction = torch.nn.functional.softmax(model(inp)[0], dim=0)
    confidences = {labels[i]: float(prediction[i]) for i in range(1000)}    
  return confidences

gr.Interface(fn=predict, 
             inputs=gr.inputs.Image(type="pil"),
             outputs=gr.outputs.Label(num_top_classes=3)).launch()
```


![image](https://user-images.githubusercontent.com/1778297/158659207-04015a06-5cad-4ee1-bdbd-291054551540.png)

**The data flow is as follows:**

* a
* b 


### 2. "API mode" (when a user loads a model or Space using `Interface.load()`)

Let's take this [image classification Space (abidlabs/vision-transformer)](https://hf.space/gradioiframe/abidlabs/vision-transformer/+)  as an example:

```python
import gradio as gr
gr.Interface.load("huggingface/google/vit-base-patch16-224").launch()
```

![image](https://user-images.githubusercontent.com/1778297/158659294-c854acb2-76bd-4466-9b88-7ac93a0d1592.png)

**The data flow is as follows:**

* a
* b 
