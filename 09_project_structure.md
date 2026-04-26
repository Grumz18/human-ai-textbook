# Рекомендуемая структура проекта

Версия: 0.1  
Дата: 2026-04-26

```text
human-ai-textbook/
  README.md

  00_rules/
    00_author_scope.md
    01_evidence_policy.md
    02_writing_style.md
    03_workflow_checkpoints.md
    04_context_management.md
    05_chapter_point_template.md
    06_source_registry.md
    07_verification_checklist.md
    08_prompt_templates.md
    09_project_structure.md
    10_quality_gates.md

  01_context/
    book_context.md
    term_glossary.md
    source_registry.md
    claim_ledger.md
    repetition_log.md
    open_questions.md

  02_outline/
    reference_architecture.md
    chapter_outline.md
    dependencies.md

  03_chapters/
    chapter_00_intro/
      chapter_state.md
      00_01_good_answer_not_decision.v01.md
      00_02_llm_not_source_of_truth.v01.md
    chapter_01_llm_behavior/
      chapter_state.md

  04_checkpoints/
    checkpoint_2026-04-26.md

  05_reviews/
    review_log.md
    rejected_claims.md
    deprecated_sources.md

  06_experiments/
    experiment_log.md
    prompts/
    outputs/
    evals/

  07_build/
    manuscript.md
    references.bib
```

## Назначение ключевых файлов

### `book_context.md`

Содержит стабильные решения проекта: цель, аудиторию, стиль, границы и принятые правила.

### `claim_ledger.md`

Главный журнал утверждений. Без записи в этом файле утверждение не считается контролируемым.

### `source_registry.md`

Единый список источников. Источник получает ID один раз и затем переиспользуется.

### `repetition_log.md`

Журнал повторов. Нужен, чтобы LLM не возвращалась к одним и тем же объяснениям в каждой главе.

### `chapter_state.md`

Состояние главы: что написано, что принято, что отложено, какие термины введены, какие темы нельзя повторять.

### `decision_record.md`

Запись решения: почему текст принят, отклонён или отправлен на переработку.

## Правило Git-коммитов

Каждый принятый пункт должен идти отдельным коммитом.

Пример:

```text
accept chapter 01 point 1.1 with verified hallucination sources
revise chapter 07 context packet rules
add source S-003 lost-in-the-middle
```

## Правило веток

- `main` — только принятый текст.
- `draft/*` — черновики.
- `review/*` — тексты на проверке.
- `sources/*` — работа с источниками.

## Что нельзя хранить в основной рукописи

В `manuscript.md` нельзя переносить:

- unchecked claim;
- source note без проверки;
- черновой вывод LLM;
- текст со статусом `needs_sources`;
- пункт без decision record.
