# Traffic Sign Classification using CNN

## Experiment Process 

For this project, I experiemented with different CNN configurations to try and improve traffic sign classification accuracy. I started with the original architecture that used 32 and 64 filters in the convolutional layers. This turned out efficient with above 90% accuracy however validation and accuracy plateaued quickly, and the model showed signs of overfitting. The training accuracy kept rising, but the validation accuracy stalled, thus it seemed like the model wasn't generalizing well on new inputs. To improve performance, I tested different methods such as increasing the convoluitonal layer sizes to 64 and 128 filters and added a dropout layer before the dense layers.
