<div align="center">
  <img src="logo.jpeg" width="140" alt="URLAN Logo"><br><br>

  # URLAN — Site Oficial

  **DJ · Drag Queen · Tribal House**

  [![Instagram](https://img.shields.io/badge/Instagram-2.3M-E4405F?style=flat&logo=instagram&logoColor=white)](https://www.instagram.com/urlandj)
  [![TikTok](https://img.shields.io/badge/TikTok-8M-000000?style=flat&logo=tiktok&logoColor=white)](https://www.tiktok.com/@gabryellurlan)
  [![YouTube](https://img.shields.io/badge/YouTube-Canal-FF0000?style=flat&logo=youtube&logoColor=white)](https://www.youtube.com/@urlandj)
  [![Spotify](https://img.shields.io/badge/Spotify-Ouvir-1DB954?style=flat&logo=spotify&logoColor=white)](https://open.spotify.com)
  [![SoundCloud](https://img.shields.io/badge/SoundCloud-Ouvir-FF5500?style=flat&logo=soundcloud&logoColor=white)](https://soundcloud.com/urlandj)
</div>

---

<img src="hero.jpeg" alt="URLAN — Hero" width="100%">

---

## Sobre o Projeto

Website one-page desenvolvido sob medida para a artista **URLAN** — DJ, Drag Queen e referência nacional do Tribal House. O site reúne bio, discografia, galeria de fotos, press kit e canal de booking em um design dark premium com animações fluidas e suporte multilíngue (PT · EN · ES).

---

## Funcionalidades

| Recurso | Descrição |
|---|---|
| **Hero Animado** | Canvas com partículas flutuantes, HiDPI/Retina e redispersão automática no resize |
| **Multilíngue PT · EN · ES** | Tradução instantânea sem recarregar, idioma salvo no localStorage |
| **Cursor Magnético** | Trailing suave via lerp, desativado em touch |
| **Galeria com Lightbox** | Grade masonry com 35+ fotos, navegação por teclado e swipe |
| **Player de Música** | Integração com Spotify e SoundCloud na página |
| **Shows Digitais** | Modal com player do YouTube para sets e aftermovies |
| **Press Kit** | Download direto de fotos, logo e material audiovisual |
| **Formulário de Booking** | Envio assíncrono via FormSubmit com feedback visual |
| **Scroll Reveal** | Elementos animados por IntersectionObserver com delay escalonado |
| **Efeito Tilt 3D** | Cards com perspectiva ao mover o mouse |

---

## Galeria

<table>
  <tr>
    <td width="25%"><img src="fotos/photo01.jpeg" width="100%" alt="URLAN foto 1"></td>
    <td width="25%"><img src="fotos/photo02.jpeg" width="100%" alt="URLAN foto 2"></td>
    <td width="25%"><img src="fotos/photo03.jpeg" width="100%" alt="URLAN foto 3"></td>
    <td width="25%"><img src="fotos/photo04.jpeg" width="100%" alt="URLAN foto 4"></td>
  </tr>
  <tr>
    <td><img src="fotos/photo05.jpeg" width="100%" alt="URLAN foto 5"></td>
    <td><img src="fotos/photo06.jpeg" width="100%" alt="URLAN foto 6"></td>
    <td><img src="fotos/photo07.jpeg" width="100%" alt="URLAN foto 7"></td>
    <td><img src="fotos/photo08.jpeg" width="100%" alt="URLAN foto 8"></td>
  </tr>
  <tr>
    <td><img src="fotos/photo09.jpeg" width="100%" alt="URLAN foto 9"></td>
    <td><img src="fotos/photo10.jpeg" width="100%" alt="URLAN foto 10"></td>
    <td><img src="fotos/photo11.jpeg" width="100%" alt="URLAN foto 11"></td>
    <td><img src="fotos/photo12.jpeg" width="100%" alt="URLAN foto 12"></td>
  </tr>
  <tr>
    <td><img src="fotos/photo13.jpeg" width="100%" alt="URLAN foto 13"></td>
    <td><img src="fotos/photo14.jpeg" width="100%" alt="URLAN foto 14"></td>
    <td><img src="fotos/photo15.jpeg" width="100%" alt="URLAN foto 15"></td>
    <td><img src="fotos/photo16.jpeg" width="100%" alt="URLAN foto 16"></td>
  </tr>
</table>

> O site conta com 35+ fotos em galeria masonry com lightbox completo.

---

## Música

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="fotos/photo17.jpeg" width="100%" alt="URLAN música"><br><br>
      <b>I Love Tribal</b> — primeiro single, superou <b>200 mil plays</b> no Spotify. URLAN é residente da festa internacional <b>Guapo</b> e headliner em eventos por todo o Brasil.
    </td>
    <td width="50%" valign="top">
      <img src="fotos/photo18.jpeg" width="100%" alt="URLAN set"><br><br>
      Sets disponíveis no <b>Spotify</b>, <b>SoundCloud</b> e <b>YouTube</b> — integrados diretamente na página com players nativos e modal de vídeo.
    </td>
  </tr>
</table>

---

## Stack Técnica

```
HTML5 · CSS3 · JavaScript Vanilla
Canvas API · SVG Filters · IntersectionObserver
Google Fonts (Bebas Neue + Montserrat) · Flag Icons CDN
FormSubmit · Netlify
```

### Destaques de Implementação

- **Partículas sem biblioteca** — Canvas API próprio com `devicePixelRatio`, retry automático e redispersão no resize
- **Logo sem fundo** — filtro SVG `feColorMatrix` converte luminância em alpha, elimina fundo preto da JPEG offline
- **i18n sem biblioteca** — atributos `data-i18n` + `localStorage`, 3 idiomas
- **Cursor magnético** — lerp a 10% por frame, ignorado em dispositivos touch
- **Scroll reveal** — `IntersectionObserver` com threshold e delays escalonados

---

## Estrutura

```
URLAN/
├── index.html          # One-page principal
├── style.css           # Todos os estilos
├── script.js           # Lógica completa
├── hero.jpeg           # Imagem do hero
├── logo.jpeg           # Logo da artista
├── favicon.svg         # Ícone da aba
└── fotos/              # Galeria (35 fotos)
```

---

## Como Rodar

```bash
# Python
python -m http.server 8080

# Node.js
npx serve .
```

Acesse `http://localhost:8080`.

---

## Contato & Booking

<table>
  <tr>
    <td width="35%" align="center">
      <img src="perfil do instagram.jpeg" width="220" style="border-radius:50%" alt="URLAN perfil">
    </td>
    <td width="65%" valign="middle">
      <h3>URLAN</h3>
      DJ · Drag Queen · Tribal House<br><br>
      📍 Brasil<br>
      📸 <a href="https://www.instagram.com/urlandj">@urlandj</a> — 2,3M seguidores<br>
      🎵 <a href="https://www.tiktok.com/@gabryellurlan">@gabryellurlan</a> — 8M seguidores<br>
      🎤 Bookings via <a href="https://api.whatsapp.com/send?phone=5511988839266">WhatsApp</a><br><br>
      <i>"Urlan transforma cada apresentação em um espetáculo de som, performance e identidade."</i>
    </td>
  </tr>
</table>

---

<div align="center">
  Desenvolvido por <b>Reinaldo Neto</b> · <a href="mailto:reinaldo.rneto941@gmail.com">reinaldo.rneto941@gmail.com</a>
</div>
