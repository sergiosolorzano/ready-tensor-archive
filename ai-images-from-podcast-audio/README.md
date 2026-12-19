# We Ask AI To Generate Images From A Podcasts' Audio

> Archived copy of a Ready Tensor publication, saved on 19 December 2026 before Ready Tensor's shutdown. Everything below the line is the author's original Markdown with the small archive adaptations listed in [Archive notes](#archive-notes).

| Archive record | |
|---|---|
| Authors | Sergio Solorzano, Maurizio Raffone |
| Published on Ready Tensor | Dec 30, 2024 (2024-12-30T11:50:16Z) |
| Original URL | <https://app.readytensor.ai/publications/we-ask-ai-to-generate-images-from-a-podcasts-audio-KXvlYJgFryRJ> |
| Licence label on the Ready Tensor page | MIT License |
| Tags on the Ready Tensor page | `chatgpt` · `onnxruntime` · `stable_diffusion` · `unity` · `whisper` |
| Licence statement in the article | None found. |
| Talkomic app code (GitHub) | <https://github.com/sergiosolorzano/TalkomicApp-Unity> |
| Real-ESRGAN fork (GitHub) | <https://github.com/sergiosolorzano/real-esrgan> |
| Archive files | [HTML edition](index.html) (open locally or on GitHub Pages) · [PDF printed from Ready Tensor](publication.pdf) · [original Markdown](original.md) · [images](images/) · [archive index](../README.md) |

---

<!-- Article starts here (original Markdown with archive adaptations; see Archive notes at the end) -->

# Abstract
# We Ask AI To Generate Images From Podcasts' Audio
# Prototype App Creates Contextual Images For Audio Podcasts<br><br>
## Motivation For This Post
Watching a sound wave or unrelated images for a podcast that is published in a platform that supports video and images can be dull.

We propose asking a trio of AI models, bundled in an app we call Talkomic, to generate images that that are closely tied to the audio content discussed in the podcast.


<!-- RT_DIVIDER -->

![Compare-Podcast-scaled.webp](images/Compare-Podcast-scaled.webp)
<!-- RT_DIVIDER -->
The team at [Rendergon Ltd ](https://rendergon.com/) responsible for the development of the [Tapgaze apps](https://tapgaze.com/video-gallery/) has worked on this prototype. We are new to this field, keen to tinker and learn ! The prototype has been tested on the Unity Editor and Windows 11 build. It also provides a good start as a proof of concept to test the ability of AI models to help audio media augment its reach.
<!-- RT_DIVIDER -->
## Audio-To-Text-To-Image
The app’s AI Models transcribe an audio file to text and generate contexual images closely tied to the transcribed text.

Visit the [Github repo](https://github.com/sergiosolorzano/TalkomicApp-Unity) where full implementation steps into Unity are further described.\
![git_screenshot.png](images/git_screenshot.png)
<!-- RT_DIVIDER -->
# <br>Methodology
# How The Talkomic App Works<br><br>
## Chain AI-Model WorkFlow
We chain the results of three AI models to generate the images for an audio podcast.

We initially got the project to run with Unity’s neural network [Sentis](https://unity.com/blog/engine-platform/introducing-unity-muse-and-unity-sentis-ai), currently on closed beta, and added some Onnxruntime to make it work. The project in this blog is exclusively based on Onnxruntime. Unity’s team is making great strides with Sentis and I look forward to future updates !

In our Unity project, we run two of the AI models locally and access a third AI model remotely via an API.

We bundle these models inside [Unity3D](https://unity.com/).\
![diagram-flow-scaled.webp](images/diagram-flow-scaled.webp)
<!-- RT_DIVIDER -->
In a Unity scene we loop the AI Models over each podcast audio section to generate the contextual images.

> **External YouTube video (not stored in this archive; needs an internet connection):** [“Talkomic app - Tecshift f9 podcast image generation”](https://www.youtube.com/watch?v=1V0Vclc3xHA) – Sergio Solorzano

<!-- RT_DIVIDER -->
## <br>The AI Models
We use [Onnx AI](https://onnx.ai/) models format.

## 1. Whisper AI Model
This model transcribes audio into text. Whisper is a Transformer based encoder-decoder model, also referred to as a sequence-to-sequence model. It was trained on 680k hours of labelled speech data annotated using large-scale weak supervision. This is the smallest of the 5 Whisper models available with 39M parameters, a great candidate to run on a mobile device.

We convert the [transformer whisper-tiny AI model](https://huggingface.co/openai/whisper-tiny) into [Onnx format using Microsoft Olive](https://onnxruntime.ai/docs/performance/olive.html#:~:text=Olive%20is%20an%20easy%2Dto,compression%2C%20optimization%2C%20and%20compilation.). The Olive github repo has a [useful example](https://github.com/microsoft/Olive/tree/main/examples/whisper) with the configuration required to optimize this model using ONNXRuntime tools:

Whisper requires pre-and-post processing steps for audio inputs / model outputs. It would have been challenging to do this using python libraries in Unity. Fortunately Onnx optimization runs [WhisperProcessor](https://huggingface.co/docs/transformers/v4.32.1/en/model_doc/whisper#transformers.WhisperProcessor) inside the AI Model, removing the need to code these outside! You can learn more about this feature and more in [Microsoft’s Build Onnxruntime demo](https://www.youtube.com/watch?v=7_0N1VL5ZmA).
<!-- RT_DIVIDER -->
### Whisper configuration with Olive
I can suggest these steps for a quick whisper configuration with Olive:

1. create and activate python 3.10 environment
2. git clone 
3. cd [Olive](https://github.com/microsoft/Olive)
4. python -m pip install .
5. cd ./examples/whisper
6. python -m pip install -r requirements.txt

Whisper workflow configuration (watch out with copy/paste formatting char errors):
1. cd examples/whisper
2. prepare the workflow config json: python prepare_whisper_configs.py –model_name openai/whisper-tiny.en
3. Run config to optimize the model: python -m olive.workflows.run –config whisper_cpu_int8.json –setup
4. Optimize the model: python -m olive.workflows.run –config whisper_cpu_int8.json
5. Test a transcription: python test_transcription.py –config whisper_cpu_int8.json
6. N.B. – To re-make the model you’d need to clean the cache and existing generated directories within the whisper directory
7. To export the onnx model, the best candidate for the hardware config requested is in the zip models/ whisper_cpu_int8.zip directory CandidateModels\device-device\BestCandidateModel_1\model.onnx. Config settings at configurations.json and inference_config.json in this same directory.

> **External YouTube video (not stored in this archive; needs an internet connection):** [“Convert whisper ai model to onnx format using microsoft olive”](https://www.youtube.com/watch?v=syKJn-T8cjM) – Sergio Solorzano

<!-- RT_DIVIDER -->
### <br>Chunked Audio
The Whisper model is designed to work on audio samples of up to 30s in duration. Hence we chunk the podcast for each section in chunks of max 30 seconds but load these as a loop in Whisper-tiny for each podcast section.

![audio-chunks.webp](images/audio-chunks.webp)
<!-- RT_DIVIDER -->
## 2. ChatGPT Model
As a large language model, and unlike Unet, Chatgpt can help us generate text that describes an image that is closely tied to the discussion in the podcast.

- Requests: Using [Azure OpenAI’s REST API](https://learn.microsoft.com/en-us/azure/ai-services/openai/chatgpt-quickstart?tabs=command-line%2Cjavascript-keyless%2Ctypescript-keyless%2Cpython-new&pivots=programming-language-csharp), we request with [UnityWebRequest ](https://docs.unity3d.com/ScriptReference/Networking.UnityWebRequest.html) this description from ChatGPT 3.5-turbo AI model.
- Our prompt to ChatGPT which attempts to limit faces drawn for podcast participants: “Provide a concise answer of no more than {maxChatgptRequestedResponseWords} words: Describe an abstract image for this conversation. Do not use names of people or persons. Do not say in the description it is an image of a person. The center or protagonist of the image you describe is not a person. Do not explain the image you describe, only describe the image. This is the conversation:” <section_transcribed_audio_chunks>
<!-- RT_DIVIDER -->
## 3. Stable Diffusion AI Model
These models are trained on 256-A 100 GPUs, ~150k hours, ~120M image-text pairs.

Generally speaking, these are models trained to denoise random Gaussian noise step by step to get to an image: the neural network is trained to predict the noise at step t on a corrupted image, and reverse the probability density function to t0 or denoised image. A drawback is that they can be slow.

![denoise-process.webp](images/denoise-process.webp)\
Image courtesy of this suggested blog [visually intuitive blog](https://yang-song.net/blog/2021/score/) and I can also suggest this [blog](https://huggingface.co/blog/annotated-diffusion) to learn more.

![unet-diagram.webp](images/unet-diagram.webp)[Image courtesy of this blog.](https://yang-song.net/blog/2021/score/)
<!-- RT_DIVIDER -->
### Stable Diffusion Implementation

- We clone [the stable diffusion v1.4 model from branch onnx](https://huggingface.co/CompVis/stable-diffusion-v1-4/tree/onnx) in Huggingface:\
This is a type of diffusion model called [Latent Diffusion](https://arxiv.org/abs/2112.10752): The model is trained to generate latent (compressed) representations of the images, which is faster than using the actual (larger) pixel space
- Get the onnx models and unet weights .pb file:
  - the [clone v1.4](https://huggingface.co/CompVis/stable-diffusion-v1-4/tree/onnx) above
  - git [clone v1.4 onnx branch](https://huggingface.co/CompVis/stable-diffusion-v1-4/tree/onnx)
  - or [also here](https://huggingface.co/bes-dev/stable-diffusion-v1-4-onnx/tree/main)

- These are the main components in Latent Diffusion pipeline:
  - Text Tokenizer (get cliptokenizer.onnx [here](https://github.com/cassiebreviu/StableDiffusion/tree/main/StableDiffusion.ML.OnnxRuntime)): Your text prompt (of what to draw) is tokenized (into a list of tokens). The tokenizer used must match the one used by the Text Encoder model, in this case the CLIP model.
  - [Text Encoder](https://huggingface.co/docs/transformers/model_doc/clip#transformers.CLIPTextModel): An AI model trained independently of the stable diffusion model used. It learns to associate text with images.
    - We use it to encode text to embeddings at UNet inference: In this step we transform your tokenized text prompt into into a vector that is used to guide the image generation
    - This stable diffusion model uses the [CLIP](https://openai.com/index/clip/)  model (Contrastive Language–Image Pre-training)
    - OpenAI claims CLIP efficiently learns visual concepts from natural language supervision.
  - Scheduler: The scheduling algorithm used to progressively add noise to the image during training. It helps compute the predicted denoised image representation from the previous noise representation and the predicted noise residual.
  - U-Net Model: Stable diffusion is implemented on a U-Net architecture. The main concepts involved at Inference:
    - A latent noisy image is created as a starting point. The U-Net model steps through; at each step the output, being the noise residual, is used to compute a denoised latent image representation via a scheduler algorithm. At step 0 we get the clear denoised image.
    - We create with the Text Encoder a set of (conditioned) embeddings for our text prompt (tokenized with the Text Tokenizer) and another unconditioned, meaning empty (random). We apply a guidance scale to lean closer towards what our conditioned embedding suggests rather than pure random unconditioned embedding.
  - Autoencoder (VAE): Separately trained to the U-Net model. At training it converts an image into a low dimensional latent (compressed) representation (AI model input). At inference it converts denoised latents (AI model output) generated by the reverse diffusion process into images.

The images for this podcast were generated with the following text prompt input to the stable diffusion model: “Create an image cyberpunk style. <ChatGPT Image Description>”
<!-- RT_DIVIDER -->
## 4. Real-ESRGAN AI Model
We enhance the details of the 512×512 images generated by the stable diffusion AI model to crisper 2048×2048 resolutions.

My suggested steps for quick git installation (steps up to date in my forked [repo](https://github.com/sergiosolorzano/real-esrgan)):

- Clone the repo
- Get the models and move to project Real-ESRGAN/weights
- As it’s customary, a python environment is helpful and worked for me on a conda python 3.10 env
- cd into project Real-ESRGAN/
- python -m pip install -r requirements.txt
- python setup.py develop
- Set the target resolution in main.py, i.e. load_weights RealESRGAN_x8.pth and model scale (model = RealESRGAN(device, scale=4)) where scale=2/4/8
- Execute: python main.py
- Fast on linux running on cuda, slow on VBox running on cpu
<!-- RT_DIVIDER -->
# Results<br>
## Watch the Trailer of the Talkomized Podcast 
> **External YouTube video (not stored in this archive; needs an internet connection):** [“Talkomic app prototype trailer”](https://www.youtube.com/watch?v=GYuQMtvJeN0) – Sergio Solorzano
<!-- RT_DIVIDER -->
<br></br>
## Watch the Final Talkomized Podcast in Full !</b>
> **External YouTube video (not stored in this archive; needs an internet connection):** [“Episode 8 with Chaya Topas with AI-generated images with the Talkomic App”](https://www.youtube.com/watch?v=pWK4vFLD6_E) – Tech Shift F9
<!-- RT_DIVIDER -->
<br></br>
## View and Download The Podcast AI Images[ Here](https://tapgaze.com/blog/techshift-f9-talkomic-images/)
<!-- RT_DIVIDER -->
## See AI Images in [Augmented Reality with the Tapgaze App Bobile App Here](https://apps.apple.com/gb/app/tapgaze/id1534427791)
<!-- RT_DIVIDER -->
<br></br>
## ESRGAN Enhanced example image</b>
All enhanced images available to download [here](https://drive.google.com/drive/folders/1gArcVVaLbd1w6mpbJ7o00rOQNCVs-Qv0?usp=sharing).

<i>Pre-processed Image:</i>

![image-preprocessing.webp](images/image-preprocessing.webp)\
<i>ESRGAN Post-Processed Image:</i>

![image-postprocessingesrgan.jpg](images/image-postprocessingesrgan.jpg)
<!-- RT_DIVIDER -->
# Thank you and Acknowledgements

Special thanks to Jason Gauci co-host at [Programming Throwdown podcast ](https://www.programmingthrowdown.com/) whose idea shared on this podcast served as inspiration for this prototype.

I am thrilled and truly grateful to [Maurizio Raffone at Tech Shift F9 Podcast ](https://linktr.ee/techshiftf9) for trusting me to run a proof of concept of the Talkomic app prototype with the audio file of a fantastic episode in this podcast.

We thank [@sd-akashic](https://github.com/Maks-s/sd-akashic) [@Haoming02](https://github.com/Haoming02/stable-diffusion-for-unity) [@Microsoft](https://github.com/cassiebreviu/StableDiffusion) for helping to better understand onnxruntime implementation in Unity.

We thank [ai-forever](https://huggingface.co/ai-forever/Real-ESRGAN) for posting the models and [git repo](https://github.com/ai-forever/Real-ESRGAN).

and [yasirkula's Simple File Browser](https://github.com/yasirkula/UnitySimpleFileBrowser).


---

## Archive notes

This section was added by the archive and is not part of the article.

### Resources listed on the Ready Tensor page

External links shown beside the article on Ready Tensor. Their content is not stored in this archive.

- Code: [Real esrgan](https://github.com/sergiosolorzano/real-esrgan)
- Code: [Onnx](https://huggingface.co/CompVis/stable-diffusion-v1-4/tree/onnx)
- Code: [Whisper tiny](https://huggingface.co/openai/whisper-tiny)
- Code: [Chatgpt quickstart](https://learn.microsoft.com/en-us/azure/ai-services/openai/chatgpt-quickstart?tabs=command-line%2Cjavascript-keyless%2Ctypescript-keyless%2Cpython-new&pivots=programming-language-csharp)
- Datasets: [Watch](https://www.youtube.com/watch?v=bfhjocPqB3Y)

### Adaptations in this README

- Image links point to the local `images/` folder (8 image references; 8 files).
- 4 embedded YouTube video(s) are shown as labelled external links in the same position (written as `::youtube[Title]{#…}` in original.md).
- 5 single line break(s) inside paragraphs end with a backslash so GitHub shows them as Ready Tensor does.
- `<!-- RT_DIVIDER -->` comments are Ready Tensor's own section markers, kept from its stored Markdown; they are invisible when rendered.
- Everything else is unchanged. The exact Markdown exported from the Ready Tensor editor is in [original.md](original.md).
