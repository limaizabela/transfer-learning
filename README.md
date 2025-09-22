# Treinamento de redes neurais com transfer learning 

Este desafio teve como objetivo praticar o que estudamos sobre  **Machine Learning**, **Inteligência Artificial** e **Modelos de Linguagem (LLMs)** no Bootcamp Baires Dev na plataforma DIO.

Foi aplicada a técnica  **Transfer Learning** para construir um classificador de imagens capaz de distinguir entre **gatos** e **cachorros**, utilizando redes neurais pré-treinadas e ajustando-as para o conjunto de dados proposto.

---


## 🎯 Objetivo

- Utilizar um modelo de rede neural pré-treinado (como VGG16, ResNet ou MobileNet)  
- Realizar fine-tuning para adaptar o modelo ao novo conjunto de imagens  
- Treinar e avaliar o desempenho do classificador  
- Testar o modelo com imagens reais e visualizar os resultados   

---

## 📂 Estrutura do Projeto
```
transfer-learning/
├── transfer_learning.py
├── modelo_transfer.h5
├── rico.jpg
└── README.md
```

---

## 🚀 Como Usar o Projeto

### Passo 1: Clone o Repositório

Para obter o código do projeto, use o comando `git clone` no seu terminal:

```bash
git clone [https://github.com/limaizabelato/transfer-learning.git](https://github.com/limaizabela/transferlearning.git)
```

Em seguida, navegue até a pasta específica do projeto:

```bash
cd desafios-bairesdev/desafio-transfer-learning
```

### Passo 2: Instale as Dependências

Este projeto requer bibliotecas específicas. Você pode instalá-las usando o `pip` :

```bash
pip install tensorflow matplotlib pillow
```

### Passo 3: Execute o Código

Para rodar o classificador e ver o resultado, execute o script principal:
```bash
python desafio_transfer_learning.py
```

---

## 🐶 Resultado do Modelo

A imagem abaixo foi utilizada como teste para o modelo treinado. O classificador aplicou Transfer Learning e retornou a seguinte previsão:

<p align="center">
  <img src="rico.jpg" alt="Imagem de teste: Rico" width="300"/>
</p>
<p align="center"><strong>Classificação prevista pelo modelo:</strong> Gato 🐾</p>

---

### 📋 Fontes

  * DIO — Desafio de Recomendação por Imagens
  * [GitHub @Cantalixto](https://github.com/Cantalixto/desafios-bairesdev/tree/main/sistema-recomendacao-imagens)

---
