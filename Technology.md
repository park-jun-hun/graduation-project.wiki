## Google Teachable Machine
![teachable 구조](https://user-images.githubusercontent.com/57743934/121784211-ade3b080-cbed-11eb-8170-c03e6195bc73.png)

It receives a spectrogram and passes through a series of layers of Conv2D and Max Pooling.
At the end, there are a number of Dense Layers where dropout layers are deployed to reduce overfitting during training.
Finally, an output is an array of probability values that can represent one of each class learned to recognize.

### Example
![예시](https://user-images.githubusercontent.com/57743934/121786473-e6d65200-cbfa-11eb-9d03-5008cb37ff43.png)

## Compare spectrogram
![비교](https://user-images.githubusercontent.com/57743934/121795305-8242e380-cc4a-11eb-9478-a80d07701baf.PNG)
Compare spectrogram values by interval
Set a constant threshold and don't set a difference lower than threshold to error, but a difference higher than threshold to error.
Numericalizing the similarity between two music sources using the errors obtained.