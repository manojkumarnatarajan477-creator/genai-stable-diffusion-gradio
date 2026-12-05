## Prototype Development for Image Generation Using the Stable Diffusion Model and Gradio Framework
### NAME: MANOJ KUMAR N
### REGISTER NUMBER: 212225230168
### AIM:
To design and deploy a prototype application for image generation utilizing the Stable Diffusion model, integrated with the Gradio UI framework for interactive user engagement and evaluation.

### PROBLEM STATEMENT:

To develop an AI-based image generation application using Stable Diffusion and Hugging Face API that generates images from user-provided text prompts through a Gradio interface.
### Design Steps
#### Step 1: 
Import the required Python libraries such as PIL, Gradio, Requests, and Base64, and load the Hugging Face API key from the environment file.

#### Step 2: 
Create a helper function to send text prompts to the Stable Diffusion API and receive the generated image response.

#### Step 3: 
Convert the API response into a PIL image, create a Gradio interface with a text input and image output, and launch the application using a public sharing link.




### PROGRAM:
```py
import os
import io
import IPython.display
from PIL import Image
import base64 
from dotenv import load_dotenv, find_dotenv
_ = load_dotenv(find_dotenv()) # read local .env file
hf_api_key = os.environ['HF_API_KEY']

# Helper function
import requests, json

#Text-to-image endpoint
def get_completion(inputs, parameters=None, ENDPOINT_URL=os.environ['HF_API_TTI_BASE']):
    headers = {
      "Authorization": f"Bearer {hf_api_key}",
      "Content-Type": "application/json"
    }   
    data = { "inputs": inputs }
    if parameters is not None:
        data.update({"parameters": parameters})
    response = requests.request("POST",
                                ENDPOINT_URL,
                                headers=headers,
                                data=json.dumps(data))
    return json.loads(response.content.decode("utf-8"))

import gradio as gr 

#A helper function to convert the PIL image to base64
#so you can send it to the API
def base64_to_pil(img_base64):
    base64_decoded = base64.b64decode(img_base64)
    byte_stream = io.BytesIO(base64_decoded)
    pil_image = Image.open(byte_stream)
    return pil_image

def generate(prompt):
    output = get_completion(prompt)
    result_image = base64_to_pil(output)
    return result_image

gr.close_all()
demo = gr.Interface(fn=generate,
                    inputs=[gr.Textbox(label="Your prompt")],
                    outputs=[gr.Image(label="Result")],
                    title="Image Generation with Stable Diffusion",
                    description="Generate any image with Stable Diffusion",
                    allow_flagging="never",
                    examples=["the spirit of a tamagotchi wandering in the city of Vienna","a mecha robot in a favela"])

demo.launch(share=True, server_port=int(os.environ['PORT1']))

demo.close()
```

### OUTPUT:
<img width="1227" height="717" alt="image" src="https://github.com/user-attachments/assets/1d913dd1-6765-4fce-a3ba-9408d42a5b52" />


### RESULT:

The AI image generation application was successfully developed using Stable Diffusion and Gradio to generate images from text prompts.
