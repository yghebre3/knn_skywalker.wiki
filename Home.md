**Welcome to the KNN Skywalker Wiki!**


-Recreation of digit motion with ultrasound data<br />
-Separated a video into 3600 frames<br />
-Converted magnitude of bending into binary values<br />
-Downsized size of images<br />


70/30 data set split<br />
Fine-tune hyperparameters; Optimal K is approximately 50<br />
Overfitting occurs when training accuracy increases at the expense of testing accuracy decreasing: K = [0, 50]<br />
**Interesting Findings**<br />
KNN has great memory costs, & computational costs are minimal when training but great when testing
Downsampling greatly minimized computational costs and allowed model to ignore noises/distortions within each individual image 
Data-set sampling method affects accuracy results
FUTURE WORK
K-Fold CV (bias/variance tradeoff when selecting K)
More data instances / merge multiple sets of data 


