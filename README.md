# 🎥 Automation System - Estoicismo Videos

Este projeto é um sistema automatizado para criação e publicação de vídeos (longos e shorts) em plataformas como **YouTube** e **Instagram**, no nicho de **Estoicismo**.

---

## 🚀 Funcionalidades
- Geração de roteiros usando IA (LLM)
- Geração de imagens (thumbnails, backgrounds)
- Geração de voz (TTS)
- Montagem de vídeo automatizada (ffmpeg)
- Publicação em YouTube / Instagram

---

## 📦 Estrutura do projeto
SistemasVideosAuto/
┣ src/
┃ ┣ api/ # Endpoints HTTP
┃ ┣ services/ # Serviços (LLM, TTS, Imagens, Vídeo, Uploads)
┃ ┣ workers/ # Workers para processamento assíncrono
┃ ┗ index.ts # Ponto de entrada do servidor
┣ .env.example # Exemplo de variáveis de ambiente
┣ docker-compose.yml
┣ Dockerfile
┣ package.json
┗ tsconfig.json