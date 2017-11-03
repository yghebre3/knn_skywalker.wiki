Welcome to the KNN Skywalker Wiki!


-Recreation of digit motion with ultrasound data<br />
-Separated a video into 3600 frames
-Converted magnitude of bending into binary values
-Downsized size of images


70/30 data set split
Fine-tune hyperparameters; Optimal K is approximately 50
Overfitting occurs when training accuracy increases at the expense of testing accuracy decreasing: K = [0, 50]
Interesting Findings
KNN has great memory costs, & computational costs are minimal when training but great when testing
Downsampling greatly minimized computational costs and allowed model to ignore noises/distortions within each individual image 
Data-set sampling method affects accuracy results
FUTURE WORK
K-Fold CV (bias/variance tradeoff when selecting K)
More data instances / merge multiple sets of data 


