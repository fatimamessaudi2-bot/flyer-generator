# Flyer Generator

Generatore di locandine per JIFU e 1 Million Project: si sceglie la locandina, si aggiungono foto e nome, si salva la storia 1080×1920.

Sito statico, senza build: Vercel pubblica i file così come sono.

- `index.html`: pagina, scena 3D ed elenco delle locandine (`LIST`)
- `<locandina>.webp`: sfondo; `-davanti`, `-fondo`, `-fiamme`, `-sagoma`: livelli
- `ritaglio.onnx`: modello MODNet (Apache 2.0) che scontorna la persona nel browser; `ort*`: ONNX Runtime Web (MIT)

Online: https://flyer-generator-1mp.vercel.app
