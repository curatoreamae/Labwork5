https://colab.research.google.com/drive/1XqF53-_Akb7XkIm3hNEvpLw8HDuAaUFy?usp=sharing

 A. Model Performance

1. Which pre-trained model achieved the highest accuracy? Why?

The MobileNetV2 model achieved the highest accuracy (66%) because it is a lightweight architecture optimized for transfer learning. 
It efficiently extracts relevant image features while avoiding overfitting on smaller datasets.

2. Which model had the lowest performance? What could be the reason?

ResNet50 had the lowest performance (13%). This may be due to improper fine-tuning, over-complex architecture for the dataset, or insufficient adaptation of feature layers, causing the model to fail in learning meaningful patterns.

3. How did loss values compare across models?

MobileNetV2 showed lower loss values, indicating better learning and generalization. In contrast, ResNet50 had higher loss, meaning it struggled to correctly fit the dataset.

 B. Evaluation Metrics

4. Why is accuracy not enough to evaluate a model?

Accuracy alone does not reflect class-wise performance. A model may have high accuracy but still fail on minority classes. 
Other metrics like precision, recall, and F1-score provide a more balanced evaluation.

5. Which model had the best F1-score? What does it indicate?

MobileNetV2 had the best F1-score (0.65 weighted average). This indicates a good balance between precision and recall, meaning it performs well in both correct identification and minimizing errors.

6. How did Precision and Recall differ across models?

MobileNetV2 showed balanced precision and recall across most classes, while ResNet50 showed extremely low values, indicating poor classification and failure to predict most categories.

 C. Confusion Matrix Analysis

7. Which classes were frequently misclassified?

Classes with similar visual features or patterns were frequently misclassified, especially those with overlapping shapes or textures.

8. What patterns did you observe in the confusion matrix?

MobileNetV2 showed more correct diagonal predictions, while ResNet50 had scattered and incorrect predictions, indicating poor learning.

 D. ROC and AUC

9. Which model had the highest AUC score?

MobileNetV2 is expected to have the highest AUC since it performed best in classification and class separation.

10. What does AUC tell us about model performance?

AUC measures how well the model can distinguish between different classes. A higher AUC means better classification capability across all thresholds.

 E. Explainability (Grad-CAM)

11. What did Grad-CAM reveal about model decision-making?

Grad-CAM showed which parts of the image influenced the model’s prediction, highlighting important visual regions used for classification.

12. Did the model focus on relevant image regions?

Yes, MobileNetV2 focused on relevant object areas, while weaker models may have focused on irrelevant background regions.

13. Which model produced the most meaningful heatmaps?

MobileNetV2 produced the most meaningful and focused heatmaps, indicating better feature learning.

 F. Model Comparison & Improvement

14. Which model would you recommend for deployment? Why?

MobileNetV2 is recommended for deployment due to its higher accuracy, better F1-score, and efficient performance, making it suitable for real-world applications.

15. How can you further improve your best-performing model?

The model can be improved through data augmentation, hyperparameter tuning, fine-tuning deeper layers, and increasing dataset diversity.

 G. Real-World Application

16. How can your model be applied in real-world scenarios?

It can be applied in image classification systems such as medical imaging, object detection, automated sorting systems, and mobile recognition apps.

17. What are the risks of deploying an inaccurate model?

An inaccurate model may lead to wrong predictions, which can cause serious consequences especially in sensitive applications like healthcare or security systems.

18. How can this system be integrated into a mobile/web app?

The model can be deployed using TensorFlow Lite for mobile apps or Flask/Django APIs for web applications.
