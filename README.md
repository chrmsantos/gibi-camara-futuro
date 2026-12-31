# Câmara do Futuro — Santa Bárbara d'Oeste

Gibi interativo em formato web, criado para a Câmara Municipal de Santa Bárbara d'Oeste.

## 🌐 Acesse o site

**https://chrmsantos.github.io/gibi-camara-futuro/**

Publicado via GitHub Pages. Funciona em navegadores de celular, tablet e desktop.

## Sobre o projeto

O projeto transforma um gibi em PDF (`gibi_estatico.pdf`) em uma experiência de leitura interativa em uma única página HTML. Um script em Python converte cada página do PDF em imagem JPEG (embutida em base64) e gera o `index.html` final, com navegação por toque/clique, zoom e trilha sonora — tudo autocontido em um único arquivo, sem necessidade de servidor backend.

## Funcionalidades

- **Navegação por páginas** — deslize (touch) ou arraste (mouse) para virar as páginas, com som de página virando
- **Zoom e pan** — pinça (dois dedos) em dispositivos móveis ou `Ctrl` + scroll no desktop (até 4x), com deslocamento panorâmico
- **Tela cheia** — ativada automaticamente ao tocar em "COMEÇAR LEITURA"
- **Trilha sonora** — música de fundo em loop com botão para ligar/desligar
- **Contador de páginas** — indicador "página atual / total"
- **Preview para WhatsApp** — Open Graph tags com `capa.jpg`

## Estrutura do repositório

| Arquivo | Descrição |
|---|---|
| `index.html` | Site final (gerado) — página única autocontida com páginas e áudios em base64 |
| `gibi_interativo.py` | Script gerador: converte o PDF em `index.html` |
| `gibi_estatico.pdf` | Gibi original em PDF (fonte) |
| `flip.mp3` | Som de virar página |
| `background.mp3` | Música de fundo |
| `capa.jpg` | Imagem de capa para preview/redes sociais |

## Como funciona a geração

1. `gibi_interativo.py` lê `gibi_estatico.pdf` usando **pdf2image** (Poppler)
2. Cada página é redimensionada para 1280px de largura e convertida em JPEG (qualidade 75)
3. As imagens e os áudios são convertidos para **base64** e injetados no template HTML
4. O resultado é gravado em `index.html` — pronto para publicação

## Regenerando o `index.html`

### Requisitos

- Python 3
- [Poppler for Windows](https://github.com/oschwartz10612/poppler-windows) (caminho configurado na variável `POPPLER_PATH` no script)
- Bibliotecas Python:

```bash
pip install pdf2image Pillow
```

### Executar

```bash
python gibi_interativo.py
```

O script processa cada página do PDF e sobrescreve o `index.html` na raiz do projeto.

## Testando localmente

Basta abrir o `index.html` no navegador, ou servir a pasta:

```bash
python -m http.server 8000
```

Acesse `http://localhost:8000`.

## Publicação (GitHub Pages)

1. Faça push do repositório para o GitHub
2. Em **Settings → Pages**, configure a fonte como branch `main`, pasta `/ (root)`
3. O site ficará disponível em `https://chrmsantos.github.io/gibi-camara-futuro/`

## Tecnologias

- HTML, CSS e JavaScript (página única, sem build)
- [Swiper 11](https://swiperjs.com/) — carrossel/navegação de páginas (via CDN)
- Python — script de geração (pdf2image + Pillow)