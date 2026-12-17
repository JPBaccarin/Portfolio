---
title: "TrackerHub"
category: "App Desktop · Rastreadores"
date: "2026"
image: "/Portfolio/images/projects/trackerhublogo.png"
tech:
  [
    "Rust",
    "Tauri 2",
    "WebView2",
    "Serial (serialport)",
    "WebSocket",
    "JavaScript",
    "JSON",
    "XML",
  ]
description: "Configurador desktop multi-rastreador para Jimi VL03, Suntech e G109, com comunicação serial, biblioteca de perfis e envio em lote."
---

> **Desenvolvedor**

O **TrackerHub** é um aplicativo desktop em Rust + Tauri para configurar rastreadores veiculares de diferentes fabricantes a partir de uma única ferramenta. Ele une a interface web ao hardware: o backend Rust abre a porta serial, transporta os bytes e mantém o canal de comunicação, enquanto a UI monta os comandos, exibe status e registra o tráfego TX/RX para diagnóstico.

---

### 🚀 Funcionalidades Principais

- **Multi-modelo:** suporte a Jimi VL03 (COM14), Suntech (340UR / ST8310UM) e G109 em fluxos separados, sem misturar os protocolos de cada fabricante.
- **Comunicação serial integrada:** conexão/desconexão, seleção de porta e baud rate, terminal de comandos com histórico TX/RX (pausar, limpar e copiar).
- **Biblioteca de perfis:** perfis VL03 em JSON próprio, perfis Suntech `.profile` e perfis G109 em JSON canônico versionado (`.trackerhub.json`), com conversão bidirecional para o XML nativo do configurador ELC.
- **Editor de perfil ST8310UM:** edição estruturada dos 183 campos simples do modelo (de um metadado com 26 grupos e 318 campos), com prévia das linhas alteradas e salvamento como cópia — preservando campos desconhecidos e o arquivo original.
- **Envio em lote:** aplicação seriada de perfis salvos nos dispositivos, com o comportamento serial de cada modelo isolado em sua própria camada.

---

### 🛠️ Stack Técnica

| Camada                         | Tecnologias                                        |
| ------------------------------ | -------------------------------------------------- |
| **Desktop**                    | Rust, Tauri 2, WebView2 (tao/wry)                  |
| **Comunicação com o aparelho** | serialport, WebSocket local (tungstenite)          |
| **Interface**                  | HTML, JavaScript (módulos por modelo/protocolo)    |
| **Perfis**                     | JSON versionado, XML (ELC), `.profile` (Suntech)   |

---

### 💡 Desafios Técnicos

1. **Protocolos heterogêneos:** cada fabricante usa sintaxe, enums e confirmações próprias. A solução foi isolar um módulo de protocolo por modelo, transportando bytes apenas no backend — nada de comando inventado: campo sem setter confirmado fica indisponível na UI, em vez de ser enviado por suposição.
2. **Conversão sem perda:** a conversão XML ⇄ JSON do G109 preserva extensões e enumerações desconhecidas em vez de descartá-las silenciosamente, garantindo round-trip fiel do perfil.
3. **Edição segura de perfis legados:** no editor Suntech, a serialização substitui somente os tokens alterados pelo usuário, conservando ordem, linhas intocadas e conteúdo não mapeado — e sempre salvando como cópia revisável.

---

### 📺 Demonstração do Projeto

![TrackerHub - Interface de configuração e envio em lote](/Portfolio/images/projects/trackerhubdemo.png)

_Aplicativo desktop Windows. Código-fonte disponível no [GitHub](https://github.com/JPBaccarin/TrackerHub)._
