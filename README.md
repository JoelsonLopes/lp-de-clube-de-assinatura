# 📚 Landing Page - Clube de Assinatura de Livros

<div align="center">
  <img src="./.github/img/image_01.png" alt="Preview da Landing Page" width="100%">
</div>

## 📖 Sobre o Projeto

Landing page desenvolvida como desafio prático da **Rocketseat** para um clube de assinatura de livros com tema literário/mágico. O projeto foca na criação de uma experiência visual imersiva com animações CSS, responsividade e efeitos interativos.

### 🎯 Objetivos do Desafio

- ✨ Implementar **CSS Animations** avançadas
- 📱 Criar design **responsivo** mobile-first
- 🎭 Aplicar **CSS Transitions** suaves
- 🔧 Utilizar **CSS Functions** modernas

## 🚀 Tecnologias Utilizadas

<div align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
</div>

### 🛠️ Recursos Técnicos

- **CSS Custom Properties** para gerenciamento de variáveis
- **CSS Nesting** para organização hierárquica
- **Flexbox & Grid** para layouts responsivos
- **CSS Animations & Keyframes** para efeitos visuais
- **Media Queries** para responsividade
- **Pseudo-elementos** para efeitos decorativos

## 🎨 Design System

### 🌈 Paleta de Cores

```css
:root {
  --pink-light: #c59dd2;
  --pink-base: #9547a5;
  --pink-dark: #7d298a;
  --blue-light: #73b6d2;
  --blue-base: #358bb9;
  --shape-background: #00050a;
  --text-title: #f8fbfb;
  --text-body: #e2e7e9;
}
```

### 📝 Tipografia

- **Primary**: Raleway (Google Fonts)
- **Secondary**: Syne (Google Fonts)

## 📱 Responsividade

<div align="center">
  <img src="./.github/img/image_02.png" alt="Versão Mobile" width="300">
  <img src="./.github/img/image_02_1.png" alt="Versão Desktop" width="600">
</div>

### 📐 Breakpoints

- **Mobile**: até 749px
- **Tablet**: 750px - 1023px
- **Desktop**: 1024px+

## ✨ Funcionalidades

### 🎭 Animações Implementadas

- **Hero Section**: Fade-in animado no carregamento
- **Navigation Button**: Transição com clip-path no hover
- **Background Effects**: Elementos blur com gradientes

### 🔧 Seções da Página

1. **Hero** - Apresentação principal com CTA
2. **Surprise** - Benefícios do livro surpresa mensal
3. **Monthly Kit** - Detalhes do kit mensal
4. **Pricing** - Planos de assinatura (Mensal, Semestral, Anual)
5. **Footer** - Links e redes sociais

## 🎯 Planos de Assinatura

| Plano         | Preço        | Benefícios                        |
| ------------- | ------------ | --------------------------------- |
| **Mensal**    | R$ 59,90/mês | Kit mensal + Brindes + Comunidade |
| **Semestral** | R$ 52,90/mês | Mensal + Membro Premium           |
| **Anual**     | R$ 48,90/mês | Semestral + Planner Anual         |

## 🚀 Como Executar

### Pré-requisitos

- Navegador web moderno
- Servidor local (opcional)

### 📦 Instalação

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/lp-clube-assinatura.git

# Entre no diretório
cd lp-clube-assinatura

# Abra o index.html no navegador ou use um servidor local
# Exemplo com Live Server (VS Code)
# Ou Python: python -m http.server 8000
```

## 📁 Estrutura do Projeto

```
├── assets/
│   ├── icons/          # Ícones SVG
│   └── images/         # Imagens do projeto
├── styles/
│   ├── global.css      # Estilos globais e variáveis
│   ├── utility.css     # Classes utilitárias
│   ├── hero.css        # Estilos da seção hero
│   ├── surprise.css    # Estilos da seção surprise
│   ├── month.css       # Estilos da seção monthly kit
│   ├── price.css       # Estilos da seção pricing
│   └── footer.css      # Estilos do footer
├── index.html          # Página principal
└── README.md           # Documentação
```

## 🎨 Screenshots

<div align="center">
  <h3>💻 Layout Responsivo</h3>
  <img src="./.github/img/image_03.png" alt="Layout Responsivo" width="100%">
</div>

## 🎯 Próximas Melhorias

- [ ] Implementar mais animações CSS
- [ ] Adicionar animações de scroll
- [ ] Criar micro-interações nos cards
- [ ] Otimizar performance das animações
- [ ] Adicionar tema claro/escuro

## 🤝 Contribuição

Contribuições são sempre bem-vindas! Para contribuir:

1. Faça um fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 👨‍💻 Autor

Desenvolvido com 💜 por **Joelson Lopes**

<div align="center">
  <a href="https://www.linkedin.com/in/joelsonlopes/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>
  <a href="https://github.com/JoelsonLopes">
    <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
  </a>
</div>

---

<div align="center">
  <p>💜 <strong>Feito com amor durante o desafio da Rocketseat</strong> 💜</p>
  <img src="https://rocketseat.com.br/icons/icon-48x48.png" alt="Rocketseat" width="32">
</div>
