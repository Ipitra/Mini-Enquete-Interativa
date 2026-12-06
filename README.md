# 📊 Mini Enquete Interativa (`Mini-Enquete-Interativa-main`)

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen?style=for-the-badge)

Uma aplicação web interativa desenvolvida em **Python (Flask)** com frontend em HTML e CSS para a criação, votação e visualização de resultados de enquetes em tempo real.

---

## 🎯 Qual problema resolve?
Coletar opiniões rápidas ou realizar votações simples na web muitas vezes envolve ferramentas complexas ou excesso de configurações. Este projeto resolve essa necessidade ao oferecer uma interface web direta, leve e responsiva onde os utilizadores podem participar em enquetes e acompanhar as escolhas de forma imediata.

---

## 🚀 Funcionalidades

* **Votação Interativa:** Interface intuitiva (`poll.html`) que permite selecionar opções e submeter votos com facilidade.
* **Backend Leve em Flask:** Servidor estruturado em Python (`app.py`) para gerenciar rotas, processar respostas e renderizar páginas dinamicamente.
* **Estilização Personalizada:** Folha de estilos dedicada (`style.css`) garantindo uma experiência visual limpa e organizada.
* **Recursos Visuais:** Inclui pré-visualização da aplicação (`preview-mini-enquete-interativa.png`) na pasta de assets estáticos.

---

## 📂 Estrutura do Repositório

* `Mini-Enquete-Interativa-main/`
  * `app.py` — Aplicação principal em Flask com as rotas e lógica do servidor
  * `templates/` — Templates HTML renderizados pelo Flask
    * `poll.html` — Página principal da enquete interativa
  * `static/` — Arquivos estáticos (CSS e imagens)
    * `css/style.css` — Estilização da interface
    * `assets/images/preview-mini-enquete-interativa.png` — Imagem de pré-visualização do projeto
  * `LICENSE` — Licença de uso e distribuição
  * `README.md` — Documentação do repositório[cite: 14]

---

## 🛠️ Como Usar

### Pré-requisitos
* Ter o **Python** (versão 3.x) e o **Flask** instalados na sua máquina.

### Passo a passo

1. Descompacte o arquivo do projeto (`3113.zip`).
2. Abra o terminal na pasta raiz `Mini-Enquete-Interativa-main/`.
3. Certifique-se de ter o Flask instalado:
   ```bash
   pip install flask
