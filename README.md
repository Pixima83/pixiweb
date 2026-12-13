# Web persoal - *Pixima.gal*

![HTML5](https://img.shields.io/badge/HTML-5-E34F26)
![CSS3](https://img.shields.io/badge/CSS-3-1572B6)
![JavaScript](https://img.shields.io/badge/JavaScript-JS-F7DF1E)
![Docker](https://img.shields.io/badge/Docker-docker-6172FF)
![Licenza](https://img.shields.io/badge/Liceza-MIT-red)
![Estado](https://img.shields.io/badge/Estado-Sen%20publicar-red)


Este repositorio contén o código usado na miña páxina web persoal, *pixima.gal*. Porqué? Pois, porqué non? A fixen para aprender e ter algo bonito que mostrar, e de paso devolver un pouco do cariño que dan a maioría do software libre que uso no meu día a día.

## *Ligazón*

> **Importante**: a ligazón leva a unha páxina con un aviso de en costrucción. E dicir, o código desta páxina no está publicado en Internet.  
> **AVISO**: notei que a páxina sufre de bloqueos impostos por *LaLiga*, ante isto lamentablemente non hai moito que poda facer, xa que uso o servizo de CloudFlare Tunnels para non expor a miña IP. Lamento a situación...

[Visitar páxina](https://www.pixima.gal)

## Uso do código

Simplificando, podes facer o que queiras con ele, non teño problemas mentres non fagas cousas raras, digas que é teu ou polo estilo.

## Tecnoloxías usadas

Non é nada moi complexo, as linguaxes usadas son **HTML**, **CSS** e **JavaScript**. 

### Funcionamento

Para a estructura do servidor uso Docker e Nginx. Nginx detecta o idioma e o redirixe a un subdominio que sirva a páxina no idioma que o usuario teña configurado no navegador. 
En caso de que o navegador estea configurado nun idioma non soportado, usará o español por defecto

```mermaid
flowchart LR

    A(www.pixima.gal) --> B(es.pixima.gal)
    A(www.pixima.gal) --> C(gl.pixima.gal)
    A(www.pixima.gal) --> D(en.pixima.gal)
    A(www.pixima.gal) --> E(de.pixima.gal)
    A(www.pixima.gal) --> F(lp.pixima.gal)
    A(www.pixima.gal) --> G(pt.pixima.gal)

```