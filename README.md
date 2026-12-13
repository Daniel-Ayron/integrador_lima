# 🎩 Ayron Tailoring — E-commerce de Alfaiataria Masculina

![Status](https://img.shields.io/badge/Status-Concluído%20(Acadêmico)-success)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![WCAG](https://img.shields.io/badge/Acessibilidade-WCAG%202.1%20AA-blue)

## 📖 Sobre o Projeto

O **Ayron Tailoring** é um protótipo de vitrine virtual (e-commerce) voltado para o segmento de alfaiataria masculina clássica. 

Este projeto foi desenvolvido como atividade prática da disciplina de **Linguagem de Marcação (LIMA)** no **SENAI**. O foco principal da entrega não foi construir uma loja 100% funcional (com carrinho de compras dinâmico, integrações via JavaScript ou banco de dados/back-end), mas sim consolidar os fundamentos do desenvolvimento front-end estático por meio do enfrentamento de desafios reais de layout e pesquisa técnica.

### 🎯 Objetivos de Aprendizagem
* **HTML5 Semântico:** Uso criterioso de tags estruturais (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<dl>`, `<footer>`) para garantir significado ao conteúdo e otimizar a leitura por tecnologias assistivas.
* **CSS3 Organizado e Escalável:** Padronização de estilos utilizando variáveis globais (`:root`), organização modular por seções, CSS Grid e Flexbox para alinhamento preciso dos elementos.
* **Acessibilidade Web (WCAG 2.1 Nível AA):** Aplicação de boas práticas como contraste mínimo adequado entre texto e fundo, textos alternativos descritivos em imagens (`alt`) e indicadores visuais de foco (`:focus-visible`) para navegação por teclado.

---

## 🗂️ Estrutura do Projeto

```text
ayron-tailoring/
├── assets/
│   ├── colecao/        # Imagens dos produtos da página Coleção AT
│   ├── logo/           # Logotipo da marca em SVG
│   ├── ternos/         # Imagens dos produtos da página Ternos
│   └── ...             # Imagens de fundo e banners
├── index.html          # Página inicial (Apresentação e Missão da marca)
├── colecao.html        # Vitrine geral da Coleção AT (12 produtos)
├── ternos.html         # Catálogo específico de Ternos Sob Medida (8 produtos)
├── style.css           # Folha de estilos principal e variáveis
└── README.md           # Documentação do projeto
```

---

## 🚀 Manual de Uso (Como executar localmente)

Por ser um projeto construído exclusivamente com HTML e CSS estáticos, não há necessidade de instalar dependências ou configurar servidores complexos. Siga os passos abaixo para visualizar o projeto na sua máquina:

### 1. Clonando o repositório
Abra o terminal (Git Bash, PowerShell ou Terminal do VS Code) e execute o comando abaixo para baixar os arquivos:

```bash
git clone https://github.com/Daniel-Ayron/integrador_lima.git
```

Em seguida, acesse a pasta do projeto:

```bash
cd integrador_lima
```

### 2. Visualizando o projeto

Você pode abrir o projeto de duas maneiras:

* **Opção A — Usando o Live Server no VS Code (Recomendado):**
  1. Abra a pasta do projeto no **Visual Studio Code**.
  2. Caso ainda não tenha, instale a extensão **Live Server** (de *Ritwick Dey*).
  3. Clique com o botão direito sobre o arquivo `index.html` e selecione **"Open with Live Server"** (ou clique em *"Go Live"* no canto inferior direito do editor).
  4. O navegador abrirá automaticamente em um servidor local (geralmente `http://127.0.0.1:5500/`), garantindo que todos os caminhos de links e imagens funcionem perfeitamente.

* **Opção B — Abrindo diretamente no navegador:**
  1. Navegue até a pasta onde o repositório foi clonado pelo explorador de arquivos do seu sistema operacional.
  2. Dê um duplo clique no arquivo `index.html` (ou clique com o botão direito > *Abrir com* > seu navegador de preferência, como Chrome, Edge ou Firefox).

---

## ⚠️ Aviso Legal e Créditos de Imagens

* **Caráter Acadêmico:** A marca **Ayron Tailoring**, bem como o CNPJ, endereço, valores e descrições comerciais presentes nas páginas, são **fictícios** e foram criados exclusivamente para fins educacionais no curso do SENAI.
* **Direitos de Imagem:** As fotografias utilizadas nas vitrines e planos de fundo foram obtidas majoritariamente em bancos de imagens gratuitos e plataformas de referência visual, como **Unsplash** e **Pinterest**, sem qualquer finalidade comercial ou lucrativa.
