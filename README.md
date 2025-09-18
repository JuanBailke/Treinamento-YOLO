# Projeto de Detecção de Objetos com YOLO

Este projeto demonstra o processo completo de treinamento e aplicação de uma rede neural YOLO (You Only Look Once) para detecção de objetos em tempo real. O objetivo é configurar um ambiente de visão computacional, treinar um modelo com um dataset personalizado e utilizar o modelo treinado para fazer previsões em novas imagens e vídeos.

Diferente das abordagens clássicas que utilizam o framework Darknet, este projeto adota a moderna e eficiente biblioteca Ultralytics, que implementa o YOLOv8 em PyTorch, facilitando a instalação, o treinamento e a inferência.

## 🚀 Tecnologias Utilizadas

- Python 3.8+
- PyTorch: Framework de deep learning.
- Ultralytics YOLOv8: Implementação estado-da-arte do YOLO, utilizada para treinamento e inferência.
- Roboflow Universe / COCO128: Fonte do dataset pré-rotulado para agilizar o processo de desenvolvimento e focar no ciclo de treinamento.

## 📂 Estrutura do Projeto

O projeto está organizado da seguinte forma:

```
/Treinamento-YOLO/
│
├── datasets/             # Pasta contendo os datasets (imagens e rótulos)
│   ├── coco128/
│   └── images/
│
├── runs/                 # Pasta onde os resultados são salvos automaticamente
│   └── detect/           
│       ├── predict/      # Resultados das predições (imagens e vídeos com detecções)
│       └── train/        # Resultados dos treinamentos (modelos .pt e gráficos)
├── coco128.yaml          # Arquivo de configuração para o dataset de exemplo
├── meu_dataset.yaml      # (Exemplo) Arquivo de configuração para seu dataset personalizado
└── README.md             # Este arquivo
```

## 🛠️ Configuração do Ambiente

Siga os passos abaixo para configurar o ambiente e executar o projeto.

1. Crie um Ambiente Virtual (Recomendado)
```bash
python -m venv .venv
source .venv/bin/activate  # No Linux/macOS
.\.venv\Scripts\activate   # No Windows
```
2. Instale as Dependências

A única dependência principal é a biblioteca ```ultralytics```, que cuida do resto.
```bash
pip install ultralytics
```
## 📊 Dataset
Para este projeto, foi utilizado um dataset pré-rotulado para demonstrar o fluxo de trabalho de treinamento sem a necessidade de rotulação manual. O processo é o mesmo para qualquer dataset no formato YOLO.

O dataset de exemplo ```coco128``` foi usado para o teste inicial, e um dataset personalizado (ex: Detecção de Capacetes) do Roboflow Universe foi utilizado para o treinamento final com classes customizadas.

O arquivo de configuração do dataset (ex: ```meu_dataset.yaml```) informa ao YOLO onde encontrar as imagens e quais são os nomes das classes.

## 🧠 Treinamento (Transfer Learning)
O treinamento foi realizado utilizando Transfer Learning. Iniciamos com o modelo ```yolov8n.pt```, que já foi pré-treinado no massivo dataset COCO, e o especializamos para reconhecer as classes do nosso dataset customizado.

O comando para iniciar o treinamento é:
``` bash
# Exemplo de comando de treinamento
yolo train data=meu_dataset.yaml model=yolov8n.pt epochs=50 imgsz=640
```

- ```data```: Aponta para o arquivo de configuração do dataset.
- ```model```: Especifica o modelo base para o Transfer Learning.
- ```epochs```: Número de ciclos de treinamento.
- ```imgsz```: Tamanho das imagens de entrada.

Os resultados, incluindo o modelo treinado (```best.pt```), são salvos em ```runs/train/exp/```.

## 🎯 Inferência (Usando o Modelo Treinado)
Após o treinamento, o modelo salvo em ```runs/train/exp/weights/best.pt``` pode ser usado para detectar objetos em novas mídias.

O comando para fazer previsões é:
```bash
# Exemplo de comando de predição
yolo predict model="runs/train/exp/weights/best.pt" source="caminho/para/imagem_ou_video.jpg"
```

- ```model```: Aponta para o nosso modelo treinado.
- ```source```: Pode ser o caminho para uma imagem, um vídeo, uma URL ou 0 para usar a webcam.

Os resultados da predição são salvos em ```runs/detect/predict/```.

## ✅ Resultados

Abaixo está um exemplo de detecção realizada com o modelo treinado. O modelo foi capaz de identificar com sucesso as classes personalizadas em imagens que não foram vistas durante o treinamento.

![000000535608.jpg](runs/detect/predict/000000535608.jpg)

As métricas de performance, como a precisão média (mAP), podem ser encontradas nos gráficos gerados na pasta de treinamento (runs/detect/train7/results.png).

![results.png](runs/detect/train7/results.png)