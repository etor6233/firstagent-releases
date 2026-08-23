# Assessment methodology / Metodología de evaluación

## Scope before claims

Every assessment fixes one agent runtime and version, operating system,
configuration profile, integration set and workflow. Results do not silently
generalize to another version, tenant, platform or deployment mode.

## Evidence sequence

1. Record authorization, prohibited effects and stop conditions.
2. Inventory identities, permissions, tools, network boundaries and durable
   configuration.
3. Establish the native-hardened baseline before proposing another control.
4. Exercise authorized deterministic cases for approvals, isolation, egress,
   revocation, reconstruction, privacy and failure behavior.
5. Preserve minimized evidence with hashes, versions and explicit unknowns.
6. Separate observation from inference and human adjudication.
7. Analyze errors by recurring category, correct the system or test contract,
   and rerun held-out regressions before changing a claim.

An internal PASS means only that the declared local oracle passed. It is not a
certificate and does not establish absence of vulnerabilities.

## Español

Cada evaluación fija un runtime y versión, sistema operativo, perfil de
configuración, integraciones y workflow. Los resultados no se generalizan en
silencio a otra versión, tenant, plataforma o forma de despliegue.

La secuencia registra autorización y límites; inventaría identidades,
permisos, herramientas, red y configuración; mide primero el hardening nativo;
ejecuta casos autorizados sobre aprobaciones, aislamiento, egress, revocación,
reconstrucción, privacidad y fallos; conserva evidencia minimizada y
versionada; separa observación, inferencia y adjudicación humana; y convierte
errores recurrentes en correcciones y regresiones antes de ampliar un claim.

Un PASS interno significa solamente que pasó el oráculo local declarado. No es
una certificación ni demuestra ausencia de vulnerabilidades.
