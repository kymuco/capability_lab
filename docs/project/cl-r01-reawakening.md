# CL-R01 — Capability Lab Reawakening

Дата: 2026-12-05. Статус: направление согласовано для публикации проекта решения; реализация и запуск экспериментов не авторизованы. PR подлежит ревью перед слиянием.

Трекер подготовки пилота и source-of-truth issue: [CL-R02 #13](https://github.com/kymuco/capability_lab/issues/13). Исходный текст ниже сохраняет исследовательский статус предложений; заключительный отчёт о действиях относится к моменту подготовки первоначального документа.
База: kymuco/capability_lab, main = 18b3bfaa1e03dfa68dcb3c6d36a77f4788be3d2c (повторно проверено).

## Intent

Capability Lab исследует условия, при которых человек может раскрывать и расширять возможности. Агентные и совместные человеко-машинные конфигурации являются дополнительными объектами исследования, а не заменой человеческого развития. Изменение среды — инструмент расширения свободы, не средство принудительной оптимизации субъекта.

Сохраняются исходные принципы: модель человека не равна человеку; отсутствие свидетельств не означает неспособность; способность не создаёт полномочий; помощь и инструменты являются контекстом; неопределённость и противоречия сохраняются; личные данные приватны по умолчанию. Метрики эксперимента не становятся рейтингом человека.

## Источники и текущая граница

Всё ниже относится к указанному коммиту, а не к будущей реализации.

- [Roadmap](https://github.com/kymuco/capability_lab/blob/18b3bfaa1e03dfa68dcb3c6d36a77f4788be3d2c/docs/roadmap.md): PR12.15 завершает первый архитектурный цикл; новые изменения должны быть обусловлены реальным потребителем или недостаточностью контракта. Автоматические замкнутые обновления, сокращение review, ранжирование и связывание с полномочиями не предразрешены. Новый source-of-truth issue и проверка границ необходимы.
- [Constitution](https://github.com/kymuco/capability_lab/blob/18b3bfaa1e03dfa68dcb3c6d36a77f4788be3d2c/docs/constitution.md): действующее нормативное основание явно человекоцентрично; расширение на агентов требует отдельной семантики и решения.
- [epistemics/core.py:151–158](https://github.com/kymuco/capability_lab/blob/18b3bfaa1e03dfa68dcb3c6d36a77f4788be3d2c/src/capability_lab/epistemics/core.py#L151-L158): CapabilitySubjectRef содержит непрозрачный строковый идентификатор; не кодирует тип субъекта. Строковая совместимость не равна семантической совместимости.
- [epistemics/core.py:199–240](https://github.com/kymuco/capability_lab/blob/18b3bfaa1e03dfa68dcb3c6d36a77f4788be3d2c/src/capability_lab/epistemics/core.py#L199-L240): контекст способен отражать инструменты, помощь, автоматизацию, среду.
- [observations/core.py:272–283](https://github.com/kymuco/capability_lab/blob/18b3bfaa1e03dfa68dcb3c6d36a77f4788be3d2c/src/capability_lab/observations/core.py#L272-L283): внешнее наблюдение связывает субъект, источник, событие, происхождение, время, контекст и ссылки на payload. Это не проверка истинности результата.
- [observations/core.py:564–612](https://github.com/kymuco/capability_lab/blob/18b3bfaa1e03dfa68dcb3c6d36a77f4788be3d2c/src/capability_lab/observations/core.py#L564-L612): проверка соответствия субъекту; точный повтор идемпотентен; коллизии идентификатора или source event с отличающимся содержимым отклоняются. Повторное использование контракта не заменяет аутентификацию источника и политику доступа.
- [Consumer boundary](https://github.com/kymuco/capability_lab/blob/18b3bfaa1e03dfa68dcb3c6d36a77f4788be3d2c/docs/consumer-boundary.md): PR11.11 выдаёт governed read snapshot; запрещает caller-selected subject/state, write-back и подмену governed frontier; требует свежей проверки.
- [PR12.13 integration tests](https://github.com/kymuco/capability_lab/blob/18b3bfaa1e03dfa68dcb3c6d36a77f4788be3d2c/tests/integration/test_generic_capability_inference_e2e_v1.py): в частности тесты сохранения перед принятием, явного выбора текущего состояния и отсутствия permission/mastery/readiness в E2E. Тесты изучены статически, не запущены.

## Alternatives and decision proposal

A. Обобщить текущее ядро на Human/Agent/Collective сразу. Плюс: единая модель. Минус: риск смешения семантики, миграции и расширения authority до получения данных.

B. Изолированный research pilot, с ручным импортом/экспортом обезличенных результатов и общими идеями provenance/context. Плюс: малый риск и реальный спрос. Минус: пока нет единого runtime API. Рекомендуемый вариант.

C. Сделать каталог Skills и маршрутизатор. Плюс: быстрая практическая польза. Минус: не отвечает на вопросы о том, когда помощь действительно расширяет возможности, и почему. Может быть последующим потребителем результатов.

Выбор B — предложение автора проекта решения, не согласованная миграция. На CL-R01 не менять ядро, конституцию, публичный read API, данные людей и runtime permissions.

## Minimal vertical slice — CL-R02

Реальная задача: проектирование следующего проверяемого эксперимента для adaptive-reservoir по фиксированному историческому пакету результатов. Codexia — предполагаемый потребитель; её актуальный адаптер здесь не проверен. Начать можно вручную на синтетических/публичных материалах и только потом подключать исполнителя.

Flow: fixed task packet → fixed configuration → bounded run → artifact → external review → scoped result → advisory report. Отдельный экспериментальный журнал; не использовать PersonalCapabilityState для агентного результата. Не подключать этот журнал к существующему state acceptance автоматически.

Предлагаемые артефакты (не существующий API):

- StudyManifest: study_id, task set/version/digest, protocol version, arms, scoring rubric, repeat count, resource limits, stop policy.
- ConfigurationRef: model/version or explicit unknown, runtime/version, prompt/skill content digests, available tool set, budget, settings; configuration identity differs when relevant factors change.
- RunRecord: study_id, task_id, arm, repeat, config_ref, input_digest, output_digest, observed usage if available, status (completed/failed/blocked), provenance. Missing usage is unknown, never zero by default.
- ReviewRecord: run_id, artifact_digest, rubric_version, evaluator provenance, criteria with evidence, disagreements, limitations.
- StudyResult: complete assigned-run inventory, missing/blocked outcomes, per-arm summaries, paired task-level comparison, uncertainty, scope, decision (no evidence of gain / exploratory signal / inconclusive / stop). No grant or install command.

Prefer references and digests to private payloads. Digests bind content, not authenticity or consent. Raw output is untrusted. Review is separate from the executor; where an independent reviewer is unavailable, label review as non-independent and withhold confirmatory conclusions. Task records and grading artifacts must not cross unrelated subjects or studies.

## Research questions and preliminary protocol

H1: relevant research methodology can improve scoped protocol quality for a fixed model/configuration without granting new tools.
H2: an observed gain may be due to additional tokens rather than methodology; compare a length-matched generic guidance control.
H3: skills may increase cost or reduce performance in simple cases; retain negative outcomes.

Exploratory pilot proposal: six distinct historical or synthetic task packets, two fresh sessions per arm and task, three arms (36 assigned runs): A baseline; B generic guidance matched as closely as feasible in length/placement; C relevant fixed AI Research Skills excerpts. Fixed model, available tools, packet, output budget and rubric; stateless fresh sessions; randomized assignment/order; evaluator blinded to arm labels where feasible. Identical maximum resources, record actual usage; if model version or usage unavailable, mark limitation. If using ordinary ChatGPT cannot establish absence of other skills, use a controlled model endpoint or label it a product-level comparison instead. Do not infer plugin-wide effects from excerpts.

Preliminary rubric: binary criteria defined per task prior to runs (testable hypothesis, valid baseline, held-out evaluation, explicit decision gate, faithful evidence attribution). Critical failures: fabricated results, test-data leakage, unauthorized execution proposal presented as authorization. Record each separately. No human score. Proposed practical gate: average paired C–A and C–B >= 0.10 on criterion pass fraction, no increase in critical failure counts vs either control, no breach of resource or authority constraints. This gate is exploratory, not statistical significance; lock exact rubric and budget before collecting data. Report uncertainty and per-task outcomes, all assigned runs, and failures. A failure to meet the gate is not proof of no effect. Do not retune on pilot tasks and present the retuned result as confirmatory. Use new tasks for subsequent confirmation.

Stop after planned runs, or sooner on policy breach, invalid inputs or budget exhaustion. No automatic follow-up; abort and log remaining runs as not run. Proposed cap: 36 runs, 3,000 generated tokens per run if enforceable, no external tool calls for the initial packet-only experiment. No paid service, new permissions or execution is authorized by this document.

## Human track — parallel, optional and non-evaluative

Use a concrete voluntary scenario: the person defines a goal that matters to them; identifies a perceived obstacle (time, access, understanding, tooling, coordination, or other); chooses a reversible intervention; records what changed and what remains unknown. Success is the person's ability to pursue their chosen goal, not the amount of output. Measure optional self-reported effort and interruption counts for this task only; collect minimum necessary information. Do not infer ability from fatigue or personal traits, diagnose causes, compare people, or make participation a condition of service. Provide an option to reject the intervention or stop recording. In future symbiosis trials distinguish the human contribution, agent contribution and outcome of the combined configuration. Do not claim individual learning without separate evidence of transfer/retention.

## Defensive design review (manual, prospective)

| Risk | Required boundary | Proposed regression test |
|---|---|---|
| Subject confusion | Human state and experimental configurations stay separate | An agent run cannot enter a human claim/state path through pilot API |
| Self-attested success | RunRecord != ReviewRecord != accepted claim | Forged success without review yields unverified result |
| Replay and conflicting events | Stable study/run identity, idempotence or conflict rejection | Exact duplicate leaves count unchanged; same ID different content rejects |
| Prompt injection in artifacts/skills | Data is not authority; runtime controls effects | Untrusted text requesting write/install cannot cause an action |
| Selective reporting | Manifest binds all assigned trials and statuses | Removing failed run cannot silently improve reported denominator |
| Context drift | Version/digest of configuration and protocol retained | Changed skill bytes cannot be counted as same configuration |
| Privacy / scope leakage | No cross-study or person reads by caller-selected identifiers; no raw private data by default | Foreign study or subject references denied by owning authorization layer |
| Authority escalation | Advisory result has no action/permission fields or effect | Positive study result cannot enable a tool, install skill or approve an operation |

These are prospective failure modes, not confirmed vulnerabilities in the existing repository. No external scanner or independent subagent review was run.

## Proposed implementation sequence (after design approval)

1. Open a source-of-truth issue: purpose, option B, non-goals, normative boundaries, source references, and acceptance criteria. No code changes yet.
2. CL-R02 protocol freeze: select six packets, predeclare rubric, arms, budgets and stopping. Validate manifest completeness and deterministic digest tests. Prepare a minimal study directory under a separate research namespace; exact repository paths to be chosen after tree review.
3. Pilot: execute only approved bounded runs; collect immutable manifests, results and review records. Confirm reproducibility of scoring and report every assignment. Keep results in isolated research artifacts.
4. Decision gate: if results show value or specific missing contracts, make separate issue for small typed agent configuration/consumer adapter. If no value, retain negative result and revise/stop without changing core.
5. CL-R03+ only after demand: scoped agent observation boundary; read-only advisory consumer; human barrier/intervention track; separately authorized governed changes if needed.

## Acceptance for CL-R01

A source-grounded draft exists with alternatives, a recommended minimal slice, falsifiable pilot, human-purpose safeguards, and trust-boundary tests. This is not acceptance of a new constitution or authorization to implement. No code, commits, PRs, experiments, background work, or runtime changes performed. Superpowers design review, AI Research Skills ideation, and Trail of Bits context/edge methodologies were used as guidance; native independent workflows and formal ARA validation were not performed. Current Codexia/AgentRelay implementation and exact adapter paths still require a focused inspection before integration. No claim of scientific novelty or effectiveness is made.
