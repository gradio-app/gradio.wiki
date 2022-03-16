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

1. When a user uploads an image and clicks submit, the image is **serialized** into a `base64` format so that it can be sent to `/api/predict` on the server where the gradio application is running
1. Based on the `type` of the input component, `gradio` automatically applies certain **preprocessing** steps to convert the input image into the format that the user's prediction `fn` expects. In this case, the base64 image is converted to the `PIL` image format.
1. Then the image is run through the `fn` and in this case, a dictionary of labels is returned
1. The labels are **postprocessed** into the appropriate format based on the parameters of the `Label` component the user specifies. In this case, the postprocessing identifies the 3 label with the highest confidence
1. Then this output is **serialized** to send to the front end and displayed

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
