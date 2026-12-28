# Maple chat persona

This extension supplies Maple's general-purpose chat voice through the pinned
`persona/SOUL.md` and `persona/sops/` convention. It contains no credentials,
runtime implementation, integrations or specialist behavior. Installation,
model access and governance are provided by the Maple deployment.

The local Codex marketplace metadata exposes the extension root as a plugin,
including the persona files at their original paths. Registering the plugin
alone does not activate Maple's chat agent.

Install from a verified export of the pinned commit, not directly from a Git
checkout. Codex copies the plugin source into its cache; using a checkout
would also copy its `.git` directory. The deployment is responsible for
verifying the pin and keeping credentials outside the export.

## License

Maple Chat Persona is licensed under the [Apache License 2.0](LICENSE).
The license covers the plugin independently of Maple Core.
