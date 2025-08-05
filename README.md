Datasets Used:

Garbage classification dataset (10 classes)
Binary fruit classification (apple vs not apple) 

Model Architecture:

Custom ResNet implementation with:

Initial convolution and pooling layers
Multiple ResNet blocks with skip connections
Global average pooling and dense output layer

Supports configurable number of blocks and channels

Training Process:

Uses Adam optimizer with learning rate 0.0001
Implements early stopping to prevent overfitting
Tracks accuracy and AUC metrics
Runs for 20 epochs on GPU

Data Handling:

Uses ImageDataGenerator for data augmentation (flipping, rescaling)
Splits data into train/validation/test sets (80/10/10)
Handles class imbalance in garbage dataset (classes range from 755 to 4261 samples)

Observations
The garbage classification achieves:

Training accuracy: ~92.7%
Validation accuracy: ~78.3%
AUC metrics around 0.96

The code shows good practices:

Proper data splitting with stratification
Callbacks for model saving and early stopping
Visualization of training metrics

The project demonstrates ResNet's effectiveness for both binary and multi-class image classification tasks.
