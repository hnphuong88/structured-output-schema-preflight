# Sources

## Official Documentation

- OpenAI structured outputs:
  https://developers.openai.com/api/docs/guides/structured-outputs
- Azure OpenAI structured outputs:
  https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/structured-outputs

## Representative Public Issues

- openai-python schema validation error:
  https://github.com/openai/openai-python/issues/2533
- openai-python nested Pydantic metadata and `additionalProperties:false`:
  https://github.com/openai/openai-python/issues/2024
- Vercel AI SDK optional/nullable field issue:
  https://github.com/vercel/ai/issues/5360
- Task Master missing `additionalProperties:false`:
  https://github.com/eyaltoledano/claude-task-master/issues/1522
- OpenAI Agents Python dynamic payload strict-schema issue:
  https://github.com/openai/openai-agents-python/issues/608
- Mastra Zod schema strict-mode compatibility:
  https://github.com/mastra-ai/mastra/issues/16383

## Notes

Structured-output behavior and wrapper SDK defaults change over time. Recheck
official docs and current SDK issue trackers before treating any conversion rule
as universal.
