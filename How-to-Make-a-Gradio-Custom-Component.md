# Introduction

Gradio 4.0 will introduce **Custom Components** -- the ability for developers to create their own custom components and use them in Gradio apps. You can publish your components as Python packages so that other users can use them as well. Users will be able to use all of Gradio's existing functions, such as `gr.Blocks`, `gr.Interface`, API usage, themes, etc. with Custom Components.


# Prerequisites

Besides a working familiarity with the `gradio` library (including Gradio Blocks), you'll also need to know some basic Python and/or TypeScript (Svelte), depending on the kind of Custom Component you are trying to create. Custom Components are created by duplicating an existing component (i.e. using it as a template) and then making changes. So there are three types of changes you could make:

1. **Backend-only changes:** Change the way that the data is processed in the backend but keep the frontend the same (example: modify the `Video` component to pass in video data as a numpy array instead of a filepath) - in which case you only need to know Python
2. **Frontend-only changes:**: Change the way that the component looks or behaves in the frontend but keep the data processing the same (example: modify the `Model3D` component to show the axes as well as light sources) - in which case you mainly need to know Svelte)
3. **Both**: (Most commonly), make changes to the backend and the frontend (example: modify the `Gallery` component to be able to display videos alongside images) -- in which case you need to know Python and Svelte

Even if you are making changes to the frontend, you generally don't need to know too much Svelte, particularly if you are tweaking an existing component. 

Resources to learn Svelte:
* Svelte's official interactive tutorial is very nice and how most of the Gradio team learned Svelte: https://learn.svelte.dev/tutorial/your-first-component
* If you prefer videos: https://www.youtube.com/watch?v=LIfIRdRlD58&ab_channel=Academind

# Gradio Concepts

In this section, we discuss a few important concepts when it comes to components in Gradio

_Note_: you can skip this section if you are familiar with the internals of the Gradio library, such as each component's `preprocess` and `postprocess` methods.

**1. Interactive vs. Static**

Every component in Gradio comes in a `static` variant, and most come in an `interactive` version as well. The `static` version is used when a component is *displaying* a value, and the user can NOT change that value by interacting with the Gradio user interface. The `interactive` version is used when the user is able to change the value by interacting with the Gradio UI.

Let's see some examples:

```py
import gradio as gr

with gr.Blocks() as demo:
   gr.Textbox(value="Hello", interactive=True)
   gr.Textbox(value="Hello", interactive=False)

demo.launch()
```

Note that that this will produce two textboxes. The only difference: you'll be able to edit the value of the Gradio component on top, and you won't be able to edit the variant on the bottom (i.e. the textbox will be disabled). 

Perhaps a more interesting example is with the `Image` component:

```py
import gradio as gr

with gr.Blocks() as demo:
   gr.Image(interactive=True)
   gr.Image(interactive=False)

demo.launch()
```

The interactive version of the component is much more complex -- you can upload and edit images, draw sketches, etc. -- while the static version does not do any of that. 

Not every component has an interactive version (for example, the `gr.AnnotatedImage` only appears as a static version since there's no way to interactively change the value of the annotations or the image. What's important to know here: Gradio will use the interactive version (if available) of a component if that component is used as the input to any event; otherwise, the static version will be used (e.g. if the component is only used as an output or to display data). For example:

```py
import gradio as gr

with gr.Blocks() as demo:
   im1 = gr.Image()
   im2 = gr.Image()
   im1.change(lambda x:x, im1, im2)

demo.launch()
```

Gradio will render the top image as interactive and the bottom image as static. When you design custom components, you **must** accept the boolean `interactive` keyword in the constructor of your Python class, and in the frontend, you can create different versions of your component depending on whether this parameter is True or False.

**2. The `value` and how it is preprocessed/postprocessed**

The most important attribute of a component is its `value`. Every component has a `value` and it is this value that is typically set by the user in the frontend (if the component is interactive) or displayed to the user (if it is static). It is also this value that is sent to the backend function when a user triggers an event, or returned by the user's function e.g. at the end of a prediction. 

So this value is passed around quite a bit -- but sometimes the format of the value needs to change between the frontend and backend. Take a look at this example:

```py
import numpy as np
import gradio as gr

def sepia(input_img):
    sepia_filter = np.array([
        [0.393, 0.769, 0.189], 
        [0.349, 0.686, 0.168], 
        [0.272, 0.534, 0.131]
    ])
    sepia_img = input_img.dot(sepia_filter.T)
    sepia_img /= sepia_img.max()
    return sepia_img

demo = gr.Interface(sepia, gr.Image(shape=(200, 200)), "image")
demo.launch()
```

This will create a Gradio app which has an `Image` component as the input and the output. In the frontend, the `Image` component will actually **upload the file to the server and send the filepath** but this is **converted to a numpy array before it is sent to a user's function** (we chose numpy array by default because it is a common choice for machine learning engineers, though the `Image` component also supports other formats using the `type` parameter). Conversely, when the user returns a numpy array from their function, the numpy array is converted to a file so that it can be sent to the frontend and displayed by the Image component.

Where do these conversions happen? They happen in the `preprocess` and `postprocess` methods of your components. These are two important methods that you will need to write for your custom component. Taking a look at existing components' implementation will help you understand the way that these should be written.

**3. Example vs. Regular Component**

Gradio apps support providing example inputs -- and these are very useful in helping users get started using your Gradio app. In `gr.Interface`, you can provide examples using the `examples` keyword, and in Blocks, you can provide examples using the special `gr.Examples` component. At the bottom of this screenshot, we show an example image that corresponds to the input `Image` component:

<img width="784" alt="image" src="https://github.com/gradio-app/gradio/assets/1778297/a3cb2133-2ffc-4cdf-9a83-3e8363b57ea6">

As a result, **every Gradio component that can be used as an input** must include an "example version", i.e. a miniature version of your component that used to display a preview of an example value. 

In the frontend folder corresponding to your component, you'll see two files:
* `Example.svelte`: this corresponds to the "example version" of your component
* `Index.svelte`: this corresponds to the "regular version"

In the backend, you typically don't need to do anything -- unless you would like to modify the user-provided "value" of the examples to something else before it is sent to the frontend `Example.svelte`. If so, you can add an `as_example()` method to your class which takes in a single parameter (the original value) and returns the modified value. Let's see a quick example:

In the `Radio.py` backend, we see this `as_example()` function:

```py
    def as_example(self, input_data):
        return next((c[0] for c in self.choices if c[1] == input_data), None)
```

Since `self.choices` is a list of tuples corresponding to `(display_name, value)`, this converts the value that a user provides to the display value (or if the value is not present in `self.choices`, it is converted to `None`). 

In the `Radio.svelte` frontend, we see this as the entire `Example.svelte`:

```js
<script lang="ts">
	export let value: string;
	export let type: "gallery" | "table";
	export let selected = false;
</script>

<div
	class:table={type === "table"}
	class:gallery={type === "gallery"}
	class:selected
>
	{value}
</div>

<style>
	.gallery {
		padding: var(--size-1) var(--size-2);
	}
</style>
```

It simply displays the value in a `<div>`. What is `type`? It is a variable that can be either `"gallery"` or `"table"` depending on how the examples are displayed. The `"gallery"` form is used when the examples correspond to a single input component, whiel the `"table"` form is used when a user has multiple input components, and the examples need to populate all of them. You can adjust the display style depending on this variable. You can also adjust how the examples are displayed if a user "selects" a particular example by using the `selected` variable.

Now that we have those concepts clear, let's start building custom components 🚀 

# Quickstart

## Installation

You will need to have:

* [Python 3.8+](https://www.python.org/downloads/)
* [Node.js v16.14+](https://nodejs.dev/en/download/package-manager/)
* [pnpm 8.1+](https://pnpm.io/8.x/installation)
* A version of `gradio` that supports custom components. Currently, we recommend:

```bash
pip install gradio==3.45.0b13
```


## The Custom Components Workflow

The Custom Components workflow consists of 3 steps: `create`, `dev`, and `build`. 

* `create`: creates a template for you to start developing a custom component
* `dev`: launches a development server with a sample app & hot reloading allowing you to easily develop your custom component
* `build`: builds the Python package corresponding to your custom component -- this makes things official!

### `create`

Bootstrap a new template by running the following:

```bash
# bootstrap a new app and component
gradio_component create MyComponent --template Textbox --install
cd mycomponent
# start the dev server
gradio_component dev
```

## `gradio_component create`

This creates a new folder containing a new custom component and a demo.

### `--template <ComponentName>`

This tells the `create` command to use a specific component as the template, copying the backend and frontend files for that component into the template. This value must be identical to a core components classname (`Image`, `Textbox`, etc.).

Omitting this option will create a very simple template that simply displays the value as JSON.

### `--install`

This is a boolean which dictates whether or not the CLI should install the python and javascript packages for you (highly recommended).

### `--npm-install <install command>`

When `--install` is passed, by default the `create` command will run `npm i` to install the javascript dependencies. If you wish to pass additional flags or use a different package manager, then you can use this option. If the command contains spaces, remeber to wrap it in quotes. eg: `--npm-install "pnpm i"`

## `gradio_component dev`

This command will start a dev server with hot module reloading and serve the gradio app found in `/demo/app.py`. Modifying anything in the `demo`, `backend`, or `frontend`, folders (more on this soon) will cause the application to reload automatically.

### `--app <path>`

If your demo is located somewhere other than `demo/app.py` you can use this option to launch a different file.

### `--component_directory  <dir>`

By default, the `dev` command expect the current working directory (`.`) to be the location of your custom component, however if this is not the case (for example if you have multiple custom components or a more complex repo) then you can set this option with the path to the directory containing your custom components.

# Component structure

When you create a new custom component you will see that the template contains three new folders:

- `backend`
- `demo`
- `frontend`

## `/demo`

The demo folder contains your demo (in `app.py`). This is a regular gradio application, feel free to modify this file to be a better demonstration of your custom component.

## `/backend`

This folder contains the python source files for your custom component. 

## `/frontend`

This folder contains the frontend for your custom component. It contains three standard folders but can contain any number of additional miscellaneous folders:

- `/example`
    - This folder contains the source code for the example variant of this component, which is used when a user generates example for a gradio app using this component
- `/interactive`
    - This folder contains the interactive version of your component which is used either when `interactive=True` or when the component is used as an input (and doesn’t have `interactive=False`).
- `/static`
    - This folder contains the static version of your component which is used either when `interactive=False` or when the component is not used as an input (and doesn’t have `interactive=True`).

Only the `static` folder is required the others are optional.

# Examples

> A video tutorial is available here: https://youtu.be/6gt_CgD8r4Y, though some details have changed so please use the text above as the reference
>
> [![Gradio custom component tutorial video thumbnail](https://img.youtube.com/vi/6gt_CgD8r4Y/0.jpg)](https://www.youtube.com/watch?v=6gt_CgD8r4Y)
