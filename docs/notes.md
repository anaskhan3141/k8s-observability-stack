# Notes

## otel demo agent pod stuck in ContainerCreating

With chart 0.42.8, the `agent` pod never started. The event said the
`agent-fixtures` ConfigMap was not found. The agent is an LLM chatbot helper
that points at a placeholder LLM URL, and the chart mounts a ConfigMap it
does not create. I don't need it for the observability work, so I set
`components.agent.enabled: false` in the values file.

## 503s from the load generator after first deploy

The load generator logged 503s for the first while. Envoy stats on the
frontend proxy showed connect failures to the frontend, flagd and the
collector. The proxy had started before those services were ready. After
restarting the load generator the 503 count was zero, so I changed nothing.
