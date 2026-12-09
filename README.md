# Bot reconocedor de imagenes Discord

## Descripción

Este proyecto es un bot de Discord desarrollado en Python que utiliza inteligencia artificial para reconocer imágenes y mostrar su nivel de confianza

El modelo fue entrenado con Google Teachable Machine

## Funciones

- Reconocimiento de imágenes
- Clasificación mediante inteligencia artificial
- Visualización del nivel de confianza
- Interacción mediante comandos de Discord

## Comandos

| Comando | Función |
| --- | --- |
| $hello | El bot saluda al usuario. |
| $check | Analiza una imagen adjunta. |

## Tecnologías utilizadas

- Python
- Discord.py
- Keras
- NumPy
- Pillow
- Google Teachable Machine
- Google Colab

## Funcionamiento

El usuario envía una imagen utilizando el comando `$check`. El bot guarda la imagen, la prepara para el modelo y devuelve la categoría detectada junto con su nivel de confianza.

## Archivos

- `bot_ia.py`: código del bot.
- `Bot_IA.ipynb`: cuaderno de Google Colab.

Para ejecutar el proyecto se necesitan los archivos del modelo entrenado y un token de Discord configurado de forma segura.

## Autor

Juan Camilo Pontón

Proyecto desarrollado durante el curso Python Pro de Kodland.
