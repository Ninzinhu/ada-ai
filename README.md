# Ada Assistant

Projeto de assistente pessoal local com IA (Ollama), indexação de PDFs/textos/links em Rust, interface gráfica animada (Tauri), reconhecimento e síntese de voz, overlay e modo sleep.

## Estrutura Inicial

- **src-tauri/**: Backend Rust (indexação, integração IA, voz)
- **src/**: Frontend JS/TS (GUI, animação, overlay)
- **data/**: PDFs, textos, links
- **models/**: Modelos IA/TTS/STT

## Funcionalidades
- Integração com Ollama via API local
- Indexação eficiente de documentos/textos/links
- Interface animada sobreposta (overlay)
- Comando de voz (STT) e resposta falada (TTS)
- Modo sleep automático

## Como rodar
1. Instale dependências do Tauri e Rust
2. Instale o Ollama e baixe o modelo desejado
3. Rode o projeto via Tauri

---

Este README será atualizado conforme o desenvolvimento avança.