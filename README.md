# ☁️ Previsão do Tempo (Weather App)

![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-brightgreen)
![API](https://img.shields.io/badge/API-OpenWeatherMap-orange)
![Framework](https://img.shields.io/badge/Style-TailwindCSS-blue)

Uma aplicação moderna de consulta meteorológica que fornece dados em tempo real sobre qualquer cidade do mundo. O projeto foca em manipulação de dados assíncronos e interface responsiva.

## 🚀 Funcionalidades

- **Busca por Cidade:** Consulta global de dados meteorológicos.
- **Informações Detalhadas:** Exibição de temperatura atual, máxima, mínima, umidade e velocidade do vento.
- **Ícones Dinâmicos:** Altera a imagem de exibição de acordo com a condição climática retornada pela API.
- **Formatação de Dados:** Uso de funções matemáticas para arredondar temperaturas e tradução automática para Português (PT-BR).

## 🛠️ Tecnologias Utilizadas

- **JavaScript (ES6+):** Uso intenso de `async/await` e `fetch` para integração de dados.
- **Tailwind CSS:** Utilizado para criar um layout moderno com gradientes e cards customizados.
- **OpenWeatherMap API:** Fonte de dados em tempo real.
- **Font Awesome:** Ícones vetoriais para melhor acessibilidade visual.

## 🧠 Desafios Técnicos Resolvidos

Neste projeto, apliquei conceitos fundamentais de desenvolvimento web:

1. **Requisições Assíncronas:** Implementação de chamadas `fetch` para buscar dados de um servidor externo sem recarregar a página.
2. **Template Strings & Concatenação:** Construção dinâmica de URLs de ícones e mensagens de texto.
3. **Tratamento de Dados:** Filtro das informações relevantes dentro do objeto JSON retornado pela API para popular os elementos específicos do DOM.

## 📦 Como Instalar e Rodar

1. Clone o projeto:
   ```bash
   git clone [https://github.com/Tecas33/weather-app.git](https://github.com/Tecas33/weather-app.git)
