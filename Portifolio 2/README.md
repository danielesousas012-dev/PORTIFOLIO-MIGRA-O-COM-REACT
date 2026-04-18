# Portfólio React

Portfólio pessoal de Daniele Sousa migrado para React com componentes e renderização dinâmica.

## 🚀 Características

- ✅ Componentização com React
- ✅ Renderização dinâmica de projetos via array
- ✅ Design responsivo
- ✅ Animações suaves
- ✅ Menu mobile
- ✅ Formulário de contato interativo

## 📦 Componentes

- **Header**: Navegação e menu mobile
- **Hero**: Seção de apresentação
- **About**: Seção sobre mim
- **Projects**: Renderização dinâmica dos projetos
- **Contact**: Seção de contato
- **Footer**: Rodapé

## 🛠️ Tecnologias

- React 18.2.0
- CSS3 com variáveis de cor
- Font Awesome Icons
- Google Fonts (Cormorant Garamond, DM Sans)

## 📋 Como Usar Localmente

### 1. Instalar Dependências
```bash
npm install
```

### 2. Executar em Desenvolvimento
```bash
npm start
```
Abre [http://localhost:3000](http://localhost:3000) no navegador.

### 3. Build para Produção
```bash
npm run build
```

## 🌐 Deploy no Vercel

### Opção 1: Usando Git (Recomendado)

1. **Conectar Repositório Git:**
   ```bash
   git remote add origin https://github.com/SEU_USERNAME/portfolio-react.git
   git branch -M main
   git push -u origin main
   ```

2. **Deploy no Vercel:**
   - Acesse [vercel.com](https://vercel.com)
   - Clique em "New Project"
   - Selecione o repositório GitHub
   - Vercel detectará automaticamente que é um projeto React
   - Clique em "Deploy"

### Opção 2: Usando Vercel CLI

1. **Instalar Vercel CLI:**
   ```bash
   npm i -g vercel
   ```

2. **Fazer Deploy:**
   ```bash
   vercel
   ```

3. **Seguir as instruções no terminal**

## 📊 Estrutura do Projeto

```
portfolio-react/
├── public/
│   ├── index.html
│   └── favicon.ico
├── src/
│   ├── components/
│   │   ├── Header.js
│   │   ├── Hero.js
│   │   ├── About.js
│   │   ├── Projects.js
│   │   ├── Contact.js
│   │   └── Footer.js
│   ├── App.js
│   ├── App.css
│   ├── index.js
│   └── index.css
├── package.json
├── vercel.json
└── .gitignore
```

## 📝 Dados Dinâmicos

Os projetos são renderizados dinamicamente a partir de um array de objetos no componente `Projects.js`:

```javascript
const projects = [
  {
    name: "Nome do Projeto",
    description: "Descrição...",
    tag: "Categoria",
    tech: ["Tecnologia1", "Tecnologia2"],
    emoji: "🎉",
    color: "#XXXXXX",
    link: "#"
  },
  // ...
];
```

## 🔧 Variáveis de Ambiente

Crie um arquivo `.env.local` (não será versionado) com as variáveis necessárias:

```env
REACT_APP_NAME=Portfolio React
REACT_APP_VERSION=0.1.0
```

## 📞 Contato

- Email: danielesousa@exemplo.com
- Telefone: +55 (86) 99999-9999
- LinkedIn: [perfil]
- GitHub: [perfil]
- Instagram: [perfil]

## 📄 Licença

© 2026 Daniele Sousa. Todos os direitos reservados.