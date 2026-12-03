# Release v0.3.1

## Publicar

1. Usa el repositorio `felocru/hybrid-sdd`.
2. Crea o verifica el tag `v0.3.1` y el GitHub Release.
3. Sube a ese release:

```text
dist/hybrid-methodology-0.3.1.zip
dist/hybrid-sdt-0.3.1.zip
dist/hybrid-sdd-0.3.1.zip
```

4. Confirma que `catalog/` esté en la rama `main`.
5. Verifica que los catálogos sean accesibles por HTTPS.

## Instalar desde catálogo

```bash
specify preset catalog add https://raw.githubusercontent.com/felocru/hybrid-sdd/main/catalog/presets.json \
  --name hybrid-catalog --install-allowed

specify extension catalog add https://raw.githubusercontent.com/felocru/hybrid-sdd/main/catalog/extensions.json \
  --name hybrid-catalog --install-allowed

specify bundle catalog add https://raw.githubusercontent.com/felocru/hybrid-sdd/main/catalog/bundles.json \
  --policy install-allowed --id hybrid-catalog

specify bundle install hybrid-sdd
```

Después del bundle:

```text
/speckit.hybrid-sdt.setup
```

## SHA-256

```text
5541e151cf5fc5b2f96f406ef2d73a48d2a3a65a6634bd716a25e7c4c31f53dd  hybrid-methodology-0.3.1.zip
8fad999324d16a61fe039241aebdeca2f1fadb168b5eb20a50acef5774924de9  hybrid-sdt-0.3.1.zip
dc16b179cfca4edad41e80b6adaf158c7cdeaeab1a0a7d1f966cc796f9be4118  hybrid-sdd-0.3.1.zip
```
