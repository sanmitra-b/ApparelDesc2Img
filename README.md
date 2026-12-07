# Apparel Product Description and Image Generation Assistant

An applied generative AI project for e-commerce apparel. The project explores how a catalogue editor could turn a short clothing prompt into a draft product description and a catalogue-style image.

The notebook compares text and image generation methods, evaluates their outputs, and brings the fine-tuned GPT-2 model and Stable Diffusion together in a Gradio demo.

## What the project does

| Part | What I built and tested |
| --- | --- |
| Text generation | Compared GPT-2 BPE and BERT WordPiece tokenisation, tested greedy, top-k and top-p decoding, and fine-tuned GPT-2 small on apparel catalogue text. |
| Text analysis | Used BERT embeddings to compare generated text with training examples and trained a classifier to distinguish apparel text from news. |
| Image generation | Trained a fully connected GAN, a DCGAN and a convolutional VAE on 32 × 32 apparel images. |
| Diffusion | Visualised forward noising with a cosine schedule and generated 20 images with Stable Diffusion v1.5 across five prompts, two guidance scales and two step counts. |
| Image evaluation | Trained a CNN on real apparel photos and used it to assess generated images. Compared 50 generated images with their nearest training images to screen for possible copying. |
| Gradio demo | Added an interface that generates a description and image from an apparel prompt. |

The VAE experiment also includes a **24-frame latent-walk GIF** that shows a gradual transition between two apparel examples.

## Dataset

The project uses [Fashion Product Images (Small)](https://www.kaggle.com/datasets/paramaggarwal/fashion-product-images-small). Product display names and metadata provide the main text corpus, supplemented by a separate 50-sentence file. The image experiments use six classes: T-shirts, shirts, kurtas, tops, briefs and jeans. The image training sample contains 1,200 photos. [AG News](https://huggingface.co/datasets/fancyzhx/ag_news) provides the off-domain examples for the text classifier.

## Results

| Experiment | Result |
| --- | --- |
| GPT-2 validation perplexity | 421.84 before fine-tuning, 2.76 after one epoch |
| Apparel vs. news classifier | 100% accuracy on 685 held-out examples |
| CNN on real apparel photos | 82.3% accuracy on 1,511 held-out images |
| VAE reconstructions | The CNN retained the source class for 40.6% of reconstructions |
| Stable Diffusion images | The CNN matched the intended prompt class for 1 of 20 images |

Fine-tuning made GPT-2 sound more like a clothing catalogue, but it still repeated metadata and sometimes changed the garment type. The news classifier had an easy comparison because headlines and catalogue entries differ in style as well as topic.

The real-image CNN also struggled with generated images. It classified all four generated jeans examples as briefs, even though the denim and pockets were visible. The 5% match rate is therefore best read as agreement with this CNN on this sample.

## Run in Google Colab

1. Open `apparel_ESE_final.ipynb` in Google Colab.
2. Select **Runtime → Change runtime type → GPU**.
3. Run the setup cells. The notebook downloads the fashion dataset through KaggleHub.
4. Supply `my_sentences.txt` with one apparel sentence per line and set the file path in the notebook.
5. Run the experiment cells in order. Save checkpoints and outputs to Google Drive if you want them to persist across sessions.
6. Run the Gradio section after text fine-tuning and Stable Diffusion setup to try the demo.

## Responsible use

This is an educational prototype for exploring draft copy and image concepts. Generated descriptions can invent fabric, colour or fit details, and the image can disagree with the description. Check both against the product record before publishing. The nearest-image check flags examples for review; it does not prove whether an image was copied.

The Kaggle dataset listing identifies MIT as its licence. AG News describes research and non-commercial use. The pretrained checkpoints have their own terms: [GPT-2](https://huggingface.co/openai-community/gpt2) uses MIT, [BERT](https://huggingface.co/google-bert/bert-base-uncased) uses Apache 2.0, and [Stable Diffusion v1.5](https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5) uses CreativeML Open RAIL-M.

**Author:** Sanmitra Bhattacharya  
**Course:** Applied Generative AI, ESE Project
