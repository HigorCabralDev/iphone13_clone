# 📱 iPhone 13 Pro — Clone da página de produto

Projeto de estudo que recria a página de apresentação do iPhone 13 Pro usando **HTML, CSS e JavaScript puros**, sem frameworks.

## ✨ Funcionalidades

- **Seletor de cores:** ao clicar em uma das cores (Verde-alpino, Prateado, Dourado, Grafite e Azul-Sierra), a imagem do iPhone muda com um efeito suave de transição.
- **Cor selecionada em destaque:** a bolinha da cor ativa ganha um contorno azul.
- **Layout responsivo:** em telas de até 480px, o menu e os links do cabeçalho são simplificados e a imagem se ajusta à largura da tela.
- **Navbar e cabeçalho** inspirados no site da Apple, com botão "Comprar" e faixa de informações de pagamento.

## 🛠️ Tecnologias

- HTML5
- CSS3 (Flexbox, media queries, transições)
- JavaScript (manipulação do DOM e eventos)

## 📂 Estrutura

```
IPHONE13_CLONE/
├── index.html        # Estrutura da página
├── css/
│   └── style.css     # Estilos e responsividade
├── js/
│   └── scripts.js    # Lógica do seletor de cores
└── img/              # Imagens do iPhone em cada cor e logo
```

## 🚀 Como executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/HigorCabralDev/iphone13_clone.git
   ```
2. Abra o arquivo `IPHONE13_CLONE/index.html` no navegador.

Não é preciso instalar nada.

## 🧠 Como funciona o seletor de cores

Cada cor é um `<li>` cujo `id` tem o mesmo nome da imagem correspondente (`green` → `img/iphone_green.jpg`). Ao clicar, o JavaScript:

1. remove a classe `selected` de todas as cores;
2. adiciona `selected` na cor clicada;
3. troca o `src` da imagem para `img/iphone_${id}.jpg`;
4. aplica a classe `changing` por 200 ms para criar o efeito de transição.

## 📌 Aviso

Projeto feito apenas para fins de estudo. Não tem nenhuma ligação com a Apple. iPhone e a marca Apple pertencem à Apple Inc.

---

Feito por [Higor Cabral](https://github.com/HigorCabralDev).
