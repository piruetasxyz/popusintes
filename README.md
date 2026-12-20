# popusintes

## About

popusintes is the open source hardware Eurorack synthesizer line by [piruetas](https://piruetas.xyz). Its website is now part of popusintesintesis: <https://piruetas.xyz/popusintesintesis/#popusintes>, made in [piruetasxyz/popusintesintesis](https://github.com/piruetasxyz/popusintesintesis). This repository redirects the old address there, and keeps the workflow that renders the turntable video of each board.

## Acerca de

popusintes es la línea de sintetizadores eurorack de fuente abierta de [piruetas](https://piruetas.xyz). Su sitio ahora es parte de popusintesintesis: <https://piruetas.xyz/popusintesintesis/#popusintes>, y se arma en [piruetasxyz/popusintesintesis](https://github.com/piruetasxyz/popusintesintesis). Las placas nuevas se agregan allá.

- `index.html` y `404.html`: redirigen la portada y las páginas de `placas/` al sitio nuevo.
- `.github/workflows/publicar.yml`: publica las redirecciones.
- `.github/workflows/video-popusintes.yml`: hace el video de cada placa, con el estilo de popusintes, usando la [acción de kicad-visor](https://github.com/piruetasxyz/kicad-visor#github-action). Lo llaman los repositorios de las placas (atenu, chufe, chufebu y suma), así que para moverlo o cambiarle el nombre hay que cambiarlo también en el `publicar.yml` de cada una.

## Acerca de piruetas

[piruetas](https://piruetas.xyz) es un estudio de arte chileno fundado en 2022 por [montoyamoraga](https://montoyamoraga.io), con base en Santiago de Chile.

- web: [piruetas.xyz](https://piruetas.xyz)
- github: [github.com/piruetasxyz](https://github.com/piruetasxyz)
- instagram: [@piruetas.xyz](https://instagram.com/piruetas.xyz)
