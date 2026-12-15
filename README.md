# DS Creative · releases

Instaladores e catálogo dos apps DS Creative, lidos pelo **DS Hub**. O código dos apps fica em repositórios privados.

- `catalogo.json`: apps, versões, notas e o endereço + SHA-256 de cada instalador.
- `catalogo.json.sig`: assinatura Ed25519 do catálogo. O DS Hub recusa um catálogo sem assinatura válida.
- `icones/`: ícones dos apps.
- **Releases**: uma por versão (`dsaw-v0.7.1`, `dsarca-v1.8.0`…), com os instaladores.

Não edite estes arquivos à mão: use `publicacao/publicar.py` no repositório do DS Hub.
