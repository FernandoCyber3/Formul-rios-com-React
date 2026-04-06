# 📋 Formulários com React

Projeto focado em dominar o gerenciamento de formulários em React, abordando inputs controlados e não controlados, validação de dados e integração com bibliotecas modernas como React Hook Form e Yup.
<img width="1316" height="592" alt="image" src="https://github.com/user-attachments/assets/51584000-a772-42be-99c2-decd2b54b389" />

---

## 🛠️ Tecnologias Utilizadas

![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React Hook Form](https://img.shields.io/badge/React_Hook_Form-EC5990?style=for-the-badge&logo=reacthookform&logoColor=white)
![Yup](https://img.shields.io/badge/Yup-00ADD8?style=for-the-badge&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)

---

## ✨ Funcionalidades

- 📝 **Inputs Controlados e Não Controlados** — gerenciamento de estado com `useState` e `onChange`
- 🚫 **Prevenção de Recarregamento** — uso do `preventDefault()` no `onSubmit`
- 🎛️ **React Hook Form** — gerenciamento eficiente de formulários sem estados manuais
- 📅 **Inputs de Data e Select** — com `Controller` e `defaultValue`
- ✅ **Validação com Yup** — schema de validação com exibição de erros ao usuário

---

## 📦 Instalação e Execução

### Pré-requisitos
- Node.js v18+

### Passo a Passo

**1. Clone o repositório:**
```bash
git clone https://github.com/FernandoCyber3/Formul-rios-com-React.git
cd Formulorios-com-React
```

**2. Instale as dependências:**
```bash
npm install
```

**3. Inicie o servidor de desenvolvimento:**
```bash
npm run dev
```

> A aplicação estará disponível em: http://localhost:5173

---

## 📚 Conceitos Abordados

### 🎛️ React Hook Form + Controller
Gerenciamento de formulários sem estados manuais, utilizando `useForm`, `control` e `handleSubmit`:
```tsx
const { control, handleSubmit } = useForm()
```

### ✅ Validação com Yup
Schema de validação para garantir que os campos obrigatórios sejam preenchidos corretamente, com exibição de mensagens de erro na interface.

### 📅 Inputs de Data e Select
Integração de inputs especiais com o `Controller` do React Hook Form, com suporte a `defaultValue` para valores iniciais.
