# Ale Wayne

Site da DJ e produtora Ale Wayne, de Curitiba, para casas, festivais, imprensa e público de tech house, bass house e techno.

🌐 **Site:** [https://djalewayne.vercel.app/](https://djalewayne.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/DJAleWayne](https://github.com/JorgeRamalho/DJAleWayne)

## Sobre

A página apresenta a carreira da Ale Wayne, primeira mulher campeã do CIRCUITO Park Art, e reúne biografia, faixas, sets, agenda no Sul do Brasil e pedido de contratação. O visual de circuito, com jaqueta de corrida e vermelho, diferencia o site de um material de imprensa genérico.

## Funcionalidades

- Biografia, números da carreira e o título de campeã do CIRCUITO Park Art
- Faixas TNT, Take Control, Beat e Mami, com links para Spotify, SoundCloud, Beatport e YouTube
- Sets em janela com vídeo do YouTube (Park Art, SixHouse, Amazon Club e o set ao vivo da campeã)
- Agenda com filtro por Paraná, Santa Catarina e Rio Grande do Sul, e marcação de datas já realizadas
- Lista de baladas e casas com o mesmo filtro por estado
- Formulário de contratação que valida nome, e-mail e telefone e abre o WhatsApp com a mensagem pronta
- Página de políticas de campanha e página de privacidade com aviso de cookies

## Tecnologias

- HTML, CSS e JavaScript
- Google Fonts (Manrope, Oswald e Share Tech Mono)
- Publicação estática da pasta raiz, com cabeçalhos HTTP em `netlify.toml`

## Como executar

Não há `package.json` nem scripts de instalação. O site é estático.

```bash
git clone https://github.com/JorgeRamalho/DJAleWayne.git
cd DJAleWayne
python3 -m http.server 8000
```

O site abre em `http://localhost:8000`. Também é possível abrir o arquivo `index.html` direto no navegador.

## Estrutura do projeto

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Página principal da artista |
| `campanhas.html` | Políticas de campanha |
| `privacidade.html` | Privacidade e cookies |
| `css/styles.css` | Estilos do site |
| `js/main.js` | Menu, filtros, vídeos, formulário e cookies |
| `assets/` | Retrato, capas, fotos de sets e ícone |
| `netlify.toml` | Publicação estática e cabeçalhos HTTP |
| `sitemap.xml` | Mapa do site |
| `robots.txt` | Regras para buscadores |
| `site.webmanifest` | Nome, ícone e cor do site |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
