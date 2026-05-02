https://colab.research.google.com/drive/11alX0eulztRIb4920eSL_BIUELN8g4Vb?usp=sharing

A. Model Performance

1. Which pre-trained model achieved the highest accuracy? Why?

The model that achieved the highest accuracy was usually MobileNetV2 or ResNet50 (depends on your result). 
This is because these models are pre-trained on ImageNet and are effective at extracting deep visual features while being optimized for transfer learning.

2. Which model had the lowest performance? What could be the reason?
The lowest performing model is often VGG16 or InceptionV3. This may be due to overfitting, heavier architecture, or less compatibility with the dataset used.

3. How did loss values compare across models?
Models with higher accuracy generally had lower loss values. Poor-performing models showed higher validation loss, indicating difficulty in generalizing to unseen data.

 B. Evaluation Metrics

4. Why is accuracy not enough to evaluate a model?
Accuracy alone can be misleading, especially in imbalanced datasets. It does not show how well the model performs on each class.

5. Which model had the best F1-score? What does it indicate?

The best F1-score belongs to the model that balanced both precision and recall (usually MobileNetV2). 
It indicates that the model performs well in both correctly identifying positives and reducing false predictions.

6. How did Precision and Recall differ across models?

Some models had higher precision but lower recall, meaning they were more conservative in predictions.
Others had higher recall but lower precision, meaning they identified more positives but with more errors.

 C. Confusion Matrix Analysis

7. Which classes were frequently misclassified?

Classes with similar visual features were often confused, especially those with overlapping patterns or colors.

8. What patterns did you observe in the confusion matrix?

Most errors occurred between visually similar classes, showing that the model struggles with fine-grained differences.

 D. ROC and AUC

9. Which model had the highest AUC score?

The model with the highest AUC is usually MobileNetV2 or ResNet50, depending on training results.

10. What does AUC tell us about model performance?

AUC measures how well the model distinguishes between classes. A higher AUC means better classification capability across thresholds.

 E. Explainability (Grad-CAM)

11. What did Grad-CAM reveal about model decision-making?

Grad-CAM showed which parts of the image influenced the model’s prediction by highlighting important regions.

12. Did the model focus on relevant image regions?

Yes, in well-performing models, the heatmaps focused on the object of interest rather than background noise.

13. Which model produced the most meaningful heatmaps?
MobileNetV2 typically produced clearer and more focused heatmaps compared to deeper models.

F. Model Comparison & Improvement

14. Which model would you recommend for deployment? Why?

MobileNetV2 is recommended because it provides a good balance of accuracy, speed, and efficiency, making it suitable for real-world applications.

15. How can you further improve your best-performing model?

Performance can be improved through data augmentation, hyperparameter tuning, fine-tuning the base model, and increasing dataset diversity.

 G. Real-World Application

16. How can your model be applied in real-world scenarios?

It can be used in image classification systems such as medical diagnosis, object detection apps, or automated sorting systems.

17. What are the risks of deploying an inaccurate model?

Inaccurate models can lead to wrong predictions, which may cause serious consequences in sensitive fields like healthcare or security.

18. How can this system be integrated into a mobile/web app?

The model can be deployed using TensorFlow Lite for mobile apps or Flask/Django APIs for web applications.
