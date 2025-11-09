# [NOME DO SEU PROJETO AQUI] - Sistema de Irrigação Inteligente & Diagnóstico Agrícola via IA
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/03b4feba-026a-402c-906f-e6c5f5174d04" />


> **Projeto apresentado no ENTEC - Universidade de Uberaba (26/10)**


## 🎯 Sobre o Projeto

Este projeto representa a evolução de um sistema de automação agrícola tradicional para um **Agente Inteligente de Monitoramento e Decisão**. Diferente de sistemas reativos que apenas irrigam quando o solo está seco, nossa solução utiliza **Inteligência Artificial** para prever necessidades e diagnosticar problemas antes que eles se tornem críticos.

O objetivo central é combater a escassez hídrica global através da **Agricultura de Precisão**, integrando IoT (Internet das Coisas) com algoritmos avançados de *Machine Learning* e Visão Computacional. O sistema não apenas "obedece" a sensores, ele "enxerga" a planta e "entende" o ambiente para tomar decisões autônomas e otimizadas.

## 🧠 O Diferencial: Inteligência Artificial Aplicada

Este é o núcleo inovador do projeto, movendo-se de regras fixas para sistemas auto-adaptativos. A IA atua em duas frentes principais:

### 1. Visão Computacional para Diagnóstico (CNNs)
Implementamos um modelo de *Deep Learning* baseado em **Redes Neurais Convolucionais (CNN)** para atuar como um "doutor das plantas".
- **Função:** Analisa imagens das folhas capturadas em tempo real.
- **Capacidade:** Identifica padrões visuais de doenças e deficiências nutricionais que passariam despercebidas a olho nu nos estágios iniciais.
- **Meta de Performance:** Acurácia superior a 80% na classificação (Saudável vs. Doente).
- **Impacto:** Transição de um modelo de cuidado reativo para **preventivo**.

### 2. Modelagem Preditiva de Irrigação
Superamos o simples "se/então" dos sensores de umidade. Utilizamos modelos de regressão (Machine Learning) para correlacionar múltiplas variáveis:
- **Inputs:** Umidade do solo, temperatura ambiente, umidade do ar, radiação solar (piranômetro) e histórico climático.
- **Output:** Predição da necessidade hídrica futura.
- **Inteligência:** O sistema aprende o padrão de consumo da planta ao longo do tempo, ajustando o *timing* e volume de água ideal para cada ciclo de crescimento.

## 🛠️ Tecnologias e Arquitetura

O projeto opera em uma arquitetura híbrida de *Edge Computing* (processamento local) e Nuvem.

* **Cérebro (AI & Processing):**
    * Python (Treinamento dos modelos).
    * OpenCV (Pré-processamento de imagens).
    * TensorFlow/Keras (Framework para as CNNs).
    * Algoritmos de Regressão Linear Múltipla.
* **Corpo (Hardware & IoT):**
    * ESP32 (Microcontrolador principal com WiFi/MQTT).
    * Câmera RGB 12MP (Olhos do sistema).
    * Sensores: DHT22 (ar), Capacitivo (solo), Piranômetro (radiação).
* **Comunicação:**
    * Protocolo MQTT para transmissão de dados em tempo real para a nuvem.

## 📊 Metodologia e Resultados Esperados

Nosso pipeline de desenvolvimento de IA foca em dados reais para gerar impacto real:

1.  **Coleta de Dados (Dataset Próprio):** Aquisição de no mínimo 500 imagens por classe (saudável/doente) sob iluminação controlada para treinamento robusto do modelo.
2.  **Treinamento e Validação:** Uso de *Cross-Validation* e otimização de hiperparâmetros (*Grid Search*) para garantir que a IA não apenas memorize, mas generalize o aprendizado para o campo.
3.  **Resultados Projetados:**
    * 💧 **Economia Hídrica:** Redução de >30% no consumo de água comparado a sistemas tradicionais.
    * 📈 **Precisão Preditiva:** Melhoria de 15% na previsão de consumo hídrico ao usar múltiplas variáveis ambientais.

## 🚀 Próximos Passos (Roadmap GenAI)

Alinhado com as tendências mais recentes de IA Generativa e Agentes, o futuro deste projeto inclui:

- [ ] **Integração com LLMs (Large Language Models):** Criar uma interface conversacional onde o agricultor pode "conversar" com sua plantação para obter *insights* rápidos. (Ex: *"Agente, qual a previsão de colheita baseada na saúde atual das plantas?"*).
- [ ] **Edge AI:** Otimizar os modelos (ex: TensorFlow Lite) para rodarem diretamente no ESP32, permitindo inferência offline.



---
*Este projeto foi desenvolvido como parte das atividades acadêmicas da Universidade de Uberaba, demonstrando a aplicação prática de conceitos complexos de IA na resolução de problemas reais do agronegócio brasileiro.*
