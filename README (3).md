# Entrega-II-da-Experi-ncia-Pr-tica-II-Estiliza-o-e-Leiautes
git remote add origin https://github.com/valdineiacordeiro246-png/Experi-ncia-Pr-tica-II-Estiliza-oe-Leiautes.git  git branch -M main  git push -u origin main
Entrega II — Estilização e Leiautes
Aluno(a): Valdineia Cordeiro Reinaldo
Objetivo da Atividade:
Desenvolver habilidades em CSS3 para criar interfaces visuais profissionais, responsivas e acessíveis, aplicando conceitos de leiautes modernos, sistemas de design e técnicas de estilização.
Principais Conteúdos:
•	Sistema de Design com variáveis CSS
•	Paleta de cores (mínimo 8 cores)
•	Tipografia hierárquica e sistema de espaçamento
•	Leiautes responsivos com Grid e Flexbox
•	Criação de 5 breakpoints responsivos
•	Menu principal com submenu e menu mobile
•	Cards, botões, formulários e componentes de feedback
•	Organização de pastas (HTML, CSS e imagens), CSS e imagens)
________________________________________
Estrutura de pastas
meu-projeto/
├─ index.html
├─ README.md
├─ .gitignore
├─ assets/
│  ├─ images/
│  │  ├─ logo.png
│  │  └─ projeto1.jpg
│  └─ fonts/
├─ css/
│  ├─ 00-variables.css
│  ├─ 01-base.css
│  ├─ 02-layout.css
│  ├─ 03-components.css
│  └─ 04-utils.css
├─ js/
│  ├─ main.js
│  └─ form-validation.js
________________________________________
Arquivos (copiar exatamente para cada arquivo)
index.html
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Plataforma ONG — Entrega II</title>
  <link rel="stylesheet" href="css/00-variables.css">
  <link rel="stylesheet" href="css/01-base.css">
  <link rel="stylesheet" href="css/02-layout.css">
  <link rel="stylesheet" href="css/03-components.css">
  <link rel="stylesheet" href="css/04-utils.css">
</head>
<body>
  <header class="site-header">
    <div class="container header-inner">
      <a class="logo" href="#"><img src="assets/images/logo.png" alt="Logo"></a>
      <nav class="main-nav" aria-label="Navegação principal">
        <button class="hamburger" aria-label="Abrir menu" aria-expanded="false">☰</button>
        <ul class="nav-list">
          <li><a href="#">Início</a></li>
          <li class="has-sub">
            <a href="#" aria-haspopup="true">Projetos ▾</a>
            <ul class="submenu" aria-label="Submenu projetos">
              <li><a href="#">Oficina Digital</a></li>
              <li><a href="#">Capacitação</a></li>
            </ul>
          </li>
          <li><a href="#">Voluntariado</a></li>
          <li><a href="#">Doações</a></li>
          <li><a href="#">Contato</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main class="container grid-layout">
    <section class="hero">
      <div class="hero-inner">
        <h1>Plataforma ONG</h1>
        <p class="lead">Conectando projetos, voluntários e doações para transformar comunidades.</p>
        <button class="btn primary">Saiba Mais</button>
      </div>
    </section>

    <section class="projects">
      <h2>Projetos</h2>
      <div class="cards">
        <article class="card">
          <img src="assets/images/projeto1.jpg" alt="Projeto 1">
          <h3>Oficina Digital</h3>
          <p>Meta: R$12.000 — 85% arrecadado</p>
          <div class="card-actions">
            <button class="btn">Ver Projeto</button>
            <span class="badge">Em destaque</span>
          </div>
        </article>

        <article class="card">
          <img src="assets/images/projeto1.jpg" alt="Projeto 2">
          <h3>Capacitação</h3>
          <p>Formação e inclusão digital para jovens</p>
          <div class="card-actions">
            <button class="btn">Ver Projeto</button>
            <span class="badge">Novo</span>
          </div>
        </article>

        <article class="card">
          <img src="assets/images/projeto1.jpg" alt="Projeto 3">
          <h3>Transparência</h3>
          <p>Relatórios e prestação de contas</p>
          <div class="card-actions">
            <button class="btn">Ver Projeto</button>
          </div>
        </article>
      </div>
    </section>

    <aside class="sidebar">
      <div class="card">
        <h4>Resumo rápido</h4>
        <p>Engajamento, doações e voluntários</p>
      </div>

      <div class="card">
        <h4>Contato Rápido</h4>
        <p>email@ong.org<br/>Telefone: (00) 0000-0000</p>
      </div>
    </aside>

    <section class="contact">
      <h2>Contato</h2>
      <form id="contactForm" novalidate>
        <label>Nome
          <input name="nome" required aria-required="true" />
        </label>

        <label>Email
          <input name="email" type="email" required aria-required="true" />
        </label>

        <label>Mensagem
          <textarea name="mensagem" required aria-required="true"></textarea>
        </label>

        <button type="submit" class="btn primary">Enviar</button>
      </form>
    </section>
  </main>

  <div id="toast" class="toast" aria-live="polite"></div>

  <script src="js/main.js"></script>
  <script src="js/form-validation.js"></script>
</body>
</html>
________________________________________
css/00-variables.css
:root{
  /* Paleta (mínimo 8 cores) */
  --color-primary-100: #E6F0FF;
  --color-primary-500: #1E66FF;
  --color-primary-900: #0031A6;

  --color-secondary-100: #FFF6E6;
  --color-secondary-500: #FFB74D;
  --color-secondary-900: #C46A00;

  --neutral-100: #FFFFFF;
  --neutral-200: #F5F6F7;
  --neutral-500: #9AA3AD;
  --neutral-900: #111827;

  --success: #16A34A;
  --danger: #DC2626;
  --info: #0EA5E9;
  --warning: #F59E0B;

  /* Tipografia (mín. 5 tamanhos) */
  --font-size-xxl: 34px;
  --font-size-xl: 28px;
  --font-size-lg: 20px;
  --font-size-md: 16px;
  --font-size-sm: 14px;

  /* Espaçamentos modulares */
  --space-8: 8px;
  --space-16: 16px;
  --space-24: 24px;
  --space-32: 32px;
  --space-48: 48px;
  --space-64: 64px;

  /* Grid */
  --container-width: 1200px;
}

html { font-family: Inter, system-ui, Arial, sans-serif; font-size: 16px; color: var(--neutral-900); }

/* Helpers */
.container{ max-width:var(--container-width); margin:0 auto; padding:0 var(--space-16); }
________________________________________
css/01-base.css
/* Reset mínimo */
*{ box-sizing: border-box; }
body{ margin:0; background:var(--neutral-100); color:var(--neutral-900); line-height:1.5; }
img{ max-width:100%; height:auto; display:block; }
h1,h2,h3,h4{ margin:0 0 var(--space-16) 0; }
a{ color:inherit; text-decoration:none; }

/* Tipografia */n
h1{ font-size:var(--font-size-xxl); }
h2{ font-size:var(--font-size-xl); }
h3{ font-size:var(--font-size-lg); }
.lead{ font-size:var(--font-size-lg); color:var(--neutral-500); }

/* Layout base */
header.site-header{ padding:var(--space-16) 0; background:var(--neutral-100); border-bottom:1px solid var(--neutral-200); }
.header-inner{ display:flex; align-items:center; justify-content:space-between; gap:var(--space-16); }

/* Forms base */
label{ display:block; margin-bottom:var(--space-8); }
input, textarea{ width:100%; padding: .6rem .8rem; border:1px solid var(--neutral-200); border-radius:8px; font-size:var(--font-size-md); }
textarea{ min-height:120px; }

/* Utilities base */
.hidden{ display:none !important; }
________________________________________
css/02-layout.css
/* Grid 12 colunas */
.grid-layout{
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  gap: var(--space-24);
  align-items:start;
  padding: var(--space-32) 0;
}

/* Áreas */
.hero{ grid-column: 1 / -1; background: linear-gradient(180deg, var(--color-primary-100), transparent); padding: var(--space-48); border-radius:12px; }
.projects{ grid-column: 1 / span 8; }
.sidebar{ grid-column: 9 / -1; }
.contact{ grid-column: 1 / -1; }

/* Cards grid */
.cards{ display:grid; grid-template-columns: repeat(3, 1fr); gap:var(--space-16); }

/* Breakpoints (>=5) */
@media (max-width:1200px){ /* large */ }
@media (max-width:992px){ /* medium */
  .grid-layout{ grid-template-columns: repeat(8, 1fr); }
  .projects{ grid-column:1/ span 8; }
  .sidebar{ grid-column:1/ -1; }
  .cards{ grid-template-columns: repeat(2, 1fr); }
}
@media (max-width:768px){ /* tablet */
  .grid-layout{ grid-template-columns: repeat(4, 1fr); }
  .projects{ grid-column:1/ -1; }
  .cards{ grid-template-columns: repeat(1, 1fr); }
}
@media (max-width:576px){ /* mobile */
  .grid-layout{ grid-template-columns: repeat(2, 1fr); padding: var(--space-16) 0; }
  .header-inner{ flex-direction:row; }
}
@media (max-width:360px){ /* xsmall */ }

/* Footer/others */
.container > .card{ margin-bottom: var(--space-16); }
________________________________________
css/03-components.css
/* NAV */
.main-nav .nav-list{ list-style:none; display:flex; gap:var(--space-16); align-items:center; margin:0; padding:0; }
.main-nav .has-sub{ position:relative; }
.submenu{ position:absolute; top:100%; left:0; display:none; background:var(--neutral-100); box-shadow:0 6px 18px rgba(0,0,0,.08); padding:var(--space-12); border-radius:8px; }
.has-sub:hover .submenu, .has-sub:focus-within .submenu{ display:block; }

/* HAMBURGER (mobile) */
.hamburger{ display:none; background:none; border:0; font-size:1.6rem; cursor:pointer; }
@media (max-width:768px){ .hamburger{ display:block; } .main-nav .nav-list{ display:none; } .main-nav.open .nav-list{ display:flex; flex-direction:column; gap:var(--space-8); background:var(--neutral-100); padding:var(--space-16); position:absolute; top:64px; right:16px; border:1px solid var(--neutral-200); border-radius:8px; }
}

/* Cards */
.card{ background:var(--neutral-100); border-radius:12px; box-shadow:0 6px 18px rgba(0,0,0,.06); padding:var(--space-16); }
.card img{ border-radius:8px; margin-bottom:var(--space-12); }
.card-actions{ display:flex; gap:var(--space-8); align-items:center; margin-top:var(--space-12); }

/* Buttons */
.btn{ padding: .6rem 1rem; border-radius:8px; border:0; cursor:pointer; font-size:var(--font-size-md); background:transparent; }
.btn.primary{ background:var(--color-primary-500); color:white; }
.btn:disabled{ opacity:.6; cursor:not-allowed; }
.btn:hover{ transform:translateY(-2px); transition:transform .15s ease; }

/* Form validation visual */
input:invalid, textarea:invalid{ outline:2px solid var(--danger); }
input:focus, textarea:focus{ outline:2px solid var(--color-primary-500); }

/* Badge / Tag */
.badge{ display:inline-block; padding:4px 8px; border-radius:999px; background:var(--color-secondary-100); font-size:var(--font-size-sm); }

/* Toast */
.toast{ position:fixed; bottom:var(--space-16); right:var(--space-16); min-width:200px; padding:var(--space-12); border-radius:8px; display:none; box-shadow:0 10px 30px rgba(0,0,0,.12); }
.toast.show{ display:block; }

/* Modal (estrutura mínima) */
.modal{ display:none; position:fixed; inset:0; align-items:center; justify-content:center; }
.modal.open{ display:flex; }
.modal .dialog{ background:var(--neutral-100); padding:var(--space-24); border-radius:12px; box-shadow:0 10px 30px rgba(0,0,0,.2); }
________________________________________
css/04-utils.css
/* Utilitários */
.mt-8{ margin-top:var(--space-8); }
.mt-16{ margin-top:var(--space-16); }
.text-center{ text-align:center; }
.sr-only{ position:absolute; width:1px; height:1px; padding:0; margin:-1px; overflow:hidden; clip:rect(0,0,0,0); white-space:nowrap; border:0; }

/* Responsividade de imagens */
.responsive-img{ width:100%; height:auto; display:block; }
________________________________________
js/main.js
document.addEventListener('DOMContentLoaded', () => {
  const nav = document.querySelector('.main-nav');
  const burger = document.querySelector('.hamburger');
  burger?.addEventListener('click', () => {
    const expanded = burger.getAttribute('aria-expanded') === 'true';
    burger.setAttribute('aria-expanded', String(!expanded));
    nav.classList.toggle('open');
  });

  // toasts simples
  window.showToast = (msg) => {
    const t = document.getElementById('toast');
    if(!t) return;
    t.textContent = msg;
    t.classList.add('show');
    setTimeout(()=> t.classList.remove('show'), 3000);
  };
});
________________________________________
js/form-validation.js
document.addEventListener('DOMContentLoaded', () => {
  const form = document.getElementById('contactForm');
  form?.addEventListener('submit', (e)=> {
    e.preventDefault();
    if (!form.checkValidity()) {
      form.reportValidity();
      showToast('Preencha os campos obrigatórios');
      return;
    }
    showToast('Formulário enviado com sucesso (simulado).');
    form.reset();
  });
});
________________________________________
README.md
# Plataforma ONG — Entrega II

Projeto com design system, grid 12 colunas, navegação responsiva, cards, formulários e componentes.

## Como visualizar
1. Clonar repo
2. Abrir `index.html` no navegador

## Estrutura principal
- index.html
- css/
- js/
- assets/images/


