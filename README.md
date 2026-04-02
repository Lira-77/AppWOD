# 🏋️‍♂️ App WOD - Treinos Inteligentes

## 📌 Sobre o Projeto

O **App WOD** é uma aplicação web interativa desenvolvida em **HTML, CSS e JavaScript puro**, com o objetivo de auxiliar usuários na prática de treinos no estilo **CrossFit (WOD - Workout of the Day)**.

O sistema permite que o usuário:

* Crie uma conta e faça login
* Escolha objetivos de treino
* Receba treinos automáticos
* Execute o treino com timer
* Acompanhe seu progresso ao longo do tempo

---

## 🚀 Funcionalidades

### 🔐 Autenticação

* Cadastro de novos usuários
* Login com validação de senha
* Armazenamento local usando `localStorage`
* Persistência de dados (usuário continua salvo)

### 🎯 Escolha de Objetivo

O usuário pode selecionar entre:

* Emagrecimento
* Força
* Resistência

### 🧠 Geração de Treino

* Treinos pré-definidos baseados no objetivo
* Interface de carregamento simulando geração inteligente

### ⏱️ Execução do Treino

* Timer em tempo real
* Barra de progresso animada
* Botão de pausar/retomar funcional

### 🏁 Finalização

* Registro automático do treino
* Exibição de frase motivacional aleatória

### 📊 Perfil do Usuário

* Quantidade de treinos realizados por objetivo
* Tempo médio por treino
* Histórico salvo localmente

---

## 🛠️ Tecnologias Utilizadas

* **HTML5** → Estrutura da aplicação
* **CSS3** → Estilização e layout moderno
* **JavaScript (Vanilla)** → Lógica e interatividade
* **LocalStorage** → Persistência de dados no navegador

---

## 📂 Estrutura do Projeto

```
App-WOD/
│
├── index.html   # Arquivo principal contendo toda a aplicação
└── README.md    # Documentação do projeto
```

---

## ▶️ Como Executar

1. Baixe ou copie o código do projeto
2. Salve em um arquivo com nome `index.html`
3. Abra o arquivo em qualquer navegador moderno (Chrome, Edge, etc.)

✔️ Não é necessário instalar nada!

---

## 🧪 Como Usar

1. **Cadastre-se**

   * Clique em "Cadastrar"
   * Informe usuário e senha

2. **Faça Login**

   * Insira seus dados

3. **Escolha um objetivo**

   * Emagrecer, Força ou Resistência

4. **Execute o treino**

   * Clique em "Iniciar"
   * Use pausar/retomar se necessário

5. **Finalize**

   * Veja sua mensagem motivacional 💪

6. **Acompanhe seu progresso**

   * Clique em "Ver progresso"

---

## 💾 Armazenamento de Dados

Todos os dados são armazenados no navegador utilizando:

```js
localStorage
```

Estrutura dos dados:

```json
{
  "password": "123",
  "stats": {
    "emagrecer": { "count": 0, "totalTime": 0 },
    "forca": { "count": 0, "totalTime": 0 },
    "resistencia": { "count": 0, "totalTime": 0 }
  }
}
```

---

## ⚠️ Limitações

* Não possui backend (dados ficam apenas no navegador)
* Não há criptografia de senha
* Treinos são fixos (não personalizados ainda)

---

## 🔮 Melhorias Futuras

* 🔐 Criptografia de senha
* ☁️ Integração com banco de dados (Firebase, API, etc.)
* 🤖 Treinos personalizados com base no desempenho
* 📱 Responsividade para mobile avançada
* 🎨 Melhorias visuais e animações
* 🏆 Sistema de conquistas
