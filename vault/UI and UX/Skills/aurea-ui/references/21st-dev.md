# 21st.dev components

Use this optional source for a specific component. Start with the project's existing controls unless the user selected a particular item. Keep the current implementation lead and the site's design system.

- **Supplied code.** Adapt the actual snippet directly, including when working offline. Identify its export, imports, styles and assets. A usage example importing a missing module still needs an implementation.
- **Authenticated MCP.** When a connected 21st server exposes component tools, use its advertised tool schemas. Retrieve the exact requested component, or use `search` followed by `get_component` for a suitable match. Use scoped component queries. Catalog retrieval does not require hosted generation. For an explicit generation request, check the account capability first.
- **Public link.** If the server is unavailable, unauthenticated or refuses access, read the supplied public component page. Use accessible source and retain required attribution. If only a preview or usage example is public, use it as a visual or behavioral reference and identify any locally written implementation. When exact source is required, ask for the component code the user can share. If no link or snippet is available, search the public catalog or implement with the project's controls.

MCP setup is optional and separate from the suite installer and updater. For an explicit setup request, use the [official setup guide](https://github.com/21st-dev/magic-mcp/blob/main/llms-install.md) and the client actually in use. Keep credentials in the client's local authentication configuration.

Before adding dependencies, check the host framework, aliases and tokens. Build the component in context and exercise its primary action, keyboard interaction and narrow layout as relevant.
