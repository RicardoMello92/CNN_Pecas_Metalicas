# CNN_Pecas_Metalicas

O conteúdo do arquivo já está no formato Markdown. Você pode copiar e colar diretamente no README do seu repositório no GitHub.

---

# Projeto Fine-Tuning de uma CNN para Classificação - Tópicos Contemporâneos

---

## Contexto e Objetivo
Este projeto tem como objetivo desenvolver um modelo de classificação de imagens utilizando **redes neurais convolucionais (CNNs)** para automatizar o processo de inspeção de defeitos em peças de fundição. Atualmente, esse processo é realizado manualmente na indústria, o que é demorado e propenso a erros humanos, resultando em grandes perdas para as empresas.

O modelo de aprendizado profundo (deep learning) foi criado para classificar imagens em duas categorias principais:
- **Defeituoso** (Defective)
- **Ok**

## Conjunto de Dados
O conjunto de dados, disponível no Kaggle, é composto por um total de **7.348 imagens** de rotores de bombas submersíveis. As imagens são em escala de cinza e têm o tamanho de 300x300 pixels. O dataset já está dividido em pastas de treino e teste, com as seguintes quantidades:

- **Treino:**
  - def_front: 3.758 imagens
  - ok_front: 2.875 imagens
- **Teste:**
  - def_front: 453 imagens
  - ok_front: 262 imagens

## Metodologia
O notebook explora a aplicação de três abordagens de modelagem:
1.  **CNN Manual:** Um modelo de CNN simples, construído do zero para o problema.
2.  **Transfer Learning com ResNet50:** Utilização de uma rede pré-treinada (**ResNet50**), ajustando-a para o problema de classificação de defeitos.
3.  **Transfer Learning com AlexNet:** Utilização de outra rede pré-treinada (**AlexNet**) para a mesma tarefa.

As imagens do conjunto de dados de treino foram aprimoradas artificialmente por meio de **Data Augmentation**, uma técnica que cria cópias modificadas das imagens para aumentar a diversidade do conjunto de dados. Já o conjunto de teste não teve aumento de dados aplicado.

## Resultados
A avaliação final dos modelos no conjunto de teste resultou nas seguintes acurácias:

- **CNN Manual:** **86%**
- **Transfer Learning (ResNet50):** **96%**
- **Transfer Learning (AlexNet):** **90%**

## Conclusão
A estratégia de **Transfer Learning** demonstrou ser mais eficaz do que a construção de uma CNN manual, com um desempenho notavelmente superior. Dentre as arquiteturas pré-treinadas testadas, a **ResNet50** alcançou a melhor acurácia.

