# TalkToMe! Support

Standalone public support page for TalkToMe! (LLM Launcher).

Contact: llmtalktome@gmail.com.

### Quadro de avisos do app

Edite `notices.json` no GitHub e salve na branch `main`. O GitHub Pages publica o arquivo. O aplicativo consulta o endereço público ao abrir Modelos e ao voltar do segundo plano. Para retirar todos os avisos, deixe a lista vazia.

Cada aviso tem um ID único, uma data de expiração em UTC e textos por idioma. Inglês é o idioma de fallback. Use um novo ID para uma atualização que precisa ser sinalizada como nova. Exemplo de formato (dados ilustrativos):

```json
{
  "version": 1,
  "notices": [{
    "id": "maintenance-example",
    "expiresAt": "2027-01-01T12:00:00Z",
    "text": {
      "en": "Scheduled maintenance ends at 12:00 UTC.",
      "pt-BR": "A manutenção programada termina às 12h UTC."
    }
  }]
}
```
