TLDR: use diffusion instead of VQ-GAN for decoding = more details

The latent diffusion decoder in stable diffusion works well in general, but it still generates noticeable artifacts. These artifacts are especially apparent when upscaled using a traditional upscaler.

What we really want to do is to generate a new image loosely based on the low-res image, re-generating the details without the artifacts.

prompt "the saint of astronauts wears an ornate ceremonial space suit"

![astro](https://user-images.githubusercontent.com/2636509/189481066-d8b7ccd9-e8fd-4bcb-aac9-55135fbca55f.png)

real-esrgan 2x:

![astro-realesrgan](https://user-images.githubusercontent.com/2636509/189481090-b81f1a10-6dfa-40dd-8a3a-f7aebdcd3a9d.png)

gfpgan 2x:

![astro-gfpgan](https://user-images.githubusercontent.com/2636509/189481096-164c44e3-fe62-424a-b2f7-bad7d2b9a7a1.png)

it's possible to decode the LDM embeddings with another diffusion model instead of a GAN. In this case fine-tuned from OpenAI's 256x256 unconditional guided diffusion model.

glid-3 upscale:

![astro500001](https://user-images.githubusercontent.com/2636509/189481271-6540d952-9201-4386-b4aa-c24a6248ad70.png)

This being a diffusion model, the results can be a bit random and will be different for each random seed (non-cherrypicked examples):

![astro500003](https://user-images.githubusercontent.com/2636509/189481328-d3b41440-526f-421f-b98f-fbb266aec852.png)
![astro500002](https://user-images.githubusercontent.com/2636509/189481330-2a752bab-6d3f-4e89-b487-2b9c71eb6145.png)
![astro500001](https://user-images.githubusercontent.com/2636509/189481332-5981398a-fbce-4ffd-9b64-8f366ad06e08.png)
![astro500000](https://user-images.githubusercontent.com/2636509/189481333-28b5d346-330d-4002-a699-0a01b7336a41.png)

