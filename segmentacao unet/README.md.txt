# Segmentação Semântica com UNet

Projeto de segmentação semântica usando UNet treinada no dataset Oxford-IIIT Pet.

## Tecnologias utilizadas

- Python
- PyTorch
- segmentation-models-pytorch
- Oxford-IIIT Pet Dataset
- Android Studio
- PyTorch Mobile

## Funcionalidades do aplicativo

- Seleção de imagem da galeria
- Inferência do modelo no smartphone
- Exibição da máscara segmentada

## Modelo

O modelo utilizado foi uma UNet com encoder ResNet18, treinada em um subconjunto do dataset Oxford-IIIT Pet.

## Resultados

- IoU: coloque aqui seu valor
- Accuracy: coloque aqui seu valor

## Execução no Android

O arquivo `unet_mobile.pt` foi colocado na pasta `app/src/main/assets` do projeto Android. O aplicativo carrega o modelo, permite selecionar uma imagem e exibe a máscara segmentada.
