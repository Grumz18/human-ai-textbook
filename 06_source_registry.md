# Стартовый реестр источников и репозиториев

Версия: 0.1  
Дата: 2026-04-26

Этот файл не является исчерпывающей библиографией. Это стартовый реестр источников, на которые можно опираться при создании правил и первых глав. Перед использованием в тексте каждый источник нужно перечитать в контексте конкретного утверждения.

## S-001. Референсная архитектура Human-AI

Тип: пользовательский архитектурный документ.  
Статус: checked as project input.  
Использовать для: структуры учебника, Human-AI цикла, списка артефактов, терминов, порядка глав.  
Ограничение: это входная архитектура проекта, а не внешний научный источник.

Ключевые элементы: задача → формализация → вероятностная модель → context packet → candidate set → verification report → decision gate → decision record / learning note → обновление протокола.

## S-002. Huang et al. — A Survey on Hallucination in Large Language Models

Тип: обзор / arXiv / accepted by ACM TOIS.  
Ссылка: https://arxiv.org/abs/2311.05232  
DOI: https://doi.org/10.48550/arXiv.2311.05232  
Использовать для: определения и типологии галлюцинаций, методов обнаружения и снижения галлюцинаций, ограничений retrieval-augmented подходов.  
Ограничение: обзор быстро развивающейся области; проверять дату версии и конкретные методы.

## S-003. Liu et al. — Lost in the Middle: How Language Models Use Long Contexts

Тип: TACL 2024.  
Ссылка: https://aclanthology.org/2024.tacl-1.9/  
DOI: https://doi.org/10.1162/tacl_a_00638  
Использовать для: ограничений длинного контекста, причин хранить проектное состояние во внешних файлах, осторожности с большим context window.  
Ограничение: результаты относятся к исследованным задачам и моделям; не обобщать без оговорки.

## S-004. Wei et al. — Chain-of-Thought Prompting Elicits Reasoning in Large Language Models

Тип: NeurIPS 2022 / arXiv.  
Ссылка: https://arxiv.org/abs/2201.11903  
DOI: https://doi.org/10.48550/arXiv.2201.11903  
Использовать для: роли промежуточных шагов в задачах рассуждения, ограниченного применения chain-of-thought prompting.  
Ограничение: улучшение показано на конкретных задачах и моделях; не трактовать как гарантию истинности reasoning trace.

## S-005. Yao et al. — ReAct: Synergizing Reasoning and Acting in Language Models

Тип: ICLR 2023 / arXiv / open repo.  
Ссылка: https://arxiv.org/abs/2210.03629  
Репозиторий: https://github.com/ysymyth/ReAct  
Использовать для: идеи чередования reasoning и действий с внешними источниками; различия между генерацией рассуждения и проверкой через инструмент.  
Ограничение: ReAct — метод prompting/agent workflow, а не универсальный протокол доказательности.

## S-006. NIST AI Risk Management Framework 1.0

Тип: официальный фреймворк.  
Ссылка: https://www.nist.gov/itl/ai-risk-management-framework  
Ссылка на публикацию: https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-ai-rmf-10  
Использовать для: риск-ориентированного подхода, governance, map/measure/manage, high-risk разделов.  
Ограничение: это общий фреймворк управления рисками, а не инструкция по написанию учебника.

## S-007. NIST AI RMF: Generative AI Profile

Тип: официальный фреймворк / профиль для Generative AI.  
Ссылка: https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence  
DOI: https://doi.org/10.6028/NIST.AI.600-1  
Использовать для: рисков generative AI, lifecycle, trustworthiness, evaluation and governance.  
Ограничение: применять как риск-фреймворк, а не как эмпирическое доказательство поведения конкретной модели.

## S-008. Amershi et al. — Guidelines for Human-AI Interaction

Тип: CHI 2019 / Microsoft Research.  
Ссылка: https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/  
DOI: https://doi.org/10.1145/3290605.3300233  
Использовать для: проектирования Human-AI взаимодействия, управления ожиданиями, ошибок, обратной связи и изменения поведения системы со временем.  
Ограничение: это UI/HCI guidelines, их нужно адаптировать к формату учебника и workflow.

## S-009. Goddard, Roudsari, Wyatt — Automation bias: a systematic review

Тип: систематический обзор / JAMIA 2012.  
Ссылка: https://pubmed.ncbi.nlm.nih.gov/21685142/  
DOI: https://doi.org/10.1136/amiajnl-2011-000089  
Использовать для: automation bias, over-reliance, необходимости human review и decision gates.  
Ограничение: домен обзора связан с clinical decision support; переносить в LLM workflow осторожно.

## S-010. Parasuraman & Manzey — Complacency and Bias in Human Use of Automation

Тип: обзор / Human Factors 2010.  
Ссылка: https://pubmed.ncbi.nlm.nih.gov/21077562/  
DOI: https://doi.org/10.1177/0018720810376055  
Использовать для: complacency, omission/commission errors, риска доверия к автоматизированным подсказкам.  
Ограничение: общий automation domain, не только LLM.

## S-011. OpenAI Evals

Тип: open-source repository.  
Ссылка: https://github.com/openai/evals  
Использовать для: идеи custom evals, evaluation harness, регрессионной проверки LLM workflows.  
Ограничение: репозиторий является инструментом; он не доказывает качество конкретного учебного утверждения.

## S-012. EleutherAI LM Evaluation Harness

Тип: open-source repository.  
Ссылка: https://github.com/EleutherAI/lm-evaluation-harness  
Использовать для: стандартизированной оценки моделей на наборах задач, воспроизводимости eval-процедур.  
Ограничение: применимость зависит от выбранных задач и метрик.

## S-013. HELM — Holistic Evaluation of Language Models

Тип: paper + open-source framework.  
Статья: https://arxiv.org/abs/2211.09110  
Репозиторий: https://github.com/stanford-crfm/helm  
Использовать для: multi-metric evaluation, прозрачности, воспроизводимости, оценки beyond accuracy.  
Ограничение: HELM оценивает модели и сценарии; правила учебника должны адаптировать подход, а не копировать его.

## S-014. Microsoft HAX Toolkit

Тип: практический toolkit на основе Human-AI interaction guidelines.  
Ссылка: https://www.microsoft.com/en-us/haxtoolkit/ai-guidelines/  
Использовать для: практических паттернов Human-AI interaction и UX-ограничений.  
Ограничение: источник полезен для дизайна взаимодействия, но не заменяет научные статьи.
