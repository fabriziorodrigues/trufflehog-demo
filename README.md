# trufflehog-demo

Repositório de demonstração para o vídeo sobre o [TruffleHog](https://github.com/trufflesecurity/trufflehog): secrets fictícias espalhadas em pastas, `.env`, JSON e HTML. **Nenhum valor aqui é válido** — não autenticam em AWS, GitHub, Slack ou outro serviço.

## Estrutura

| Pasta / arquivo | Intenção didática |
|-----------------|-------------------|
| `camada-a/` | texto solto com credencial |
| `camada-b/` | JSON de configuração |
| `camada-c/` | dados codificados e chave SSH |
| `.env` | variáveis de ambiente |
| `index.html` | exemplo de vazamento no front-end |

## Como escanear

Na raiz do projeto:

```bash
trufflehog filesystem .
```

Para incluir o histórico do Git (arquivo já removido do disco):

```bash
trufflehog git file://.
```

Os achados devem aparecer como **unverified** (padrão esperado para tokens de mentira).

## Snippet de integração (não commitar em produção)

Token de PAT fictício (linha isolada para o detector GitHub):

`ghp_X9kL2mN7pQ4wR8tV3zA6bC1dE5fG0hJ8kM3nP7qW2x`

Exemplo copiado de um gist antigo:

```bash
curl -H "Authorization: Bearer ghp_X9kL2mN7pQ4wR8tV3zA6bC1dE5fG0hJ8kM3nP7qW2x" \
  https://api.github.com/user
```