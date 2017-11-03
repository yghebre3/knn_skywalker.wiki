**Welcome to the KNN Skywalker Wiki!**

**Data Processing**
-Recreation of digit motion with ultrasound data<br />
-Separated a video into 3600 frames<br />
-Converted magnitude of bending into binary values<br />
-Downsized size of images<br />
-70/30 data set split<br /><br />
**KNN (Varying K)**
[[https://github.com/yghebre3/knn_skywalker/blob/master/knn_skywalker/images/knn_skywalker.jpg|align=left]]<br /><br />
Fine-tune hyperparameters; Optimal K is approximately 50<br />
Overfitting occurs when training accuracy increases at the expense of testing accuracy decreasing: K = [0, 50]<br /><br />
**Learning Curve**<br />
[[https://github.com/yghebre3/knn_skywalker/blob/master/knn_skywalker/images/knn_skywalker_learning_curve.jpg|align=left]]<br /><br />
**Interesting Findings**<br />
KNN has great memory costs, & computational costs are minimal when training but great when testing<br />
Downsampling greatly minimized computational costs and allowed model to ignore noises/distortions within each individual image<br /> 
Data-set sampling method affects accuracy results<br /><br />
**FUTURE WORK**<br />
K-Fold CV (bias/variance tradeoff when selecting K)<br />
More data instances / merge multiple sets of data <br />


