# Dior Product Visual Search

<img width="760" alt="Screenshot" src="shopping.gif">

*English version available below* 

## **Objectif du Projet**
L'objectif de ce projet est de concevoir un modèle de recherche visuelle permettant d'identifier la référence exacte d'un produit à partir d'une simple photo. En exploitant les caractéristiques visuelles des objets, le modèle compare une image test avec les images de référence disponibles et renvoie la meilleure correspondance.

## **Collaborateurs**

- [@elbarhichi](https://github.com/elbarhichi)  
- [@Nancy-222](https://github.com/Nancy-222)  
- [@yuxianzuo](https://github.com/yuxianzuo)  
- [@IMeziany](https://github.com/IMeziany)
- [@yousrayk](https://github.com/yousrayk)

### **Données**
---
- **Dossier DAM** : Contient 2 766 images (256x256 pixels) représentant les articles de référence. Chaque fichier est nommé selon le code MMC de l'article, mentionné dans `product_list.csv`.
- **Dossier `test_image_headmind`** : Comprend 80 images tests de tailles variables. Les produits figurant dans ces images sont également présents dans le dossier DAM.
- **Fichier CSV (`product_list.csv`)** : Liste les codes MMC des produitsainsi que le Product_BusinessUnitDesc précisant la classe de l'article (Bags, Shoes, etc).

### **Méthodologie**
---
#### 1. Prétraitement des Images
- **Redimensionnement** : Uniformiser la taille des images pour assurer une analyse cohérente.
- **Normalisation** : Ajuster les données visuelles afin d'améliorer l'extraction et la comparaison des caractéristiques.

#### 2. Extraction de Caractéristiques
- Application de techniques avancées de vision par ordinateur :
  - **Méthodes traditionnelles** : SIFT, ORB, etc.
  - **Approches modernes** : Réseaux de neurones convolutifs (CNN).

#### 3. Appariement
- Comparer les caractéristiques des images tests avec celles des images de référence pour identifier la correspondance la plus précise.

#### 4. Évaluation
- Mesurer la performance en calculant le taux de correspondance correcte.

## **Installation**
Pour exécuter le projet localement, suivez ces étapes :
1. Installez Python depuis [python.org](https://www.python.org/downloads/).
2. Installez Jupyter Notebook en exécutant la commande suivante :  
   *pip install notebook*
3. Naviguez dans le dossier du projet et ouvrez le fichier .ipynb avec Jupyter Notebook
4. Installez les dépendances requises en exécutant le fichier requirements.txt

*Nous accueillons les retours et contributions de la communauté ! Si vous rencontrez des problèmes ou avez des suggestions, veuillez nous contacter directement*.

### **Project Objective**
---
The goal of this project is to develop a visual search model capable of identifying the exact reference of a product from a photo. By leveraging the visual features of objects, the model compares a test image with available reference images and returns the most accurate match.

## **Collaborators**

- [@elbarhichi](https://github.com/elbarhichi)  
- [@Nancy-222](https://github.com/Nancy-222)  
- [@yuxianzuo](https://github.com/yuxianzuo)  
- [@IMeziany](https://github.com/IMeziany)
- [@yousrayk](https://github.com/yousrayk)


### **Data**
---
- **DAM Folder**: Contains 2,766 reference images (256x256 pixels), with each file named after the product's MMC code, as listed in `product_list.csv`.
- **Test Image Folder (`test_image_headmind`)**: Includes 80 test images of varying sizes. The products in these images are also available in the DAM folder.
- **CSV File (`product_list.csv`)**: Lists the MMC codes of the products along with the Product_BusinessUnitDesc specifying the class of the item (Bags, Shoes, etc.).

### **Methodology**
---
#### 1. Image Preprocessing
- **Resizing**: Standardize image dimensions for consistent analysis.
- **Normalization**: Normalize pixel values to enhance feature extraction and comparison.
- **Background Removal**: Since some test images have distracted backgrounds or multiple products, apply object detection or segmentation techniques (e.g., **Mask R-CNN** or **GrabCut**) to isolate the main object and remove the background.

#### 2. Feature Extraction
- Utilize advanced computer vision techniques:
  - **Traditional Methods**: SIFT, ORB, etc.
  - **Modern Approaches**: Pretrained models like **ResNet** or **EfficientNet**.
- Store embeddings in a database (e.g., dictionary, SQLite, or FAISS).

#### 3. Product Type Prediction
- Use the `DAM/` images with their corresponding `Product_BusinessUnitDesc` labels to train a product type classification model.
- Evaluate the model’s performance using metrics like **accuracy** and **F1-score**.
- Pass each test image through the classifier to predict its product type.

#### 4. Similarity Search
- Based on the predicted product type, restrict the reference set to only images of that type.
- Use similarity metrics (e.g., **cosine similarity** or **Euclidean distance**) to compare the test image embedding with the filtered reference embeddings.
- Identify the reference image with the highest similarity score as the match.

#### 5. Evaluation
- Assess the model's accuracy by calculating the correct match rate.
- Can also use metrics like **Top-1 Accuracy** (correct match) and **Top-5 Accuracy** (if the correct match is among the top 5 most similar images).


## **Installation**
To run the project locally, follow these steps:

1. Install Python from [python.org](https://www.python.org/downloads/).
2. Install Jupyter Notebook by running the following command:
   *pip install notebook*
3. Navigate to the project folder and open the .ipynb file with Jupyter Notebook.
4. Install the required dependencies by running the requirements.txt file.

*We welcome feedback and contributions from the community! If you encounter any issues or have suggestions, please feel free to reach out directly.*
