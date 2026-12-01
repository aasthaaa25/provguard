# ProvGuard architecture

ProvGuard records selected calls inside a Java application. The agent can enforce a policy at the call site. The browser dashboard, offline audit, and JavaFX reviewer use the resulting event records to answer different questions about the run.

```mermaid
flowchart TD
    subgraph JVM["Instrumented JVM"]
        direction TB
        app["Java application<br/>Selected JDK API call"] --> hook["Byte Buddy hook<br/>Capture stack and redacted argument metadata"]
        hook --> policy["Application thread<br/>Evaluate rules and decide whether to block"]
        policy --> queue["Bounded event queue"]
        queue --> worker["Background worker<br/>Enrich and write the event"]
    end

    worker --> log[("JSONL event log")]
    log --> web["Java dashboard<br/>Inspect stacks, decisions, and run history"]
    log --> audit["Offline Java audit<br/>Train on benign logs and score a separate run"]
    log --> review["JavaFX Case Review<br/>Import events and add review notes"]
    audit --> study["Baseline profile and transition findings"]
    review --> db[("SQLite cases<br/>Status and notes via JDBC")]

    classDef runtime fill:#eee6ff,stroke:#7952b3,color:#231536
    classDef storage fill:#e0f2fe,stroke:#35729b,color:#112b3f
    classDef consumer fill:#e5f7ee,stroke:#3a8261,color:#112d21
    class app,hook,policy,queue,worker runtime
    class log,db storage
    class web,audit,review,study consumer
```

## Runtime monitoring

The JVM calls `ProvGuardAgent.premain()` before the application starts. The agent installs Byte Buddy hooks at selected process execution, deserialization, JNDI lookup, and script evaluation calls. On the application thread, `StackWalker` captures the methods leading to the call and the rule engine evaluates the event. In Monitor and Alert modes, the call can proceed. The event's `enforced` field records whether the agent actually interrupted it.

In Block mode, a rule score of at least 80 can interrupt a call immediately. For rule scores of 60–79, a separately configured ML endpoint can confirm enforcement with a score of at least 80. The application-thread request has a 200 ms budget. A background worker receives records through a bounded queue and writes JSONL. The bundled Isolation Forest provides advisory scores. The worker preserves the enforcement decision made on the application thread.

## Evidence and review

| Component | What it does |
| --- | --- |
| [Java dashboard](web-dashboard.md) | Indexes JSONL, renders event details and call stacks, and provides a read-only telemetry API and exports. The local Live Lab starts fixed demo workloads in fresh JVMs and ties the captured records to a run report. |
| [Ordered-path audit](research-draft.md) | Compares saved stacks from the same thread. It uses a baseline learned from benign runs to check individual stacks and the transitions between them. |
| [JavaFX reviewer](java-syllabus-viva.md) | Imports log events as review cases. JDBC writes the case status and notes to SQLite, and the original JSONL stays available for audit. |

## Java source map

| Follow this part of the system | Java source |
| --- | --- |
| Attach the agent and handle a monitored call | [`ProvGuardAgent`](../provguard-agent/src/main/java/com/provguard/agent/ProvGuardAgent.java), [`EventPipeline`](../provguard-agent/src/main/java/com/provguard/agent/EventPipeline.java) |
| Process queued events and write the log | [`SecurityEventWorker`](../provguard-storage/src/main/java/com/provguard/storage/SecurityEventWorker.java), [`JsonlEventWriter`](../provguard-storage/src/main/java/com/provguard/storage/JsonlEventWriter.java) |
| Serve the dashboard and run the live demo | [`ApiServer`](../provguard-web/src/main/java/com/provguard/web/ApiServer.java), [`VivaRun`](../provguard-agent/src/main/java/com/provguard/agent/study/VivaRun.java) |
| Compare call stacks and transitions | [`OrderedPathProfile`](../provguard-agent/src/main/java/com/provguard/agent/study/OrderedPathProfile.java) |
| Display and persist review cases | [`ReviewApp`](../provguard-desktop/src/main/java/com/provguard/desktop/ReviewApp.java), [`SqliteCaseStore`](../provguard-desktop/src/main/java/com/provguard/desktop/SqliteCaseStore.java) |
