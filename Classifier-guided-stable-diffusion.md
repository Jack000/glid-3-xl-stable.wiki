In addition to classifier free guidance, it's possible to use a latent-space classifier on top of stable diffusion for more consistent stylization. Here are some examples of classifier guided generations for 3 pretrained classifiers (aesthetic photo, digital art and anime). Training code is provided to train your own classifier.

generated with same seed for each row, SD 1.4 ddim sampler for 100 steps with CFG 7 (click on each image for non-cherry-picked results, classifier guidance scale 0->500 across each row)

<table>
<thead>
<tr><th>Prompt</th><th>Stable diffusion</th><th>Photo classifier</th><th>Art classifier</th><th>Anime classifier</th></tr>
</thead>
<tbody>
<tr><td>anime Elon Musk</td><td>
<img src="https://user-images.githubusercontent.com/2636509/191011247-6600439e-f638-4e52-a30a-2d5e6e699fda.png" alt="Elon Musk - default" /></td><td>
<a href="https://user-images.githubusercontent.com/2636509/191012449-0a45e3c7-af4b-41ad-9547-9c2834ca04d9.jpg" target="_blank">
<img src="https://user-images.githubusercontent.com/2636509/191011293-f6978aae-5eb1-4265-aa1b-dab6beaa93d0.png" alt="Elon Musk - photograph" /></a>
</td><td>
<a href="https://user-images.githubusercontent.com/2636509/191012608-afc5744a-dac9-4416-a456-133040c3616f.jpg" target="_blank">
<img src="https://user-images.githubusercontent.com/2636509/191011388-5cca69ab-e905-4c6e-b346-1e598674feaf.png" alt="Elon Musk - artistic" /></a>
</td><td>
<a href="https://user-images.githubusercontent.com/2636509/191012094-aa785d06-78c9-4d00-9129-ce15a3dc4efe.jpg" target="_blank"><img src="https://user-images.githubusercontent.com/2636509/191011450-46889bc8-0e91-4469-aaa8-30bc71ab29d7.png" alt="Elon Musk - anime" /></a>
</td></tr>

<tr><td>fantasy castle</td><td>
<img src="https://user-images.githubusercontent.com/2636509/191062575-665ef2ff-012a-4868-a612-525839674892.png" alt="fantasy castle - default" />
</td><td>
<a href="https://user-images.githubusercontent.com/2636509/191062271-7e4e0769-47f4-4ff0-9157-a282c754284e.jpg" target="_blank">
<img src="https://user-images.githubusercontent.com/2636509/191062709-fd601b40-5265-41e2-8ca9-2922ff6cb1bc.png" alt="fantasy castle - photograph" /></a>
</td><td>
<a href="https://user-images.githubusercontent.com/2636509/191062314-8677c4d9-7116-43fa-ac8a-ea880e50f3c0.jpg" target="_blank">
<img src="https://user-images.githubusercontent.com/2636509/191062960-e47b4383-2775-4259-b1e6-57aac32ea53b.png" alt="fantasy castle - artistic" /></a>
</td><td>
<a href="https://user-images.githubusercontent.com/2636509/191062353-473684c1-af7a-4b0f-a306-c29b9020ef8f.jpg" target="_blank">
<img src="https://user-images.githubusercontent.com/2636509/191063075-1347696f-bb9c-419a-95e3-ad709fc6a957.png" alt="fantasy castle - anime" /></a>
</td></tr>

</tbody>
</table>

The classifier is trained for binary classification, with the stylized images labelled as 1 and LAION images labelled as 0. This technique does not require text-image pairs but only two classes of images. It works a bit better when the prompt is aligned with the classifier instead of against it.

why might you want to use a classifier in addition to CFG?

- less reliance on prompt engineering. You can get stylized images without appending a bunch of artist tags to your prompt
- curate your own aesthetic without text labels. You can train your own classifier on a custom dataset to curate a unique aesthetic. Training a classifier is much easier than finetuning SD and can be done on most consumer GPUs (6gb vram or higher)
- improve composition. SD is trained on the center crop of non-square images. This works for the most part but can lead to poor compositions during inference (you sometimes get images of torsos and feet) We can use a classifier to guide SD away from these generations by putting near-square images in the 1 class and high-aspect-ratio images in the 0 class (this was applied to the art and anime pre-trained classifiers, but not the photo classifier)
- non-text guidance. CFG is a kind of vector arithmetic that uses the difference between text labels. Some aesthetic qualities are poorly represented in the text dataset and would benefit from a pure-image classifier - in addition to the composition problem there are images with split views, large margins and compression artifacts, which are not labelled as such in the text data.
- the classifier is independent from the SD model, so it can be used in future versions of SD as long as the VAE is the same.