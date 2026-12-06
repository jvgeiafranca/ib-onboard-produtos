# ib-onboard-produtos

Produtos digitais feitos para IBs (landings e funis guiados), uma pasta por IB em `produtos/<slug>/`.
Cada pasta tem `index.html` e os vídeos (`*.mp4`) da página.

## Regra

Repositório PÚBLICO. Nada de lead, senha, chave, token, dado de cliente ou arquivo do posto de trabalho
(`ib-onboard-posto`). Só o que já pode ser visto por qualquer pessoa na página.

## Como nasce uma página

`ferramentas/landing_ib.py` (no posto) gera a página a partir do modelo; com `--publicar` ela cai em
`produtos/<slug>/` deste repositório. Depois, commit e push.

## Endereços

- cdi (hoje no ar): https://jvgeiafranca.github.io/cdi/ (repositório antigo `jvgeiafranca/cdi`, intocado)
- cdi (cópia neste repositório): `produtos/cdi/`; a troca do link só depois do sim do João.
