Diffusion models are capable of inpainting by default, but in general this type of inpainting will have the problem of exposure bias - sometimes the output will completely ignore the image context and purely use the text context.

This custom-trained inpainting/outpainting model is based on SD 1.4, finetuned for an additional 100k steps at a batch size of 256.

Code and example CLI commands for inpainting can be found at the main readme: https://github.com/Jack000/glid-3-xl-stable

source image:

![guy](https://user-images.githubusercontent.com/2636509/191884236-19862780-13dc-4307-85e5-5111d56096f8.jpg)

photo by Thái An via unsplash: https://unsplash.com/photos/zTaHFYuQPZM

A comparison between trained and untrained inpainting methods - non-cherrypicked results:

prompt: "a cybernetic cyberpunk man"

automatic1111 inpainting (base SD 1.4 inpainting, no additional training. 0.75 denoising strength):

![inpaint-auto](https://user-images.githubusercontent.com/2636509/191884389-23382198-5773-4ec3-ab4d-0b6562cfb982.jpg)

automatic1111 inpainting (base SD 1.4 inpainting, no additional training. 1.0 denoising strength):

![inpaint-auto-1](https://user-images.githubusercontent.com/2636509/191887314-da399073-49d5-45c1-8009-2344feb59334.jpg)

glid-3 inpainting (custom-trained model, 1.0 denoising strength):

![inpaint](https://user-images.githubusercontent.com/2636509/191884414-4b403c15-6b59-4192-84f9-50178b6dbbff.jpg)

outpainting prompt: "a man wearing a sharp suit"

automatic1111 outpainting (0.75 denoising strength):

![outpaint-auto](https://user-images.githubusercontent.com/2636509/191885983-30d4788e-3adf-4b7e-ad8c-8d4678bd8d77.jpg)

glid-3 outpainting (1.0 denoising strength):

![outpaint](https://user-images.githubusercontent.com/2636509/191885995-b95558eb-19a3-4801-b88c-bbf984d60cfb.jpg)

note: for best outpainting results, erase hard edges with the brush tool