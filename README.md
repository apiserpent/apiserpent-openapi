# Serpent API – OpenAPI specification

OpenAPI 3.1 description of the core [Serpent API](https://apiserpent.com) endpoints: web search, news, images, videos, shopping and AI rank tracking.

- Spec file: [`openapi.yaml`](openapi.yaml)
- Raw URL: `https://raw.githubusercontent.com/apiserpent/apiserpent-openapi/main/openapi.yaml`
- Full documentation: <https://apiserpent.com/docs>

## Endpoints covered

| Path | What it returns |
|---|---|
| `/api/search` | Search engine results as JSON |
| `/api/search/quick` | Faster, lighter search results |
| `/api/news` | News results |
| `/api/images` | Image results |
| `/api/videos` | Video results |
| `/api/shopping` | Shopping results |
| `/api/ai/rank` | AI citation tracking across engines |
| `/api/ai/rank/{engine}` | AI citation tracking for one engine |
| `/api/ai/brand-mentions` | Brand mentions in AI answers |

Other endpoints are documented at <https://apiserpent.com/docs>.

## Authentication

Send your API key in the `X-API-Key` header. Get a key at <https://apiserpent.com>.

```bash
curl "https://apiserpent.com/api/search?q=coffee" \
  -H "X-API-Key: $SERPENT_API_KEY"
```

## Using the spec

Import `openapi.yaml` into any OpenAPI tool (Swagger UI, Insomnia, Bruno, OpenAPI Generator) to browse the endpoints or generate a client.

## License

The specification file is published under the MIT License. Use of the API itself is subject to the terms at <https://apiserpent.com>.
