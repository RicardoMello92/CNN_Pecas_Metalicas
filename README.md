# Projeto Fine-Tuning de uma CNN para Classificação - Tópicos Contemporâneos

---

## Contexto e Objetivo
Este projeto tem como objetivo desenvolver um modelo de classificação de imagens utilizando **redes neurais convolucionais (CNNs)** para automatizar o processo de inspeção de defeitos em peças de fundição com base em um conjunto de dados do Kaggle. Atualmente, esse processo é realizado manualmente na indústria, o que é demorado e propenso a erros humanos, resultando em grandes perdas para as empresas.

O modelo de aprendizado profundo (deep learning) foi criado para classificar imagens em duas categorias principais:
- **Defeituoso** (Defective)
- **Ok**

## Conjunto de Dados

[link do Kaggle](https://www.kaggle.com/datasets/ravirajsinh45/real-life-industrial-dataset-of-casting-product)

O conjunto de dados, disponível no Kaggle, é composto por um total de 7.348 imagens de rotores de bombas submersíveis. As imagens são em escala de cinza e têm o tamanho de 300x300 pixels. O dataset já está dividido em pastas de treino e teste, com as seguintes quantidades:

- **Treino:**
  - def_front: 3.758 imagens
  - ok_front: 2.875 imagens
    
- **Teste:**
  - def_front: 453 imagens
  - ok_front: 262 imagens

## Metodologia
O notebook explora a aplicação de três abordagens de modelagem:
1.  **CNN Manual:** Um modelo de CNN simples, construído do zero para o problema.
2.  **Transfer Learning com ResNet50:** Utilização de uma rede pré-treinada (**ResNet50**), ajustando a rede para o problema de classificação de defeitos.
3.  **Transfer Learning com AlexNet:** Utilização de outra rede pré-treinada (**AlexNet**) para a mesma tarefa.

As imagens do conjunto de dados de treino foram aprimoradas artificialmente por meio de Data Augmentation, uma técnica que cria cópias modificadas das imagens para aumentar a diversidade do conjunto de dados. Já o conjunto de teste não teve aumento de dados aplicado.

A avaliação dos resultados foi feita utilizando Matrizes de Confusão

## Resultados
A avaliação final dos modelos no conjunto de teste resultou nas seguintes acurácias:

- **CNN Manual:** **86%**

||precision|recall|f1-score|support|
|---|----|----|----|---|
   def_front|       0.91|      0.85|      0.88|       453|
   ok_front|       0.77|      0.86|      0.82|       262|
   **accuracy**|       -    |     -      |     **0.86**|       715|
   **macro avg**|       **0.84**|      **0.86**|      **0.85**|       715|
**weighted avg**|       **0.86**|      **0.86**|      **0.86**|       715| 

<br>


- **Transfer Learning (ResNet50):** **96%**

||precision|recall|f1-score|support|
|---|----|----|----|---|
   def_front|       0.95|      0.99|      0.97|       453|
   ok_front|       0.98|      0.90|      0.94|       262|
   **accuracy**|       -    |     -      |     **0.96**|       715|
   **macro avg**|       **0.96**|      **0.95**|      **0.95**|       715|
**weighted avg**|       **0.96**|      **0.96**|      **0.96**|       715| 


<br>


- **Transfer Learning (AlexNet):** **90%**

||precision|recall|f1-score|support|
|---|----|----|----|---|
   def_front|       0.97|      0.88|      0.92|       453|
   ok_front|       0.82|      0.95|      0.88|       262|
   **accuracy**|       -    |     -      |     **0.90**|       715|
   **macro avg**|       **0.89**|      **0.91**|      **0.90**|       715|
**weighted avg**|       **0.91**|      **0.90**|      **0.90**|       715| 

## Conclusão
**A estratégia de utilizar Transfer Learning se mostrou eficiente. Os resultados obtidos demonstram que a estratégia de transfer learning com a arquitetura ResNet50 foi bastante eficaz, alcançando uma acurácia de 95% nos dados de validação.**
**Avaliando os demais resultados da ResNet50, vimos que um bom valor de f1-score para peças defeituosas mostrou que o código apresentou boa identificação de defeitos. Um ponto de comentário é o recall de 0.90 para peças OK, o que indica que o modelo pode classificar mais peças OK como peças defeituosas**

