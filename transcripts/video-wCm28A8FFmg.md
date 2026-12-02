# SearchAD: Large-Scale Rare Image Retrieval Dataset for Autonomous Driving

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/36649

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

In this video I will present to you my new paper named SEARCH-AD. It's a large-scale rare image retrieval dataset for autonomous driving and consists of more than 420 ,000 images and more than 500K objects, annotated objects.
Search ID also comes along with a benchmark that is hosted on HuggingFace where all the people, all the researchers can kind of evaluate how well their models work, how well their models are in finding rare objects and scenes in tons of data. So unlike existing benchmarks, Search ID focuses on the needle in a haystack problem, so we want to
The model is to retrieve extremely rare corner case objects and scenes that are crucial for autonomous driving. Some of these objects appear fewer than 50 times across the entire data set, so it's really challenging. Zero-shot methods are heavily struggling there and initial fine-tuning results are already promising and interesting for future research.
So, as you can see here on the left -hand side,
The data set SearchId has a long tail distribution in comparison to other data sets. For example in comparison to a normal autonomous driving data set such as BDD100k it's more than two decades less frequent here the classes. And in comparison to CODA which is already a corner case data set it's still one decade less frequent the classes.
That means we really focus on rare objects and scenes here. For image retrieval we have a language support set and a vision support set. These support sets enable both language-based and image-based search. And here in the bottom you can see an overview of all the 90 classes that we have annotated during an eight-month annotation process.
Now let's delve deeper into the real method. So here you can see how we implemented the zero -shot baselines. So the entire data set will be encoded offline and then we do based on the vision and language support sets we do the search within the entire data set and this is done online here within cosine similarity and then we rank the images.
and basically evaluate how good the ranking was. Now let's look into this, into the results.
So as you can see here in the radio performs best for the texture image retrieval and this is mostly due to the fact that the radio aligns spatially features the spatial features also with the language and therefore we can also do the search within the patches there however for the image to image retrieval our fine-tuning methods based on blip2
was already a bit better than the zero shot methods and will be promising for future research to also optimize the fine-tuning methods based on our search AD train data set.
Here we can see that for example grounding dyno is not able to kind of retrieve any tractors if we search for tractor here but in the radio if we search for tractor is able to retrieve in the top five all images correctly.
But also in a radio fades kind a lot. For example here you see some quantitative and qualitative results and for example here if we search for animal signs then we only get three animal signs but if we search for for example for horses
Then we will still get seven animal signs or for example if we search for cows then we still find five animal signs means that even searching for the wrong attribute for this wrong class can help there and this is even superior than kind of search for the animal traffic signs.
Yeah. And here you see that we can also optimize the search with a search index, for example, with a size index, then we only the search only takes less than one second and it's really powerful to enable tools, for example, the tools here we also implemented one, the search AD tool where we kind of search through the entire data set and can
Just type in anything that we kind of have in mind and then search through the entire data set.
