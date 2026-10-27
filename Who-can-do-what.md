# Who can do what

On a system install, as a regular user (not root/Administrator):

| Allowed | Denied |
| --- | --- |
| `list`, `status`, `detail` (secrets masked), `list-env` (secrets masked), `get-env` for unsecured values, `grants`, `inbox`, and `submit-env` if granted (see [Let a pipeline set secrets it cannot read](Let-a-pipeline-set-secrets-it-cannot-read)) | `get-env` of secrets, `logs`, `create`, `update`, `delete`, `start`, `stop`, `restart`, `set-env`, `del-env`, `init`, `apply`, reading the key, writing anything in the data directories |

Denied commands say so and tell you to use sudo / an Administrator terminal. Every row is checked on Linux and Windows in CI (`test/e2e/escalation.*`).

---
← [Environment variables and secrets](Environment-variables-and-secrets) · [Let a pipeline set secrets it cannot read](Let-a-pipeline-set-secrets-it-cannot-read) →
