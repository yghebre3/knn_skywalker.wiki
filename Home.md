**Welcome to the KNN Skywalker Wiki!**<br /><br />
**KNN**<br />

<img src="https://github.com/yghebre3/knn_skywalker/blob/master/knn_skywalker/images/hand0000.jpg" width="300" height="400"><br /><br />
KNN is an instance-based, non-parametric, supervised learning algorithm which can be used for classification and regression.<br />
KNN stores all training data, which is why it's known for being costly in memory.<br />
During testing, KNN takes a test instance, x_test, and determines the "K" closest neighbors using some distance formula.<br />
For classification problems, the output for x_test is determined by the majority vote of these "K" neighbors.<br />
For regression problems, the output for x_test is determined by the average of "K" nearest neighbors' values.<br /> <br />
<img src="https://github.com/yghebre3/knn_skywalker/blob/master/knn_skywalker/images/knn.jpg" width="700" height="300"><br /><br />

**Data Processing**<br />
-Recreation of digit motion with ultrasound data<br />
-Separated a video into 3600 frames<br />
-Converted magnitude of bending into binary values<br />
-Downsized size of images<br />
-70/30 data set split<br /><br />
**KNN (Varying K)**<br /><br />
<img src="https://github.com/yghebre3/knn_skywalker/blob/master/knn_skywalker/images/knn_skywalker.jpg" width="500" height="300"><br /><br />
Fine-tune hyperparameters; optimal K is approximately 50<br />
Overfitting occurs when training accuracy increases at the expense of testing accuracy decreasing: K = [0, 50]<br /><br /><br />
**Learning Curve**<br />
<img src="https://github.com/yghebre3/knn_skywalker/blob/master/knn_skywalker/images/knn_skywalker_learning_curve.jpg" width="500" height="300"><br /><br />
**Interesting Findings**<br />
KNN has great memory costs, & computational costs are minimal when training but great when testing<br />
Downsampling greatly minimized computational costs and allowed model to ignore noises/distortions within each individual image<br /> 
Data-set sampling method affects accuracy results<br /><br /><br />
**Future Work**<br />
More data instances / merge multiple sets of data <br />
K-Fold CV (bias/variance tradeoff when selecting K)<br /><br />
[[https://github.com/yghebre3/knn_skywalker/blob/master/knn_skywalker/images/CV.jpg|align=left]]





